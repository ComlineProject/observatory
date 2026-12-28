# Observatory

Comline's benchmark, fuzzing and conformance results over time, published at
<https://comlineproject.github.io/observatory/>. Every published version can be
opened, and any two (or more) compared.

It is built with [langsframew](https://github.com/Kinflou/langsframew), which
began here. This repository is Comline's configuration:

- [`sources.yaml`](sources.yaml): the Comline project, the repositories,
  every report the site reads, the conformance matrices and the components
  (format: langsframew's
  [`DATA.md`](https://github.com/Kinflou/langsframew/blob/v0.20.0/docs/reference/DATA.md)).
- [`site.yml`](.github/workflows/site.yml): collects and builds with
  langsframew's `build-site` action, then deploys to GitHub Pages: when a
  publish starts it (below), every few hours if there are new reports, daily,
  and on demand. The site's header says when that was, and from which reports.

Gates stay in each repository's own CI: this site only shows results.

## Producing reports

Producers publish with langsframew's actions; its
[CI guide](https://github.com/Kinflou/langsframew/blob/v0.20.0/docs/setting-up/CI.md) lists them
and their inputs:

```yaml
- uses: Kinflou/langsframew/.github/actions/publish-report@45e065ad02c19c22998dacfa58221e6465acf5a2 # v0.20.0
  with:
    reports: typescript.bench.json
    site: ComlineProject/observatory/site.yml
    site-token: ${{ secrets.OBSERVATORY_TOKEN }}
```

With `site`, the publish starts this site's build, which shows the report
minutes later. `OBSERVATORY_TOKEN` is a secret of the organization: a token that
can manage this repository's workflow runs, and can't change its files. Without
it, or when it has expired, the report waits for the schedule.

Every report goes to its repository's `reports` branch and names the commit it
measured, conformance claims reports included (`<name>.claims.json`, against
the specification's `features.json` or `codegen.json`).

These actions used to live here as `ComlineProject/observatory/.github/actions/…`.
References pinned to a commit from before the move (such as `6544a11`) still
run that commit's code.

## Running locally

From a langsframew checkout next to this one:

```sh
cargo run --release -- collect --sources ../observatory/sources.yaml --out site/static/data \
    --local runtime=../runtime --local specification=../specification
cd site && yarn install && yarn dev
```
