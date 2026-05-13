This folder contains the source for a Skilled Agent originally built for the Valet runtime. Changes should follow the Skilled Agent open standard.

## Setup

### Connectors

- **particle-mcp**: The Particle MCP server. The agent uses `advertising-leaderboard` for top sponsors, `advertising-list_sponsors` for newcomer detection, `advertising-sponsor_podcasts` to map competitor placements, `advertising-co_occurrence` for adjacency analysis, and `companies-advertising_profile` for per-company spend stats. Authenticated with OAuth (DCR) — no API token to manage; the dashboard setup flow runs the OAuth handshake and stores the token.

### Channels

- **slack** (slack): The agent's per-agent Slack bot. The weekly cron posts the memo to every channel the bot has been invited to (DMs the install user as a fallback when invited to none). @mention the bot for an ad-hoc question about a sponsor, podcast, or category. Slack writes use the auto-injected outbound Slack MCP — SOUL.md restricts the bot to one cron message per channel per Monday and one threaded reply per @mention.
- **cron**: Inline cron channel firing weekly at `30 7 * * 1` UTC. Adjust the expression and timezone in `valet.yaml` to match when you want the Monday memo to land.

### Secrets

No secrets to set manually. Particle is OAuth (DCR), and the per-agent Slack app is provisioned by the dashboard during deploy.

### External Setup

1. Click **Deploy Agent** in the README (or run `valet agents create --from github.com/valet-agents/particle-ad-intel-weekly`).
2. The setup flow opens a browser for the Particle OAuth handshake. Sign in to Particle and approve `mcp:read` scopes.
3. The setup flow then provisions the per-agent Slack bot in your workspace.
4. After deploy, invite the bot to whichever channel(s) you want the Monday memo posted in.
5. Edit `SOUL.md`'s `## Configuration` block to set the category and competitor watchlist for your team.

## Customizing

- **Change the category**: edit `CATEGORY` in `SOUL.md` under `## Configuration`. Use any Particle topic slug — `technology-computing/artificial-intelligence`, `business/finance`, `health-fitness/mental-health`, etc.
- **Change the competitor watchlist**: edit `COMPETITOR_WATCHLIST` in `SOUL.md`. One company slug per line. Use Particle's `companies-list` (or `entities-list`) to find slugs.
- **Tune the surge threshold**: `MIN_SPEND_SURGE_PCT` defaults to `40` — a sponsor needs +40% week-over-week growth in detected reads to show up in *Surgers*. Lower it for noisy categories, raise it for sharper signal.
- **Change the cadence**: edit the `cron:` expression in `valet.yaml`. Default `30 7 * * 1` is Mondays at 07:30 UTC. For a fortnightly cadence, change both the cron expression and `LOOKBACK_DAYS` to `14`.
- **Tighten or widen the row counts**: `MAX_ROWS_PER_SECTION` caps each section's rows (default `5`). The total post stays under 3,500 characters regardless.
- **Collapse empty sections**: `POST_EMPTY_SECTIONS` defaults to `false` — sections with zero rows render as "*Section* — none this week." Set to `true` to render the section even when empty.
- **Restrict the Slack write surface further**: the *Slack — Safe Use* section in `SOUL.md` already forbids destructive tools. To go further, scope the bot to read-only behavior in channels matching a keyword.
