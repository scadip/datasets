# Contributing

Thank you for helping improve SCADIP Datasets. The most valuable contributions are **reports of data errors** with a source we can check.

## Reporting a data error

Open an issue at <https://github.com/scadip/datasets/issues> and include:

1. **File**, for example `football/premier-league/2002_2003-premier-league.csv`.
2. **Match**: date (`shortdate`), home team and away team.
3. **Column** and the **current value**.
4. **Correct value**.
5. **Source**: a link or reference that confirms the correct value.

Check the dataset's *Known issues* section first, for example [football/README.md](./football/README.md#known-issues): those problems are already tracked.

## Proposing changes by pull request

- Edit the **CSV** file. CSV is the canonical format, and maintainers regenerate the matching `.xlsx` file.
- Keep the header row, column order, UTF-8 encoding and LF line endings unchanged.
- Change only the rows you are correcting, so the diff is easy to review.
- Describe each correction and its source in the pull request.
- If a change affects coverage or schema, update the dataset README and `datapackage.json`, and add an entry to [CHANGELOG.md](./CHANGELOG.md).

## Adding a new dataset

New datasets go in a top-level folder named in lowercase kebab-case. Each one needs:

- a `README.md` dataset card: summary, coverage, file layout, schema, known issues, disclaimer and contact;
- a `datapackage.json` descriptor ([Frictionless Data Package](https://datapackage.org/));
- one file per logical partition (for example per season), named `<partition>-<dataset>.<ext>`;
- an entry in the catalog table of the root [README.md](./README.md).

## Validating

```bash
pip install frictionless
frictionless validate football/datapackage.json
```

## License of contributions

By submitting a correction or pull request, you agree that your contribution is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), the same license as the data.

## Contact

For anything that is not suited to a public issue, write to [ldipotet@scadip.com](mailto:ldipotet@scadip.com).
