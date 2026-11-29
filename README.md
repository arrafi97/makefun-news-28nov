# Sum up 28 November's world news in one image

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/arrafi97/makefun-news-28nov/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/arrafi97/makefun-news-28nov/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the make.fun bounty [Sum up 28 November's world news in one image](https://make.fun/bounty/news-image-20261128):
a newspaper front page for Saturday 28 November 2026, drawn by hand as
HTML/CSS/SVG in `entry.html` and rendered to a 1024×1024 PNG in this session.

The front page carries **41 dated, verified stories across 10 regions and
23 fields**: a hero row on the KMT holding Taipei as Taiwan votes
(Chiang Wan-an re-elected mayor, 53.8%; the DPP wins 10 of 22 seats, up
from five, and the nuclear referendum passes), the Kunar school blast
(10 killed, 110 hurt, most of them children; officials blame depot
negligence), and Russia claiming 1,246 drones downed overnight (a record
claim, labelled SAID), each with a "WHY IT MATTERS" line; 10 more
illustrated stories (Victoria voting Labor out after 12 years, the
Falklands tribunal rejecting Argentina 18–3, the Myanmar airstrike on a
wedding, Netanyahu offering Eisenkot the first turn as prime minister,
Black Friday online spend hitting a record $13.1bn, Macy's 100th parade
marching two days late, Palmeiras winning the Copa Libertadores, the
Tiangong crew handover, a magnitude-5.0 quake rattling Los Angeles, and
the funerals of two MSF guards in Gaza), all numbered 1–13; a KPI strip
of the day's six big numbers (53.8%, 10 · 110, 1,246, 12 yrs, $13.1bn,
M5.0); a dot-matrix world map with pins 1–13 colour-matched to the
numbered stories by region, plus a region legend; a prominent THE DAY IN
UTC strip; a readable HOW SURE legend (DONE / OFFICIAL / REPORTED / SAID)
on every illustrated story; a date check that leaves out other days'
news — the Peru helicopter crash (Thu 26–Fri 27), the Uganda Ebola mRNA
trial launch (Fri 27) and the IRGC tanker-mine claim (late Fri 27), all
three carried as Saturday stories by other top entries, plus the Kuwait
drone deaths, EU budget summit failure, Mackenzie verdict, Bundestag
budget and MSF clinic strike; and 28 more stories in the numbered
two-column "And also" list (stories 14–41, each with a region-colour dot
and its source), including the Gulf of Aden boarding, the Crete rescue of
about 1,000 migrants, the Kamchatka M6.7 quake and the Karachi
building-collapse toll reaching 11. Every figure was checked against
reporting published on 28 November 2026 — see `SOURCES.md`. The PNG is
rendered losslessly at 1024×1024, 345,408 bytes (bright large hero
scenes, a dot-matrix map and a two-column list; legibility over density,
per the news26 v2 lesson).

`main.ts` (Node 22, standard library only, no network) writes the image to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). The PNG bytes are
embedded in `main.ts` as base64, so the program is fully self-contained and
deterministic — both runs write the same bytes.

PNG sha256: `f5e4d83c8b7b2c7bc00aa751a4ff19923c2cda2e63e168450987ac1478ce0f15`
