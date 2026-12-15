# European Football Matches Dataset

Match-level historical data for four European competitions: the **UEFA Champions League**, **La Liga** (Spain), the **Premier League** (England) and **Serie A** (Italy). Each row is one match, with the final score, the scorers, assists, cards, substitutions, and (for recent seasons) team statistics such as possession, shots, corners and fouls.

![Football pitch](assets/football-pitch.png)

## Contents

- [Summary](#summary)
- [Coverage](#coverage)
- [Files](#files)
- [Schema](#schema)
- [Nested event fields](#nested-event-fields)
- [Loading the data](#loading-the-data)
- [Field availability over time](#field-availability-over-time)
- [Known issues](#known-issues)
- [Seasons under revision](#seasons-under-revision)
- [Disclaimer](#disclaimer)
- [Contact](#contact)

## Summary

| | |
| --- | --- |
| Unit of observation | One match |
| Files | 43 seasons, each as CSV and XLSX |
| Matches | 9,091 |
| Columns | 32 (same in every file) |
| Encoding | UTF-8, comma-separated, header row |
| Machine-readable schema | [`datapackage.json`](./datapackage.json) |

## Coverage

This repository contains a **sample** of the SCADIP football archive.

| Competition | Folder | `leagueid` | Seasons in this repo | Matches | Full archive |
| --- | --- | --- | --- | ---: | --- |
| UEFA Champions League | [`champions-league/`](./champions-league) | `CHAMPIONS` | 25 seasons between 1955/56 and 2018/19 | 2,722 | 1955/56 – 2018/19 |
| La Liga | [`la-liga/`](./la-liga) | `LALIGA` | 1950/51 – 1952/53, 2000/01 – 2002/03 | 1,860 | 1929/30 – 2018/19 |
| Premier League (English First Division before 1992) | [`premier-league/`](./premier-league) | `PRML` | 1950/51 – 1952/53, 2000/01 – 2002/03 | 2,526 | 1946/47 – 2019/20 |
| Serie A | [`serie-a/`](./serie-a) | `SERIEA` | 1950/51 – 1952/53, 2000/01 – 2002/03 | 1,983 | 1928/29 – 2018/19 |

Seasons in the full archive that are not in this repository are available on request (see [Contact](#contact)).

## Files

```text
football/
├── datapackage.json
├── schema.json
├── champions-league/<YYYY>_<YYYY>-champions-league.{csv,xlsx}
├── la-liga/<YYYY>_<YYYY>-la-liga.{csv,xlsx}
├── premier-league/<YYYY>_<YYYY>-premier-league.{csv,xlsx}
└── serie-a/<YYYY>_<YYYY>-serie-a.{csv,xlsx}
```

- The CSV files are canonical. Each XLSX file has the same rows and columns as its CSV, with `shortdate` stored as an Excel date.
- Rows within a file are not sorted. Sort by `dategame` or `shortdate` if order matters.

## Schema

Column names are given exactly as they appear in the files. Empty cells mean the value is unknown or not recorded for that match.

### Match

| Column | Type | Description | Example |
| --- | --- | --- | --- |
| `leagueid` | string | Competition code: `CHAMPIONS`, `LALIGA`, `PRML`, `SERIEA` | `PRML` |
| `season` | string | Season, `YYYY/YYYY` | `2002/2003` |
| `matchweek` | string | Round of the match. For leagues: matchday number (`1`, `2`, …). For the Champions League: group matchday, or the knockout round (`Round of 32`, `Round of 16`, `Quarter-finals`, `Semi-finals`, `Final`; see [champions-league/](./champions-league)) | `26` |
| `dategame` | integer | Kick-off date and time as a Unix timestamp in **milliseconds**. The time is the local kick-off time stored as if it were UTC, so read it as UTC to get the local date and time. `00:00` means the time is unknown. Negative for dates before 1970 | `1044115200000` |
| `shortdate` | date | Match date, `YYYY-MM-DD` | `2003-02-01` |
| `attendance` | integer | Spectators at the match | `32085` |

### Teams and score

| Column | Type | Description |
| --- | --- | --- |
| `hometeam` | string | Home team name |
| `homegoals` | integer | Goals scored by the home team |
| `awayteam` | string | Away team name |
| `awaygoals` | integer | Goals scored by the away team |

### Events (nested, see [below](#nested-event-fields))

| Home column | Away column | Description |
| --- | --- | --- |
| `homegoalsplayer` | `awaygoalsplayer` | Scorers and the minutes they scored |
| `homeassistplayer` | `awayassistplayer` | Assisting players and minutes |
| `homecardsyellow` | `awaycardsyellow` | Yellow cards: player and minute |
| `homecardsred` | `awaycardsred` | Straight red cards: player and minute |
| `homecardsyellowred` | `awaycardsyellowred` | Second yellow (red) cards: player and minute |
| `homesubstitution` | `awaysubstitution` | Substitutions: player in, player out, minute |

### Team statistics

| Home column | Away column | Type | Description |
| --- | --- | --- | --- |
| `homepossession` | `awaypossession` | number | Ball possession, percent |
| `homeshotsontarget` | `awayshotsontarget` | integer | Shots on target |
| `homecorners` | `awaycorners` | integer | Corners taken |
| `homefouls` | `awayfouls` | integer | Fouls committed |
| `homegoaliesaves` | `awaygoaliesaves` | integer | Saves by the goalkeeper |

## Nested event fields

The event columns hold a dictionary literal mapping a **player name** to a **value**. Each minute is followed by the minute mark `'`, written doubled (`''`) because it sits inside a single-quoted string:

| Column | Raw value | Meaning |
| --- | --- | --- |
| `homegoalsplayer` | `{'R. Giggs':'22''','R. Van Nistelrooy':'15'''}` | Giggs scored at 22', Van Nistelrooy at 15' |
| `homegoalsplayer` | `{'Jørgen Sørensen':'24'',51'',81'''}` | One player, three goals: 24', 51', 81' |
| `homesubstitution` | `{'P. Scholes':'D. Beckham,69'''}` | Scholes came on for Beckham at 69' |
| `awaysubstitution` | `{'Mateo Kovačić':'Luka Modrić,90''+1'}` | Stoppage time: Kovačić came on for Modrić at 90'+1 |

Inside a quoted string, an apostrophe is written twice. This applies to the minute mark and to names: `'S. Eto''o'` is Samuel Eto'o. Parse the cells with this function. Avoid `ast.literal_eval`: it silently drops apostrophes from names, so Eto'o becomes "Etoo".

```python
import re

_PAIR = re.compile(r"'((?:[^']|'')*)':'((?:[^']|'')*)'(?=,|\}$)")

def parse_events(value):
    """Parse a nested event cell into {player: [minutes or details]}."""
    if not isinstance(value, str) or not value.strip():
        return {}
    value = value.strip()
    matches = list(_PAIR.finditer(value))
    if "{" + ",".join(m.group(0) for m in matches) + "}" != value:
        return None  # not in the expected format
    return {
        name.replace("''", "'"): [p.replace("'", "").strip() for p in val.split(",") if p.strip()]
        for name, val in (m.groups() for m in matches)
    }

parse_events("{'Jørgen Sørensen':'24'',51'',81'''}")
# {'Jørgen Sørensen': ['24', '51', '81']}

parse_events("{'P. Scholes':'D. Beckham,69'''}")
# {'P. Scholes': ['D. Beckham', '69']}   # substitutions: [player out, minute]

parse_events("{'D. Stankovic':'82''','S. Eto''o':'12'''}")
# {'D. Stankovic': ['82'], "S. Eto'o": ['12']}
```

This parses all 39,033 non-empty event cells.

## Loading the data

**Python (pandas)**

```python
import glob
import pandas as pd

files = sorted(glob.glob("football/*/*.csv"))
matches = pd.concat((pd.read_csv(f) for f in files), ignore_index=True)

matches["kickoff"] = pd.to_datetime(matches["dategame"], unit="ms")  # local kick-off time
matches["home_scorers"] = matches["homegoalsplayer"].map(parse_events)
```

**R**

```r
files <- list.files("football", pattern = "\\.csv$", recursive = TRUE, full.names = TRUE)
matches <- do.call(rbind, lapply(files, read.csv, encoding = "UTF-8"))
```

**Frictionless**

```python
from frictionless import Package
package = Package("football/datapackage.json")
rows = package.get_resource("premier-league-2002-2003").read_rows()
```

## Field availability over time

Older seasons have fewer fields recorded. Share of matches with a value, for the seasons in this repository:

| Field group | Champions League | La Liga | Premier League | Serie A |
| --- | --- | --- | --- | --- |
| Score, teams, date, round | All seasons | All seasons | All seasons | All seasons |
| Scorers | All seasons | All seasons | All seasons | All seasons |
| Attendance | All seasons | Not recorded | All seasons | 2000/01+ |
| Cards | 1972/73+ (partial until 1999/00) | 2000/01+ | 2000/01+ | 2000/01+ |
| Substitutions | 1972/73+ | 2000/01+ (occasional in the 1950s) | 2000/01+ | 2000/01+ |
| Assists | 2008/09+ (~85%) | 2000/01+ (partial) | 2000/01+ (~80%) | Partial |
| Shots on target, corners, fouls | 2011/12+ | Not recorded | 2000/01+ | Not recorded |
| Goalkeeper saves | 2011/12+ | Not recorded | Not recorded | Not recorded |
| Possession | 2013/14+ | Not recorded | Not recorded | Not recorded |

## Known issues

There are no known data issues in the current files. Problems found and fixed so far are listed in [CHANGELOG.md](../CHANGELOG.md). If you find an error, please report it (see [CONTRIBUTING.md](../CONTRIBUTING.md)).

## Seasons under revision

A season is *under revision* when, despite review, its data has significant inconsistencies that may affect reliability. These seasons are excluded from the dataset but can be provided on request:

- **La Liga:** 1928/29, 1996/97
- **Serie A:** 1928/29, 1945/46, 1947/48, 1952/53, 1964/65, 1965/66
- **Premier League:** 1987/88

> Note: Serie A 1952/53 is listed as under revision but is included in this sample (305 of 306 matches). Use it with care.

## Disclaimer

The data is gathered from various sources and provided for informational purposes only. While every effort is made to ensure its accuracy and reliability, errors or discrepancies may occur due to human mistakes or inconsistencies in the original sources.

SCADIP does not assume responsibility for the completeness, accuracy or reliability of the data, and accepts no liability for any loss, damage or inconvenience caused by reliance on it. Verify the information independently and use it at your own discretion.

## Contact

For the full archive, seasons under revision, corrections or questions: [ldipotet@scadip.com](mailto:ldipotet@scadip.com).

## License

This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit it as:

> Data: [SCADIP Limited](https://www.scadip.com/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

See [How to attribute](../README.md#how-to-attribute) for details.
