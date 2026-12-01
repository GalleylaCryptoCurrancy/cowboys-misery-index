# Data — Dallas Cowboys Misery Index

## Verified anchor facts

| Fact | Value | Verification |
|---|---|---|
| Last Super Bowl win | **Jan 28, 1996** — Super Bowl XXX, Cowboys 27, Steelers 17, Sun Devil Stadium, Tempe | Wikipedia, *1995–96 NFL playoffs*; *1995 Dallas Cowboys season*; Pro Football Archives game log |
| Last NFC Championship Game appearance | **Jan 14, 1996** — Cowboys 38, Packers 27, Texas Stadium | Same sources |
| Last divisional-round playoff win | **Jan 7, 1996** — Cowboys 30, Eagles 11, Texas Stadium | Same sources |
| NFC title-game drought | Longest in the NFC. Washington's appearance (Jan 2025, after winning at Detroit on Jan 18, 2025) left Dallas as the only NFC team whose last appearance predates 2010 — every other NFC franchise has appeared since the 2010 season; next-longest drought is Chicago (2010 season) | Last Word on Sports (Nov 2026); Adam Schefter via Yardbarker (Jan 2025); Wikipedia *1995 Dallas Cowboys season* ("longest such drought in the NFC… only team that still has yet to make it in the 21st century") |
| Playoff wins since 2000 | **4** — all Wild Card round (2009, 2014, 2018, 2022 seasons); playoff record 2000–2025: 4–10 | Wikipedia, *List of Dallas Cowboys seasons* |
| Three straight 12-win seasons, no title game | 2021–2023: first team in NFL history to do this without reaching a conference championship (Associated Press) | AP via Last Word on Sports |
| Day counts (as of Nov 29, 2026) | 11,263 days since the SB win · 11,277 since the NFC title game · 11,284 since the divisional win — computed with `date` and matched by the app's JS | Local `date -d` arithmetic |

## Season table (2000–2025)

Records and postseason results from Wikipedia, *List of Dallas Cowboys
seasons*. Components computed with the methodology in `README.md`.
"Sig." = heartbreak bonus + despair streak (capped at 25 total).

| Season | Rec | Postseason | Fut /30 | Pain /30 | Drought /15 | Sig /25 | **Misery** |
|---|---|---|---|---|---|---|---|
| 2000 | 5–11 | Missed playoffs | 20.6 | 8 | 2.5 | 5 | **36.1** |
| 2001 | 5–11 | Missed playoffs | 20.6 | 8 | 3.0 | 3 | **34.6** |
| 2002 | 5–11 | Missed playoffs | 20.6 | 8 | 3.5 | 14 | **46.1** |
| 2003 | 10–6 | Lost WC at Panthers 29–10 | 11.3 | 20 | 4.0 | 0 | **35.3** |
| 2004 | 6–10 | Missed playoffs | 18.8 | 8 | 4.5 | 0 | **31.3** |
| 2005 | 9–7 | Missed playoffs | 13.1 | 14 | 5.0 | 0 | **32.1** |
| 2006 | 9–7 | Lost WC at Seahawks 21–20 | 13.1 | 20 | 5.5 | 15 | **53.6** |
| 2007 | 13–3 | Lost Divisional vs. Giants 21–17 | 5.6 | 30 | 6.0 | 8 | **49.6** |
| 2008 | 9–7 | Missed playoffs | 13.1 | 14 | 6.5 | 10 | **43.6** |
| 2009 | 11–5 | Won WC vs. Eagles 34–14; Lost Div at Vikings 34–3 | 9.4 | 26 | 7.0 | 0 | **42.4** |
| 2010 | 6–10 | Missed playoffs | 18.8 | 8 | 7.5 | 4 | **38.3** |
| 2011 | 8–8 | Missed playoffs | 15.0 | 14 | 8.0 | 8 | **45.0** |
| 2012 | 8–8 | Missed playoffs | 15.0 | 14 | 8.5 | 8 | **45.5** |
| 2013 | 8–8 | Missed playoffs | 15.0 | 14 | 9.0 | 10 | **48.0** |
| 2014 | 12–4 | Won WC vs. Lions 24–20; Lost Div at Packers 26–21 | 7.5 | 26 | 9.5 | 15 | **58.0** |
| 2015 | 4–12 | Missed playoffs | 22.5 | 8 | 10.0 | 6 | **46.5** |
| 2016 | 13–3 | Lost Divisional vs. Packers 34–31 | 5.6 | 30 | 10.5 | 13 | **59.1** |
| 2017 | 9–7 | Missed playoffs | 13.1 | 14 | 11.0 | 3 | **41.1** |
| 2018 | 10–6 | Won WC vs. Seahawks 24–22; Lost Div at Rams 30–22 | 11.2 | 26 | 11.5 | 0 | **48.8** |
| 2019 | 8–8 | Missed playoffs | 15.0 | 14 | 12.0 | 5 | **46.0** |
| 2020 | 6–10 | Missed playoffs | 18.8 | 8 | 12.5 | 5 | **44.2** |
| 2021 | 12–5 | Lost WC vs. 49ers 23–17 | 8.8 | 20 | 13.0 | 13 | **54.8** |
| 2022 | 12–5 | Won WC at Buccaneers 31–14; Lost Div at 49ers 19–12 | 8.8 | 26 | 13.5 | 6 | **54.3** |
| 2023 | 12–5 | Lost WC vs. Packers 48–32 | 8.8 | 20 | 14.0 | 15 | **57.8** |
| 2024 | 7–10 | Missed playoffs | 17.6 | 8 | 14.5 | 3 | **43.1** |
| 2025 | 7–9–1 | Missed playoffs | 16.8 | 8 | 15.0 | 11 | **50.8** |

