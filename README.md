# Observatory

Comline's benchmark, fuzzing and conformance results over time, published at
<https://comlineproject.github.io/observatory/>. Every published version can be
opened, and any two (or more) compared.

It is built with [langsframew](https://github.com/Kinflou/langsframew), which
began here. This repository is Comline's configuration:

- [`sources.toml`](sources.toml): the repositories, every report the site
  reads, and the conformance matrices (format: langsframew's
  [`DATA.md`](https://github.com/Kinflou/langsframew/blob/v0.2.0/DATA.md)).
- [`site.yml`](.github/workflows/site.yml): collects and builds with
  langsframew's `build-site` action, then deploys to GitHub Pages, daily, a
  few times a day for new benchmark runs, and on demand.

Gates stay in each repository's own CI: this site only shows results.

## Producing reports

Producers publish with langsframew's actions; its
[CI guide](https://github.com/Kinflou/langsframew/blob/main/docs/CI.md#producing-reports) lists them
and their inputs:

```yaml
- uses: Kinflou/langsframew/.github/actions/publish-report@7238032fa1e261410546c18e8ceef865994733b7 # v0.2.0
  with:
    reports: typescript.bench.json
```

These actions used to live here as `ComlineProject/observatory/.github/actions/…`.
References pinned to a commit from before the move (such as `6544a11`) still
run that commit's code.

## Running locally

From a langsframew checkout next to this one:

```sh
python3 collector/collect.py --sources ../observatory/sources.toml --out site/static/data \
    --local runtime=../runtime --local generation=../generation
cd site && npm ci && npm run dev
```
