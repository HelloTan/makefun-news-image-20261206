# Notes — Sum up 6 December's world news in one image ($100)

Built from scratch on 6 Dec 2026 (evening WIB) for the news-image-20261206
bounty, which closes 8 Dec 2026 00:00 UTC (07:00 WIB). Program: `main.py`
(PIL only) renders a 1024×1024 PNG front page to `/output/entry.png`,
offline, all news embedded, all scenes drawn from code.

## Verification
- 1024×1024, 142,582 bytes (< 1 MiB cap).
- Deterministic: two consecutive runs byte-identical
  (sha256 0b318b8bd16098d3…); the no-PIL fallback path (copy of shipped
  entry.png) was tested with PIL blocked and writes the identical bytes.
- Visually checked: all headlines/captions readable, no text clipped or
  overlapping (fixed: lead source line vs. stat line overlap; lead-scene
  caption overflow; shrank the explosion glow; kept the Papua smoke plume
  inside its strip; source lines now render in real 14px type — the
  DejaVu italic files do not exist on this machine, so the "italic"
  helpers use the regular faces).

## Stories (all real, dated 6 December 2026, sources named on the page)
- LEAD: CIA Director John Ratcliffe says Putin unlikely to seek Ukraine
  peace before spring 2027 — Reuters, 6 Dec 2026. Stat line: 123 drones,
  25 missiles, 12 killed, Kaniv dam hit.
- Israel says it has killed the military chief of Hamas in Gaza — Horizon.
- Eight hostages killed in attack on Pakistan's Reko Diq mine; two
  Australians among the dead — The New York Times.
- Papua riots kill 64; 11,100 flee homes — The Gauge.
- Truck fire in China highway tunnel kills 26 — The Gauge.
- US pilot rescued after F-16 goes down near the Strait of Hormuz — The Gauge.
- ALSO TODAY: Schumer to retire in 2028 (NYT); Trump names Mike Waltz press
  secretary (The Gauge); Gambia votes, Barrow seeks 3rd term (NYT); Hadjar
  takes maiden F1 pole, Abu Dhabi finale (The Gauge); Eisenkot's midnight
  deadline to form an Israeli government (NYT); Meta removes 1.5m under-16
  accounts in Australia (The Gauge).

## Kit
- The new kit's tarball (https://make.fun/c/news-image-20261206/kit) was
  downloaded but FAILED an execution-risk check and was NOT extracted.
  The kit CLI + harness used here were copied from the previous day's kit
  (~/workspace/projects/makefun-news-one-image-20261206/kit/…), whose
  cli/makefun.mjs and harness/harness-src.tar.gz have byte-identical sha256
  to this competition's kit manifest. RULES.txt / competition.yaml for this
  bounty could not be read (inside the unextracted tarball); the previous
  kit's RULES.txt (same daily contest, same date, same judge brief) was used
  as the rules reference. Kit check below was run with that CLI.
- Kit check (`node cli/makefun.mjs check --worktree`): the NEW kit's
  check could not run — its RULES.txt (101,971 bytes) and competition.yaml
  live only inside the downloaded kit tarball, which failed an
  execution-risk check and was NOT extracted ("kit file RULES.txt is
  missing"). Ran check instead against the previous day's kit (same
  contest family, same harness, byte-identical CLI): 3 PASSED — snapshot
  (7 files, 165,033 bytes, within caps), license_osi (MIT), entrypoint
  (main.py, python3.13). 2 FAILED, both expected: competition_open (the
  OLD competition closed 6 Dec 15:35 UTC; THIS one is open until 8 Dec
  00:00 UTC) and transcripts_present (no bundle passed — parent makes it
  at submit). 5 items are decided at submission (repo public/owner/
  created-after-open/commit/duplicate). No grade-local exists for this
  bounty (reproduce is null; the server's AI judge grades the image).
