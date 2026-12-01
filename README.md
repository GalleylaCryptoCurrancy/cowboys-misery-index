# The Dallas Cowboys Misery Index

A single-file, zero-dependency interactive web app that quantifies a quarter-century of Dallas Cowboys heartbreak: every completed season from **2000 to 2025**, scored **0–100** for misery, alongside live drought counters, an interactive bar chart, a heartbreak timeline, and the complete data ledger.

Built for a [poidh](https://poidh.xyz) bounty calling for a publicly accessible web app backed by real, sourced data and an open-source repository.

---

## Features

- **Live drought counters** — real-time day counts (computed in the browser in UTC) since the Cowboys' last Super Bowl win (**Jan 28, 1996**), last NFC Championship Game appearance (**Jan 14, 1996**), and last divisional-round playoff win (**Jan 7, 1996**), plus the streak of consecutive seasons without a divisional-round win.
- **Interactive season chart** — SVG bar chart of all 26 seasons (2000–2025), toggleable between **Chronological** and **Ranked by misery** views. Click any bar to inspect that season's full component breakdown and narrative summary.
- **Hall of Pain** — cards highlighting the five most miserable seasons according to the index.
- **Scar Tissue timeline** — chronological walkthrough of the defining moments from Super Bowl XXX through the 2025 Micah Parsons trade.
- **Full data ledger** — complete season-by-season table showing record, postseason result, all four index components, and total Misery Units (MU), with the top five highlighted.

---

## Quick Start (Install & Run)

There is **no build step, no package manager, and no runtime dependency**. Everything — HTML, CSS, SVG rendering, data, and JavaScript — lives in `index.html` and works fully offline.

### 1. Clone the repository

```bash
git clone https://github.com/GalleylaCryptoCurrancy/cowboys-misery-index.git
cd cowboys-misery-index
```

### 2. Run locally

You can open `index.html` directly in any modern browser, or serve it with any local static file server:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js
npx serve .

# or PHP
php -S localhost:8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

### 3. Deploy

Drop `index.html` as-is onto **GitHub Pages**, **Netlify**, **Vercel**, **Cloudflare Pages**, or any static web host.

---

## Repository Structure

| File | Purpose |
|---|---|
| `index.html` | Self-contained web app (layout, styles, season dataset, scoring engine, SVG chart, and timeline) |
| `DATA.md` | Verified anchor facts, full 2000–2025 scoring table, heartbreak-bonus rationales, and source citations |
| `README.md` | Project overview, setup instructions, and methodology guide |
| `LICENSE` | MIT License |
| `.gitignore` | Standard ignores for OS, editor, and local dev-server files |

---

## How the Misery Index Is Calculated

Each season receives a score from **0 to 100 Misery Units (MU)**, calculated as the sum of four transparent components:

| Component | Max | Formula / Rules |
|---|---:|---|
| **1. Regular-season futility** | 30 | `(losses + 0.5 × ties) ÷ games × 30` |
| **2. Playoff pain** | 30 | Missed playoffs (`< 8` wins): **8** · Missed playoffs (`≥ 8` wins): **14** · Lost Wild Card: **20** · Won Wild Card, lost Divisional: **26** · Lost Divisional after a first-round bye: **30** |
| **3. Drought weight** | 15 | `min(15, 0.5 × (season − 1995))` — increases by 0.5 per year since the 1995 title, maxing out at 15 in 2025 |
| **4. Signature pain** | 25 | `min(25, heartbreak_bonus + despair_streak)` where **heartbreak bonus** is an editorial 0–15 score for a season's defining wound, and **despair streak** is `+3` for each consecutive losing season (`losses > wins`) beyond the first, capped at `+9` |

```text
Total Misery = Futility + Playoff Pain + Drought Weight + Signature Pain
```

### Design philosophy

The formula deliberately weights **January heartbreak over autumn futility**: a hopeless 5–11 season hurts for a few months, while a playoff collapse as a top seed hurts forever on national television. Because of that, strong teams that suffered iconic postseason exits (like 2016 and 2014) outscore bad teams that never had expectations (like 2001).

### Worked examples

- **2016 (13–3, No. 1 seed, lost Divisional vs. Packers 34–31) — 59.1 MU**
  - Futility: `(3 + 0) ÷ 16 × 30` = **5.625** (displayed as `5.6`)
  - Playoff pain: lost Divisional after a first-round bye = **30.0**
  - Drought weight: `0.5 × (2016 − 1995)` = **10.5**
  - Signature pain: heartbreak bonus `13` (Rodgers' 3rd-and-20 + Crosby's 51-yard FG at the gun) + despair streak `0` = **13.0**
  - **Total:** `5.625 + 30 + 10.5 + 13 = 59.125` → **59.1 MU**

- **2002 (5–11, missed playoffs, 3rd consecutive losing season) — 46.1 MU**
  - Futility: `(11 + 0) ÷ 16 × 30` = **20.625** (displayed as `20.6`)
  - Playoff pain: missed playoffs with `< 8` wins = **8.0**
  - Drought weight: `0.5 × (2002 − 1995)` = **3.5**
  - Signature pain: heartbreak bonus `8` (lost to the expansion Texans in their first-ever game) + despair streak `6` (3rd straight losing season: `3 × (3 − 1)`) = **14.0**
  - **Total:** `20.625 + 8 + 3.5 + 14 = 46.125` → **46.1 MU**

### Summary (2000–2025)

- **Seasons scored:** 26 (2000–2025)
- **Cumulative misery:** **1,186 MU** (average **45.6 MU** per season; summed from unrounded scores)
- **Playoff record (2000–2025):** **4–10** (4 Wild Card wins, 0 NFC Championship Game appearances)

#### Top 5 Most Miserable Seasons

| Rank | Season | Record | Score | Defining Moment |
|---:|---|---|---:|---|
| 1 | **2016** | 13–3 | **59.1** | No. 1 seed falls at home to Mason Crosby's 51-yard FG at the gun |
| 2 | **2014** | 12–4 | **58.0** | "Dez caught it" — go-ahead catch overturned on replay at Lambeau |
| 3 | **2023** | 12–5 | **57.8** | Down 27–0 at home; first No. 2 seed ever to lose to a No. 7 seed |
| 4 | **2021** | 12–5 | **54.8** | Final-drive QB draw runs out the clock before the ball can be spotted |
| 5 | **2022** | 12–5 | **54.3** | Four missed PATs in Wild Card win; season ends with Zeke Elliott at center |

See [`DATA.md`](./DATA.md) for the full 26-season table, every heartbreak-bonus rationale, and full citations.

---

## Updating for Future Seasons

To add a completed season:
1. Append a season object to `SEASONS` in `index.html` (and optionally add a milestone to `TIMELINE`).
2. Update the season table and heartbreak-bonus rationale in `DATA.md` to stay in sync.

---

## Data, Sources & Notes

- **Records & postseason results:** Wikipedia, *List of Dallas Cowboys seasons* (compiling Pro Football Reference).
- **Anchor dates:** Wikipedia, *1995–96 NFL playoffs* and *1995 Dallas Cowboys season*; Pro Football Archives.
- **Drought context:** Last Word on Sports; Adam Schefter via Yardbarker. Full citations are in [`DATA.md`](./DATA.md) and in the app footer.
- The **2026 season** is in progress and deliberately unscored.
- The **heartbreak bonus** is the sole editorial input; everything else is deterministic arithmetic on the public record.
- Unofficial fan project — not affiliated with the Dallas Cowboys or the NFL.
- Licensed under the [MIT License](./LICENSE).
