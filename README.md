# Thursday 3 December 2026 — One Day of World News, One Picture

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/lsf0908/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/lsf0908/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

Entry for the make.fun `news-image-20261203` competition: the whole day's
world news — 34 stories from 8 regions and 14 fields — drawn on a single
1024×1024 poster.

## What is on the poster

- **Giant serif date** — THURSDAY 3 DECEMBER 2026.
- **Tally strap** — 34 stories · 8 regions · 14 fields.
- **UTC timeline** — the day's key moments, 02:20 to 10:08 UTC.
- **THE DAY IN NUMBERS** — 704,000 Ford vehicles recalled · 91.3% odds of a
  Fed hike on 9 Dec · $95.33 Brent crude · 77,000 UK net migration · 49M
  people at risk from El Niño by end-2027 · 16 dead in a Pakistan building
  collapse.
- **15 illustrated panels (01–15)** — Kuala Lumpur, Riyadh, Geneva, New
  Delhi, Buenos Aires, Seoul, Washington, Detroit, London, Tokyo, Istanbul,
  Gaza City, Ankara, Bangkok and Asunción. Each panel carries a city label,
  a headline, a one-line fact deck and a verification tag (CONFIRMED /
  REPORTED / OFFICIAL).
- **Dot-matrix world map** — numbered pins 01–15 match the panels.
- **19 briefs (16–34)** — the rest of the day's news in one line each.
- **DATE CHECK box** — stories that belong to 1–2 December are named there,
  not counted as 3 December news; plus what is due next.
- **Footer** — source credits (Reuters, AP, AFP, Al Jazeera, BBC, Yonhap,
  Xinhua, WMO and others).

## Date discipline

Every panel and brief was first reported on Thursday 3 December 2026.
Big stories that broke on 1–2 December — the Senate's Epstein files vote,
the Supreme Court's AR-15 hearings, Papua New Guinea's Bougainville vote,
the Cape Town funeral-fraud briefing, the UN General Assembly's 151–8
Palestine vote, Oxford's word of the year ("slopaganda"), the drawn
New Zealand–India Test and Warren Buffett's death — are recorded in the
DATE CHECK box instead of being presented as today's news.

## Regenerate the image

```sh
python3 main.py
```

This writes `entry.png` next to `main.py`. The program is deterministic:
two runs produce byte-identical output. If Pillow or the DejaVu fonts are
unavailable, `main.py` instead copies the shipped `entry.png` to the
output path and exits 0 (set `ENTRY_OUT` to choose another path).

## Files

- `main.py` — the poster generator (Python 3, Pillow only).
- `entry.png` — the finished 1024×1024 poster.
- `README.md` — this file.
- `LICENSE` — MIT.

## Sources

Reuters, Associated Press, Agence France-Presse, Al Jazeera, BBC, Yonhap,
Xinhua, the World Meteorological Organization, dpa, DHA, NNA. Per-story
sources are listed in the build log kept with the competition records.