**Cumulative misery 2000–2025: ≈ 1,186 MU** (average 45.6 per season; the app
sums unrounded season scores, the table above shows them rounded).

## Heartbreak bonus rationale (the editorial input, 0–15)

| Season | Bonus | Why |
|---|---|---|
| 2000 | 5 | "Pickle Juice Game" 41–14 opener loss; Aikman's farewell season |
| 2002 | 8 | Lost to the expansion Texans in their first-ever game, capping the 5–11 three-peat |
| 2006 | 15 | The fumbled snap on a 19-yard game-winning FG attempt — the era's defining image |
| 2007 | 8 | No. 1 seed loses at home to a division rival that goes on to win the Super Bowl |
| 2008 | 10 | 44–6 in a win-and-in finale at Philadelphia |
| 2010 | 4 | Romo's broken collarbone; head coach fired mid-season at 1–7 |
| 2011 | 8 | Week 17 winner-take-all loss at the Giants |
| 2012 | 8 | Week 17 winner-take-all loss at Washington |
| 2013 | 10 | Third straight Week 17 winner-take-all loss, this time without the injured Romo |
| 2014 | 15 | "Dez caught it" — go-ahead catch at the goal line overturned on replay |
| 2015 | 6 | Romo breaks his collarbone twice; 4–12 |
| 2016 | 13 | Rodgers' third-and-20 sideline completion + Crosby's 51-yard FG at the gun, at home, as the No. 1 seed |
| 2017 | 3 | Elliott's six-game suspension saga hangs over the season |
| 2019 | 5 | Division handed away in Week 16 at Philadelphia with a top-ranked offense; coach's tenure ends |
| 2020 | 5 | Prescott's compound ankle fracture in Week 5 |
| 2021 | 13 | Season ends on a QB draw as the clock expires before the ball can be spotted |
| 2022 | 6 | Four missed PATs in a playoff win; final play of the season is a trick play with the RB at center |
| 2023 | 15 | Down 27–0 at home as the No. 2 seed to the No. 7 seed — a first in NFL playoff history |
| 2024 | 3 | QB's season-ending surgery; lame-duck coach; both rivals play on Championship Sunday |
| 2025 | 8 | Micah Parsons traded to Green Bay one week before kickoff |

Seasons not listed received a bonus of 0. The despair streak (separate,
mechanical): +3 for each season beyond the first in a run of consecutive
losing seasons, capped at +9 — it adds 3 to 2001, 6 to 2002, and 3 to 2025.

## Sources

1. Wikipedia — *List of Dallas Cowboys seasons* (records, finishes,
   postseason results; compiles Pro Football Reference):
   https://en.wikipedia.org/wiki/List_of_Dallas_Cowboys_seasons
2. Wikipedia — *1995–96 NFL playoffs* (dates and scores for the divisional
   round, NFC Championship, and Super Bowl XXX):
   https://en.wikipedia.org/wiki/1995%E2%80%9396_NFL_playoffs
3. Wikipedia — *1995 Dallas Cowboys season* (Super Bowl XXX details; the
   drought described as the longest in the NFC):
   https://en.wikipedia.org/wiki/1995_Dallas_Cowboys_season
4. Pro Football Archives — 1995 Cowboys playoff game log (Jan 7 / Jan 14 /
   Jan 28, 1996 dates and scores):
   https://profootballarchives.com/playoffteams/1995nfldal.html
5. Last Word on Sports — "The Cowboys Are Alone In A Club Nobody Wants To
   Join" (drought context; every other NFC team has appeared since 2010;
   AP's three-straight-12-win-seasons stat):
   https://lastwordonsports.com/nfl/2026/11/21/cowboys-championship-drought/
6. Yardbarker / Adam Schefter — Washington's Jan 2025 divisional win leaving
   Dallas with the NFC's longest conference-championship drought:
   https://www.yardbarker.com/nfl/articles/adam_schefter_flames_cowboys_for_insane_nfc_championship_game_drought/s1_17114_41601868

## Caveats

- Game-level narrative details (e.g., the fumbled snap, the overturned
  catch, Crosby's 51-yarder, the four missed PATs, the Parsons trade date of
  Aug 28, 2025) are drawn from the widely documented historical record of
  those games; the scores, dates, and season outcomes above were each
  cross-checked against sources 1–4. Any detail that could not be confirmed
  was left out rather than approximated.
- The 2025 season (7–9–1, missed playoffs) is complete and included; the
  2026 season is in progress and excluded.
