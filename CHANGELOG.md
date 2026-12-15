# Changelog

All notable changes to the datasets and their documentation are recorded here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Football dataset sample: 43 seasons and 9,091 matches across the Champions League (25 seasons), La Liga, Premier League and Serie A (6 seasons each), as CSV and XLSX.
- Football dataset card (`football/README.md`) with coverage, the actual column schema, nested-field format with a verified parser, field availability by season and known issues.
- READMEs for each competition, with per-season match counts and date ranges.
- Frictionless Data Package descriptor (`football/datapackage.json`) and table schema (`football/schema.json`).
- `CONTRIBUTING.md`, `CITATION.cff`, `.gitattributes` and `.gitignore`.

### Changed

- **License changed from MIT to [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)**, which is designed for data and covers database rights. The paid full archive is licensed separately.
- Copyright holder named as SCADIP Limited.
- Repository README rewritten as a dataset catalog for the SCADIP Sports Data API.
- Folders and files renamed to lowercase kebab-case: `championsleague` → `champions-league`, `laliga` → `la-liga`, `premier` → `premier-league`, `seriea` → `serie-a`. Files are named `<YYYY>_<YYYY>-<competition>.<ext>`.
- `.gitattributes` keeps CSV files at LF line endings in the repository.
- Football pitch illustration (`football/assets/football-pitch.png`) replaced with an original drawing made for this repository.

### Fixed

- Column names corrected in all files: `awayshotsontarge` → `awayshotsontarget`, `homegoal` → `homegoals` (so home and away columns match), and `awaygoliesaves` / `homegoliesaves` → `awaygoaliesaves` / `homegoaliesaves`.
- `leagueid` `CHAMPION` corrected to `CHAMPIONS` in 23 Champions League rows.
- Champions League `attendance` written with `.` as thousands separator (`10.000`) converted to plain integers (`10000`) in 1,280 rows.
- XLSX files: 421 Champions League `attendance` values that Excel had read as decimals (`68` instead of 68,000) corrected, and text attendance values stored as numbers. Every XLSX file now matches its CSV.
- `dategame` corrected for two 1999/00 Champions League semi-finals (Real Madrid v Bayern München, 3 May 2000; Bayern München v Real Madrid, 9 May 2000) to match `shortdate`, which agrees with published match records.
- 30 event cells where the closing quote after the minute was missing (for example `{'Pedro':'19''}`) repaired to the standard format (`{'Pedro':'19'''}`), without changing any player or minute: Champions League 2009/10 (8) and 2016/17 (21), Premier League 2000/01 (1). Every event cell can now be parsed.
- La Liga 1951/52 and 1952/53: each row was missing the trailing empty `attendance` field (31 fields instead of 32). The field was added, and the two files were converted from CRLF to LF line endings. All files now pass Frictionless validation with no errors.
- Champions League round names in `matchweek` translated to English (736 rows): `1/16 final` → `Round of 32`, `octavos` → `Round of 16`, `cuartos` → `Quarter-finals`, `semifinales` → `Semi-finals`, `final` → `Final`. In 1991/92, the first and second rounds had been labelled `cuartos` and `semifinales`; they are now `Round of 32` and `Round of 16`.
- Champions League 1997/98: two Bundesliga matches included by mistake (Dortmund 0–2 Bayern München, 11 Nov 1997, and Bayern München 4–0 Dortmund, 9 May 1998, with `matchweek` `17` and `34`) replaced with the real quarter-final between those clubs: Bayern München 0–0 Dortmund (4 Mar 1998, attendance 60,000) and Dortmund 1–0 Bayern München after extra time (18 Mar 1998, Chapuisat 109', attendance 48,500), including substitutions. Source: RSSSF. Cards are not recorded for these two matches.
- La Liga 1951/52 and 1952/53: event cells without a comma were written without CSV quotes (252 rows). They are now quoted like in every other file. No values changed.
- Event-cell parser in `football/README.md` replaced: the previous one (`ast.literal_eval`) dropped apostrophes from player names, for example Eto'o became "Etoo".

### Removed

- Placeholder file `football/assets/test.txt`.
