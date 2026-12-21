# Azohra forecasts

GitHub Actions operator that builds the shared Azohra forecast dataset. It runs on a schedule,
builds NOAA and ECCC weather products, and writes the results to a private Cloudflare R2 bucket.
[`azohra/acrophobia.ca`](https://github.com/azohra/acrophobia.ca) and
[`azohra/xc`](https://github.com/azohra/xc) read from that bucket — the websites and this
publisher are separate repos on purpose.

Every 15 minutes the workflow checks each provider for a new model run, builds the merged launch
catalogue (`--sites dataset --sites xc-sites.json`), publishes each completed model immediately,
and updates the dataset's `runs.json` index. The build engine is the published npm package
`@azohra/meteo.forecast`, pinned in `package.json`.

## Site catalogues and regional domains

Each run merges two site catalogues by `slug` in a single pass over the provider GRIB2 and NetCDF
feeds:

- **Dataset catalogue (`--sites dataset`)** — `sites.json` at the R2 bucket root, owned by
  `azohra/acrophobia.ca`'s admin UI (West Kootenay club launches). This operator only reads it and
  never writes it.
- **Pan-Canadian XC hubs (`--sites xc-sites.json`)** — tracked in this repository for `azohra/xc`,
  covering 19 cross-country corridors across BC, AB, SK, MB, YT, and ON.

Regional models (`hrdps-west`, `hrrr-conus`, `rrfs`, `reps`, `raqdps`, and GOES-18) skip launches
outside their domain automatically and record only the covered subset in each model's
`manifest.json`. Continental and global models (`hrdps-continental`, `rdps`, `gdps`, `gfs`,
`geps`) cover the full merged catalogue. Duplicate slugs with conflicting definitions fail the
build immediately.

## Configuration

Secrets in the `automation` environment (Settings → Environments), which only `main` can use:

- `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` — an R2 API token scoped to the dataset bucket only

And variables in the same environment:

- `R2_ENDPOINT` — `https://<account-id>.r2.cloudflarestorage.com`, passed to the engine as
  `METEO_S3_ENDPOINT`
- `METEO_R2_BUCKET` — the destination bucket name

Don't set `METEO_DATA_BASE`. Without it the engine reads its own publish state through the
authenticated S3 endpoint above; setting it switches the engine to the public HTTPS path instead,
which can't see what's already published.

Forks and pull requests don't get these secrets — the workflows only run on the default branch, on
schedule, or via manual dispatch from the repo owner.

## Local validation

The workflow bodies are [mise](https://mise.jdx.dev) tasks — `mise tasks` lists them. Anything
that writes to the bucket needs the credentials above in the environment and fails with the missing
name otherwise, and a single model can be rerun alone:

```sh
mise install                 # node + pnpm
mise run build:data:gfs      # build and publish one model
mise run build:data          # the full pass
```

Run `mise run check` before opening a PR. It verifies the frozen install, runs the pinned
engine's catalogue command into a temporary directory, checks the exported JSON and model slugs,
validates `xc-sites.json` with a dry-run build, and lints the workflows. The check needs no
credentials and touches no bucket; engine forecasting tests belong in Meteo.

## Changing a launch site

- **Acrophobia club launches:** add, move, or retire launches in the `acrophobia.ca` admin, which
  publishes the updated `sites.json` to R2.
- **XC hubs:** edit `xc-sites.json` via pull request here.

The next scheduled run picks up changes to either catalogue automatically, and the terrain job
(`meteo forecast terrain --sync --sites dataset --sites xc-sites.json`) regenerates
`site-context.json` whenever the merged site list moves — no manual step needed.

Site slugs are permanent: renaming a slug creates a new site, and the old slug's history is
retired, not carried forward.
