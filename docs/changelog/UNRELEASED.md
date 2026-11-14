<!--
DRAFT, not a changelog entry. It is .md, not .mdx, so scripts/check-docs.mjs does not scan it.
Move the bullets into the changelog entry for the next tChirp release and delete this file.
No version heading is cut here on purpose. The last release is 2.0.0 of 10-26.
-->

## Fixed

- A car that tLS is already chirping from its own `park_chirp` rule no longer chirps twice. Before
  each chirp tChirp asks tLS (`GetLightState`, which every client can answer) and skips its own when
  tLS is playing one; every other car, a tLS car with no rule included, is still tChirp's. This
  needs a tLS that has `GetLightState`; on an older tLS or on tELS tChirp plays as before.

## Added

- `/tchirp` gains a Providers row: whether tLS and JLS are running, how many times LVC, ELS-FiveM and
  ALS have sent tChirp their state, and how many chirps were left to tLS.
- `tchirp_diag` lists the siren provider resources and their state, the tLib floor, and says which
  of the two chirps when tLS runs next to tChirp.

## Changed

- Requires tLib 1.2.0 or newer. The chirp-event flood guard is `tlib.ratelimit.tokens`: the same 12
  events per 10 seconds per player, one log line and one telemetry warning per window.

## Docs

- What to send when asking for help, and how tChirp and tLS's park chirp share a car.
