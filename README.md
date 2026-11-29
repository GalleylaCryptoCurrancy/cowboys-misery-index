# The Dallas Cowboys Misery Index

A single-file, dependency-free web app that quantifies a quarter-century of
Dallas Cowboys heartbreak: every season from **2000 to 2025**, scored 0–100 for
misery, with live drought counters, an interactive chart, a heartbreak
timeline, and the full data ledger.

Built for a [poidh](https://poidh.xyz) bounty calling for a publicly
accessible web app, backed by real sourced data and an open-source repo.

## Run it

It's one static file — `index.html` — with all CSS and JavaScript embedded.
No build step, no dependencies, works fully offline.

```bash
# any static server works, e.g.:
python3 -m http.server 8000
# then open http://localhost:8000
```

To deploy: drop `index.html` on GitHub Pages, Netlify, Vercel, Cloudflare
Pages, or any static host as-is.

## What it shows

- **Live counters** — days since the last Super Bowl win (Jan 28, 1996),
  the last NFC Championship Game appearance (Jan 14, 1996), and the last
  divisional-round playoff win (Jan 7, 1996), computed in the browser;
  plus the streak of consecutive seasons without a divisional-round win.
- **Interactive bar chart** of the Misery Index by season (chronological or
  ranked view); click a bar for that season's full component breakdown.
- **Hall of Pain** — the five most miserable seasons.
- **Heartbreak timeline** — the Snap, "Dez caught it," the QB draw, the
  2-seed/7-seed collapse, the Parsons trade, and more.
- **Full data table** — every season's record, postseason result, and all
  four index components.

## Methodology

Each season's Misery Index (0–100) is the sum of four transparent components:

| Component | Max | Formula |
|---|---|---|
| Regular-season futility | 30 | `(losses + ½·ties) ÷ games × 30` |
| Playoff pain | 30 | Missed playoffs: 8 (14 with ≥ 8 wins) · Lost Wild Card: 20 · Won WC, lost Divisional: 26 · Lost Divisional after a bye: 30 |
| Drought weight | 15 | `0.5 × (season − 1995)`, capped at 15 |
| Signature pain | 25 | Documented heartbreak bonus (0–15) + despair streak (+3 per extra season in a losing-season run, capped at +9), component capped at 25 |

The index deliberately weights January pain over autumn futility: hopeless
seasons hurt for months; playoff heartbreaks hurt forever, on national TV.
Cumulative misery 2000–2025: **≈ 1,186 Misery Units** across 26 seasons.

Top 5 most miserable seasons per the index:

1. **2016 — 59.1** (13–3, No. 1 seed, Crosby's FG at the gun)
2. **2014 — 58.0** ("Dez caught it" — overturned)
3. **2023 — 57.8** (first No. 2 seed to lose to a No. 7 seed)
4. **2021 — 54.8** (the QB draw that ran out the clock)
5. **2022 — 54.3** (Maher's four missed PATs; Zeke at center)

See `DATA.md` for the full season table, every heartbreak-bonus rationale,
and all sources.

## Data & sources

Records and postseason results: Wikipedia, *List of Dallas Cowboys seasons*
(compiling Pro Football Reference). Anchor dates: Wikipedia, *1995–96 NFL
playoffs* and *1995 Dallas Cowboys season*. Drought context: Last Word on
Sports; Adam Schefter via Yardbarker. Full citations in `DATA.md` and in the
app's footer.

## Notes

- The 2026 season is in progress and deliberately unscored.
- The heartbreak bonus is the one editorial input; everything else is
  arithmetic on the public record. Disagree with a bonus? The table shows
  exactly what it contributes.
- Unofficial fan project; not affiliated with the Dallas Cowboys or the NFL.
