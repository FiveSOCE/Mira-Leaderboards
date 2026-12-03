# ValkyriaLeaderboards

Persistent configurable server leaderboards with named boards, publishable statistics, PlaceholderAPI support and optional seasonal resets.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraLeaderboards_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Leaderboards/releases/download/dev-1.18.2/MiraLeaderboards_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaLeaderboards_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Leaderboards/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaLeaderboards_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 47096169191](https://github.com/FiveSOCE/Valkyria-Leaderboards/actions/runs/47096169191), source `3dbfb30`). Published JAR SHA-256: `0d7f3d6e878d23d5f870807e60ad8c033a191ee8f0295f4248dc53df003a3653`. Live integration testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Leaderboards/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Leaderboards) · [All releases](https://github.com/FiveSOCE/Valkyria-Leaderboards/releases)

## Dependencies and installation

- **Paper and Java:** Use Paper 1.18.2 with Java 17 for the legacy build; modern releases target Paper 1.21.11–26.3 with the runtime required by that server.
- MiraCore 0.2.0 or newer
- PlaceholderAPI optional
- MiraSeasons optional for automatic seasonal-board resets

## How ValkyriaLeaderboards Works

Any number of named leaderboard IDs can be created. v0.1.1 stores each entry by a stable ID independently from its display name, so player renames and faction display-name changes do not create duplicate identities. The original 0.1.0 name-based API remains compatible, while source plugins can publish a stable ID, display name, score and source label through the expanded API.

Boards may be `ALL_TIME` or `SEASONAL`. Seasonal boards remember the authoritative MiraSeasons ID, snapshot the outgoing rankings and automatically clear into the new season when MiraSeasons starts a different season. All-time boards are never reset by that lifecycle.

Other Mira plugins can publish scores through the public `MiraLeaderboardsApi`. The intended publisher sources are MiraFactions/FTop, MiraPinata, MiraBounties, MiraPlaytime, MiraOutposts and MiraCrates, allowing those plugins to contribute rankings without owning another leaderboard engine.

ValkyriaLeaderboards keeps a configurable cached Top N for fast PlaceholderAPI/NPC refreshes. Automatic and manual snapshots store historical Top N state in `snapshots.yml`; current rankings expose score change and rank change relative to the most recent snapshot. Text and GUI pagination use MiraCore's shared pagination service.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/leaderboard <board> [page]` | None required | Shows a leaderboard as paginated text. |
| `/mlb set <board> <entry> <score>` | `miraleaderboards.admin` | Sets an entry's score. |
| `/mlb add <board> <entry> <delta>` | `miraleaderboards.admin` | Adds to an entry's score. |
| `/mlb remove <board> <entry>` | `miraleaderboards.admin` | Removes an entry from a board. |
| `/mlb clear <board>` | `miraleaderboards.admin` | Clears all entries from a board. |
| `/mlb publish <board> <stable-id> <display-name> <score> [source]` | `miraleaderboards.admin` | Publishes a stable-ID entry using the same model exposed to other plugins. |
| `/mlb scope <board> <all_time\|seasonal>` | `miraleaderboards.admin` | Configures whether a board is permanent or resets with MiraSeasons. |
| `/mlb snapshot <board\|all>` | `miraleaderboards.admin` | Captures a manual ranking snapshot. |
| `/mlb history <board>` | `miraleaderboards.admin` | Shows recent snapshot history. |
| `/mlb gui <board> [page]` | `miraleaderboards.admin` | Opens the cached, paginated leaderboard GUI with delta information. |
| `/mlb list` | `miraleaderboards.admin` | Lists known board IDs, scopes, entry counts and seasonal ownership. |

Aliases: `/lb` for `/leaderboard`, `/mleaderboard` for `/mlb`.

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `miraleaderboards.admin` | OP | Allows administrative score and leaderboard management. |


## Storage and Migration

- `leaderboards.yml` stores board scope, season ID and stable-ID entries.
- Stable IDs are encoded as safe YAML storage keys; the original ID remains stored as data.
- Existing 0.1.0 `boards.<board>.<name>: score` data is migrated in memory and written into the new model on the next save.
- `snapshots.yml` stores bounded historical snapshots. The history limit and snapshot cadence are configurable.

## PlaceholderAPI

Existing Top placeholders remain supported:

- `%miraleaderboards_<board>_top_1_name%`
- `%miraleaderboards_<board>_top_1_score%`
- `%miraleaderboards_<board>_top_1_formatted%`

v0.1.1 additionally supports Top 1-100 fields:

- `id`
- `delta`
- `rank_delta`
- `source`

Player-context fields use the player's UUID first and fall back to their name:

- `%miraleaderboards_<board>_player_rank%`
- `%miraleaderboards_<board>_player_score%`
- `%miraleaderboards_<board>_player_formatted%`
- `%miraleaderboards_<board>_player_delta%`
- `%miraleaderboards_<board>_player_rank_delta%`

Board metadata:

- `%miraleaderboards_<board>_scope%`
- `%miraleaderboards_<board>_season%`
- `%miraleaderboards_<board>_snapshot_age%`

## API / Publisher Model

The original `MiraLeaderboardsApi` methods remain available. v0.1.1 adds stable-ID publishing, additive publishing, ranked entries with deltas, board scope configuration, rank lookup and snapshot access. The API is registered through both Bukkit services and MiraCore.

## Migration compatibility

Existing leaderboard scores, snapshots, permission nodes, placeholder identifiers and integration APIs remain supported. `/valkyrialeaderboard` retains `/mleaderboard` and `/mlb`. Back up both data directories before migration; files are copied without overwriting destination files. Do not run both JARs.

## Seasons integration (modern build)

Archives and clears SEASONAL boards; ALL_TIME boards retained.

Use only on a disposable staging server until full integration testing passes.
