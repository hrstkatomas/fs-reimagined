# Package: @flash/db

Drizzle ORM schema and Turso (libSQL) client. Holds everything **except** in-flight live state — fixtures, leagues, teams, and finished-match history.

Live state never lives here. The `MatchDurableObject` is the source of truth while a match is in progress; Turso only sees a match after the DO writes a single, final snapshot on transition to `FINISHED`. There are no intermediate "live" writes — this keeps Turso write costs low and keeps the data path simple.

## Stack

- **ORM:** Drizzle ORM, schema-first.
- **Driver:** `@libsql/client/web` for Cloudflare Workers compatibility (no Node built-ins).
- **Provider:** Turso. Multi-region replicas; Workers connect to the nearest replica over libSQL HTTP.
- **Migrations:** Drizzle Kit; migration SQL committed under `migrations/`.

> Note: Turso's "embedded replica" model (local SQLite file synced lazily) only applies to long-lived runtimes (Node/Bun). On Cloudflare Workers we use the HTTP/WS client against Turso's edge replicas directly.

## Schema (v1)

```ts
// leagues
{
  id: string;          // provider league id, primary key
  name: string;
  country: string;
}

// teams
{
  id: string;          // provider team id, primary key
  name: string;
  league_id: string;   // FK -> leagues.id, indexed
}

// matches
{
  id: string;          // provider match id, primary key
  league_id: string;   // FK -> leagues.id, indexed
  home_team_id: string;
  away_team_id: string;
  start_time: number;  // unix ms, indexed
  provider_day: string;// provider's day bucket (YYYY-MM-DD); the match's canonical day. ADR 0008
  status: 'SCHEDULED' | 'LIVE' | 'FINISHED' | 'POSTPONED' | 'CANCELLED';
  home_score: number;
  away_score: number;
  last_minute: number;
  updated_at: number;  // unix ms
}

// match_events (only written on match-end flush from the DO; never during live)
{
  id: string;          // provider event id (or DO-derived hash)
  match_id: string;    // FK -> matches.id, indexed
  kind: 'GOAL' | 'YELLOW_CARD' | 'RED_CARD' | 'SUBSTITUTION';
  side: 'HOME' | 'AWAY';
  minute: number;
  player_name: string;
  player_off_name: string | null;
}
```

### Indexes

- `matches(provider_day, start_time)` — Home/Calendar day queries keyed by the canonical provider day, ordered by kickoff. Keeps the SSR fixture list on the same day bucket as the DayDO overlay ([ADR 0008](../../docs/adr/0008-day-do-read-model-and-cached-poll.md)).
- `matches(start_time)` — cross-day range scans (±N days).
- `matches(league_id, start_time)` — per-league listings (future).
- `matches(status, start_time)` — quickly find live and upcoming matches.
- `match_events(match_id, minute)` — render the incident list for a finished match in order.

## Access Patterns

| Caller                      | Query                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------- |
| `@flash/web` SSR `/`        | `matches` where `provider_day = today`, ordered by `start_time` (merged with the DayDO live overlay — ADR 0008). |
| `@flash/web` SSR `/calendar`| `matches` where `provider_day = :date`, ordered by `start_time`.                       |
| `@flash/web` SSR `/match/:id` (finished) | `matches.findFirst({id})` + `match_events.findMany({match_id})`.            |
| `@flash/ingestion` fixture cron | Upsert `leagues`, `teams`, `matches` from Flashscore per-day feed (−7…+7).         |
| `@flash/ingestion` retention cron | Delete `match_events` for matches whose `start_time` is older than `now − 7 days`. |
| `@flash/durable-objects` flush | One-time upsert of `matches` snapshot + insert of `match_events` on match-end.    |

## Retention Policy

- **`matches`:** retained indefinitely. Rows are tiny; future history features will want them.
- **`match_events`:** retained only for matches inside the −7 day window. The ingestion retention cron deletes events whose parent match started more than 7 days ago. UI never needs them once a match leaves the calendar.
- **Live matches:** zero writes to Turso while `status == LIVE`. The DO is the only authoritative store until match-end.

## Cost Discipline

Turso bills primarily on rows read. The schema and queries are designed so:

- Today and calendar pages read a bounded number of rows (one row per match in the day window).
- Match-detail pages for finished matches read one `matches` row plus the events for that match.
- Live match-detail pages do **not** touch Turso at all — they read from the DO.
- Write traffic is dominated by the fixture cron (steady, low frequency) and the match-end flush (one write per match). No periodic mid-match writes.

## Exports

- `db` — a configured Drizzle client.
- `schema` — all table objects.
- `migrate()` — helper for migration scripts run via Wrangler/Drizzle Kit.

## What This Package Does Not Do

- It does not store in-flight live state. That is the DO's job.
- It does not call any provider. `@flash/ingestion` is the only writer.
- It does not implement business rules. It is a thin persistence layer.

## Open Questions

- **Index on `match_events(match_id, minute)` vs `(match_id)` only.** Practical impact depends on event volume per match; revisit once real data exists.
- **Whether to also purge `matches` rows older than −7 days.** Current plan keeps them indefinitely; if Turso storage cost becomes an issue, a separate retention pass can be added.
