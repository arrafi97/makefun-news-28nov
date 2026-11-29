# Sum up 28 November's world news in one image

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/arrafi97/makefun-news-28nov/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/arrafi97/makefun-news-28nov/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

Entry for the make.fun bounty [Sum up 28 November's world news in one image](https://make.fun/bounty/news-image-20261128):
a newspaper front page for Saturday 28 November 2026, drawn by hand as
HTML/CSS/SVG in `entry.html` and rendered to a 1024×1024 PNG in this session.

This is v2 of the entry (it replaces v1, same repository): **43 dated,
verified stories across 12 regions and 23 fields**. The hero row is the
KMT holding Taipei as Taiwan votes — Chiang Wan-an re-elected mayor with
53.7% to Shen's 45.7% (final count), drawn with a seat bar for the 22
mayor/county posts (KMT 11, DPP 10, independent 1) and the nuclear
referendum passing at 62% yes — plus the Kunar school blast (10 killed,
110 hurt, most of them children; officials blame depot negligence) and
Russia claiming 1,246 drones downed overnight (a record claim, labelled
CLAIM), each with a "WHY IT MATTERS" line; 10 more illustrated stories
(Victoria voting Labor out after 12 years, the Falklands tribunal
rejecting Argentina 18–3, the Myanmar airstrike on a wedding, Netanyahu
offering Eisenkot the first turn as prime minister, Black Friday online
spend hitting a record $13.1bn, Macy's 100th parade marching two days
late, Palmeiras winning the Copa Libertadores, the Tiangong crew
handover, a magnitude-5.0 quake rattling Los Angeles, and the funerals
of two MSF guards in Gaza), all numbered 1–13, with "WHY IT MATTERS" on
8 scenes in total; a KPI strip of the day's six big numbers (53.7%,
10 · 110, 1,246, 12 yrs, $13.1bn, M5.0); a world map with numbered pins
1–13 colour-matched to the numbered stories by region, plus a numbered
map legend naming each pin; a prominent THE DAY IN UTC strip; a readable
HOW SURE legend (CONFIRMED / OFFICIAL / REPORTED / CLAIM) on every
illustrated story; a date check that leaves out other days' news — the
Peru helicopter crash (Thu 26–Fri 27), the Uganda Ebola mRNA trial
launch (Fri 27) and the IRGC tanker-mine claim (late Fri 27), all three
carried as Saturday stories by other top entries, plus the Kuwait drone
deaths, EU budget summit failure, Mackenzie verdict, Bundestag budget
and MSF clinic strike; and 30 more stories in the numbered three-column
"And also" list (stories 14–43, each with a bold place lead-in, a
region-colour dot and its source), including the Gulf of Aden boarding,
the Crete rescue of about 1,000 migrants, the Kamchatka M6.7 quake, the
Karachi building-collapse toll reaching 11, S&P lifting Uzbekneftegaz
to BB (Central Asia, story 42) and Jamaica warning that Haitian gangs
are eyeing its coast (Caribbean, story 43). The orbit story is tagged
SPACE, a twelfth region alongside Central Asia and the Caribbean. Every
figure was checked against reporting published on 28 November 2026 —
see `SOURCES.md`. The PNG is rendered losslessly at 1024×1024, 342,596
bytes (bright large hero scenes, a solid-land map with numbered pins and
a three-column list; legibility over density, per the news26 v2 lesson).

`main.ts` (Node 22, standard library only, no network) writes the image to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`). The PNG bytes are
embedded in `main.ts` as base64, so the program is fully self-contained and
deterministic — both runs write the same bytes.

PNG sha256: `36db932d31acb1847de3ee63c6634a5e7f81934119324ae52389d2c6c2243da2`
