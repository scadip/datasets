# SCADIP Datasets

Open sample datasets from [SCADIP](https://www.scadip.com/), published as part of the **Sports Data API** offering.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

This repository holds curated, analysis-ready historical data in plain CSV (and Excel) files. It is a public **sample** of the larger SCADIP archive: the seasons included here are free to use, and the remaining seasons are available on request (see [Data availability](#data-availability)).

## Datasets

| Dataset | Domain | Competitions | Seasons in this repo | Matches | Formats |
| --- | --- | --- | ---: | ---: | --- |
| [Football](./football) | Sports | Champions League, La Liga, Premier League, Serie A | 43 | 9,091 | CSV, XLSX |

Each dataset folder contains its own `README.md` (dataset card) describing coverage, schema, known issues and usage examples, and a machine-readable [`datapackage.json`](https://datapackage.org/) (Frictionless Data Package).

## Repository layout

```text
.
├── README.md                  # This file: catalog of datasets
├── CHANGELOG.md               # Notable changes to the data and docs
├── CONTRIBUTING.md            # How to report data errors or contribute
├── CITATION.cff               # How to cite this repository
├── LICENSE
└── football/
    ├── README.md              # Dataset card: coverage, schema, known issues
    ├── datapackage.json       # Frictionless Data Package descriptor
    ├── schema.json            # Table schema shared by all files
    ├── assets/
    ├── champions-league/      # <season>-champions-league.{csv,xlsx}
    ├── la-liga/               # <season>-la-liga.{csv,xlsx}
    ├── premier-league/        # <season>-premier-league.{csv,xlsx}
    └── serie-a/               # <season>-serie-a.{csv,xlsx}
```

### Conventions

- **One file per competition and season**, named `<YYYY>_<YYYY>-<competition>.<ext>`, for example `2002_2003-premier-league.csv`.
- **CSV is the canonical format.** It is UTF-8, comma-separated, with a header row and LF line endings. Each `.xlsx` file is a convenience copy of its CSV for spreadsheet users. Where they differ, the CSV is correct.
- All files of a dataset share the same columns, so they can be concatenated directly.
- Folder and file names use lowercase kebab-case.

## Quick start

```bash
git clone https://github.com/scadip/datasets.git
```

```python
import glob
import pandas as pd

files = sorted(glob.glob("datasets/football/premier-league/*.csv"))
matches = pd.concat((pd.read_csv(f) for f in files), ignore_index=True)
print(matches[["shortdate", "hometeam", "homegoals", "awaygoals", "awayteam"]].head())
```

See each dataset's README for field definitions and parsing helpers.

## Data availability

The files in this repository are a sample. The full archive (more seasons, more competitions) is offered through SCADIP's Sports Data API. For access to additional seasons, contact [ldipotet@scadip.com](mailto:ldipotet@scadip.com).

The full archive is licensed separately under commercial terms. The open license below applies only to the files published in this repository.

## Contributing and data corrections

Found an error in a match? Please open an issue. See [CONTRIBUTING.md](./CONTRIBUTING.md) for what to include.

## Citation

If you use these data in research or publications, please cite them as described in [CITATION.cff](./CITATION.cff). On GitHub, use the **Cite this repository** button.

## Disclaimer

The data is compiled from various public sources and provided "as is" for informational purposes, without warranty of completeness or accuracy. See the disclaimer in each dataset's README.

## License

The data in this repository is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The full legal text is in [LICENSE](./LICENSE).

You may use, share and adapt the data for any purpose, including commercially, as long as you give appropriate credit.

### How to attribute

Include a credit like this wherever you use or publish the data:

> Data: [SCADIP Limited](https://www.scadip.com/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

If you changed the data (filtered, cleaned, merged or reformatted it), add *"Modified"* to the credit. Attribution must not suggest that SCADIP endorses you or your use.

The SCADIP name and logo are not covered by this license.

---

© 2026 SCADIP Limited
