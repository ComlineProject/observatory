# Observatory

Comline's benchmark, fuzzing and conformance results over time, published at
<https://comlineproject.github.io/observatory/>. Every published version can be
opened, and any two (or more) compared.

It is built with [langsframew](https://github.com/Kinflou/langsframew), which
began here. This repository is Comline's configuration:

- [`sources.toml`](sources.toml): the repositories, every report the site
  reads, and the conformance matrices (format: langsframew's
  [`DATA.md`](https://github.com/Kinflou/langsframew/blob/v0.1.0/DATA.md)).
- [`site.yml`](.github/workflows/site.yml): collects and builds with
  langsframew's `build-site` action, then deploys to GitHub Pages, daily, a
  few times a day for new benchmark runs, and on demand.

Gates stay in each repository's own CI: this site only shows results.

## Producing reports

Producers publish with langsframew's actions; its
[README](https://github.com/Kinflou/langsframew#producing-reports) lists them
and their inputs:

```yaml
- uses: Kinflou/langsframew/.github/actions/publish-report@c0e224284c3aea8d18e05d2cc19ab9aacd58c6bc # v0.1.0
  with:
    reports: typescript.bench.json
```

The actions under [`.github/actions/`](.github/actions/) here
(`publish-report`, `report-size`, `report-fuzz`, `report-rust-compile`,
`report-rust-coverage`) take the same inputs and forward to langsframew's, so
references to them keep working.

## Running locally

From a langsframew checkout next to this one:

```sh
python3 collector/collect.py --sources ../observatory/sources.toml --out site/static/data \
    --local runtime=../runtime --local generation=../generation
cd site && npm ci && npm run dev
```
