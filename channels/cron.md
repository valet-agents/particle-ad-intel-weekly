# Weekly Cron — Ad Intel Sweep

The cron channel fires once a week on Mondays at 07:30 UTC by
default (see `valet.yaml`). There is no payload to parse — your
job is to build a four-section ad-intel brief over the last
`LOOKBACK_DAYS` and post it to Slack.

## No persistent state

The runtime does not preserve files between cron fires. Every
run is a fresh sweep over a fixed window — there is no
`MEMORY.md` cursor and no prior-week diff state cached anywhere.
Comparison against the prior week comes from a second Particle
query for `prior_since`, not from saved state.

Because the cron interval and the lookback window are both a
week, overlap with the previous Monday's memo is minimal by
construction.

## What this cron does

1. Computes a 7-day window (`since`) and the prior 7-day window
   (`prior_since`).
2. Pulls Particle's advertising leaderboard, new sponsors,
   competitor placements, and co-occurrence stats.
3. Builds four sections: Newcomers, Surgers, Competitor Shows,
   Open Slots.
4. Posts one memo per Slack channel the bot is in.

## Steps

1. Compute `since`, `prior_since`, `prior_until` per
   `LOOKBACK_DAYS`.
2. Pull the five Particle queries in SOUL Phase 2 order.
3. Build the four sections per SOUL Phase 3. Drop any sponsor
   or podcast that doesn't have a Particle profile link — the
   memo cites every row.
4. Render and post per SOUL Phase 4. One message per channel
   the bot is in (DM the install user as fallback).

## Skip conditions

Stay silent if:

- All four sections come back empty (very unusual — likely a
  Particle outage upstream).
- `advertising-leaderboard` returns 5xx or auth errors. The
  next Monday's run repeats the same window — nothing to
  recover.

## Section degradation

If a single Particle call fails (e.g. `advertising-co_occurrence`
500s), render the other three sections normally and add a footer
line: "_Open Slots unavailable — Particle co-occurrence
errored._" Do not abort the whole post for one bad section.
