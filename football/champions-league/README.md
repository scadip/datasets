# UEFA Champions League

Europe's premier club competition, known as the European Cup until 1992. Matches include group-stage and knockout fixtures.

Part of the [European Football Matches Dataset](../README.md). See the parent README for the full schema, the format of nested event fields, and loading examples.

| | |
| --- | --- |
| `leagueid` | `CHAMPIONS` |
| Seasons in this folder | 25 |
| Matches in this folder | 2,722 |
| Full archive | 1955/56 – 2018/19 |

## Seasons

| Season | Matches | Teams | First match | Last match | Files |
| --- | ---: | ---: | --- | --- | --- |
| 1955/1956 | 29 | 16 | 1955-09-04 | 1956-06-13 | [csv](./1955_1956-champions-league.csv) · [xlsx](./1955_1956-champions-league.xlsx) |
| 1957/1958 | 48 | 24 | 1957-09-04 | 1958-05-28 | [csv](./1957_1958-champions-league.csv) · [xlsx](./1957_1958-champions-league.xlsx) |
| 1972/1973 | 57 | 30 | 1972-09-13 | 1973-05-30 | [csv](./1972_1973-champions-league.csv) · [xlsx](./1972_1973-champions-league.xlsx) |
| 1974/1975 | 55 | 29 | 1974-09-18 | 1975-05-28 | [csv](./1974_1975-champions-league.csv) · [xlsx](./1974_1975-champions-league.xlsx) |
| 1976/1977 | 61 | 32 | 1976-09-14 | 1977-05-25 | [csv](./1976_1977-champions-league.csv) · [xlsx](./1976_1977-champions-league.xlsx) |
| 1991/1992 | 73 | 32 | 1991-09-17 | 1992-05-20 | [csv](./1991_1992-champions-league.csv) · [xlsx](./1991_1992-champions-league.xlsx) |
| 1996/1997 | 61 | 16 | 1996-09-11 | 1997-05-28 | [csv](./1996_1997-champions-league.csv) · [xlsx](./1996_1997-champions-league.xlsx) |
| 1997/1998 | 85 | 24 | 1997-09-17 | 1998-05-20 | [csv](./1997_1998-champions-league.csv) · [xlsx](./1997_1998-champions-league.xlsx) |
| 1999/2000 | 157 | 32 | 1999-09-14 | 2000-05-24 | [csv](./1999_2000-champions-league.csv) · [xlsx](./1999_2000-champions-league.xlsx) |
| 2000/2001 | 157 | 32 | 2000-09-12 | 2001-05-23 | [csv](./2000_2001-champions-league.csv) · [xlsx](./2000_2001-champions-league.xlsx) |
| 2001/2002 | 157 | 32 | 2001-09-11 | 2002-05-15 | [csv](./2001_2002-champions-league.csv) · [xlsx](./2001_2002-champions-league.xlsx) |
| 2002/2003 | 157 | 32 | 2002-09-17 | 2003-05-28 | [csv](./2002_2003-champions-league.csv) · [xlsx](./2002_2003-champions-league.xlsx) |
| 2003/2004 | 125 | 32 | 2003-09-16 | 2004-05-26 | [csv](./2003_2004-champions-league.csv) · [xlsx](./2003_2004-champions-league.xlsx) |
| 2007/2008 | 125 | 32 | 2007-09-18 | 2008-05-21 | [csv](./2007_2008-champions-league.csv) · [xlsx](./2007_2008-champions-league.xlsx) |
| 2008/2009 | 125 | 32 | 2008-09-16 | 2009-05-27 | [csv](./2008_2009-champions-league.csv) · [xlsx](./2008_2009-champions-league.xlsx) |
| 2009/2010 | 125 | 32 | 2009-09-15 | 2010-05-22 | [csv](./2009_2010-champions-league.csv) · [xlsx](./2009_2010-champions-league.xlsx) |
| 2010/2011 | 125 | 32 | 2010-09-14 | 2011-05-28 | [csv](./2010_2011-champions-league.csv) · [xlsx](./2010_2011-champions-league.xlsx) |
| 2011/2012 | 125 | 32 | 2011-09-13 | 2012-05-19 | [csv](./2011_2012-champions-league.csv) · [xlsx](./2011_2012-champions-league.xlsx) |
| 2012/2013 | 125 | 32 | 2012-09-18 | 2013-05-25 | [csv](./2012_2013-champions-league.csv) · [xlsx](./2012_2013-champions-league.xlsx) |
| 2013/2014 | 125 | 32 | 2013-09-17 | 2014-05-24 | [csv](./2013_2014-champions-league.csv) · [xlsx](./2013_2014-champions-league.xlsx) |
| 2014/2015 | 125 | 32 | 2014-09-16 | 2015-06-06 | [csv](./2014_2015-champions-league.csv) · [xlsx](./2014_2015-champions-league.xlsx) |
| 2015/2016 | 125 | 32 | 2015-09-15 | 2016-05-28 | [csv](./2015_2016-champions-league.csv) · [xlsx](./2015_2016-champions-league.xlsx) |
| 2016/2017 | 125 | 32 | 2016-09-13 | 2017-06-03 | [csv](./2016_2017-champions-league.csv) · [xlsx](./2016_2017-champions-league.xlsx) |
| 2017/2018 | 125 | 32 | 2017-09-12 | 2018-05-26 | [csv](./2017_2018-champions-league.csv) · [xlsx](./2017_2018-champions-league.xlsx) |
| 2018/2019 | 125 | 32 | 2018-09-18 | 2019-06-01 | [csv](./2018_2019-champions-league.csv) · [xlsx](./2018_2019-champions-league.xlsx) |

## `matchweek` in this competition

`matchweek` holds the group-stage matchday or the knockout round:

| Value | Round |
| --- | --- |
| `1` – `6` | Group stage matchday |
| `Round of 32` | Knockout round with about 32 teams (the first round or preliminary round in older seasons) |
| `Round of 16` | Knockout round with 16 teams |
| `Quarter-finals` | Quarter-finals |
| `Semi-finals` | Semi-finals |
| `Final` | Final |

Older seasons were played as straight knockouts, so those seasons only have round names. In 1991/92, the two knockout rounds before the group stage are `Round of 32` and `Round of 16`.

