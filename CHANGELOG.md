# Changelog

## [0.1.0] - unreleased (first publication)

### Changed (2026-12-11, the API is served from the CIAT server)
- The API is published at https://mosaicapi.alliance.cgiar.org (CIAT server, Jenkins) and the
  website reads it live. The static copy on GitHub Pages is retired: `.github/workflows/pages.yml`
  becomes `check.yml`, which only checks and tests; it no longer builds, harvests or deploys, and no
  longer listens to the catalogue's `catalog-updated` notice.
- Jenkins checks the published catalogue every 15 minutes and harvests when it changed
  (`deploy/server.sh check`).

### Fixed (2026-11-25, security review)
- CDH translator: a `temporal.date`, `start_date` or `end_date` that is not an ISO date (year,
  month, day or date-time, as the standard's `coverageDate`) becomes an issue of that record and
  is left out. Before, a value such as `"present"` reached the export, where `Temporal.years()`
  raised and stopped the whole publication.
- `Temporal.years()` returns `None` for a value it cannot read instead of raising.

### Fixed (2026-11-19, project audit of 2026-11-18)
- A source that returns no records when the previous harvest had some is a failure: its previous
  records are kept and the error recorded, instead of publishing the API without them.
- One unreadable record file, or one record that makes a translator raise, no longer fails the
  whole source: it becomes an issue of that record and its previous version, if any, is kept.
- Reused translations: the snapshot stores a fingerprint of the API code and the standard; when
  either changes, every record is translated again (before, records whose source file did not
  change kept a translation made by older code until the pipeline cache was lost).
- Issues of a reused record are carried over instead of disappearing on the next run.
- `harvest` exits 2 when some source failed; the pipeline publishes and then fails a final
  `alert` job, so the run is red. Every source failing (exit 1) still stops before publishing.
- A missing file read over https (404) counts as missing, like a local one: optional vocabularies
  work with `config/mosaic-api.published.yaml`.
- `docs/openapi.json` regenerated (it still had `QualityOut` and `missing_minimum`); a test now
  compares it with the code.
- Test fixtures of the standard refreshed (schemas, landscape vocabulary, schema-1 crosswalk,
  `processing_status` vocabulary).

### Added (2026-11-25, live API on the CIAT server)
- `Jenkinsfile`: deploys the live API to `/opt/mosaic-api` (port 4201, miniforge environment
  `mosaic-api`, Python 3.14) over SSH with a private key (Jenkins credential "SSH Username with
  private key"): update to `origin/main`, install, harvest, restart and wait for `/health`. A
  failed source makes the build unstable, not failed. Runs on each push to `main` and daily.
- `deploy/server.sh` (`install`, `harvest`, `restart`, `stop`, `status`), the same commands by hand.
- `config/mosaic-api.server.yaml`: everything over https from the published catalogue and the CDH.
- `deploy/requirements-server.txt`: dependencies pinned for Python 3.14 (tests pass on 3.14).
- `docs/deployment.md`.

### Changed (2026-11-13)
- Metadata completeness is no longer public: `quality` (record), `status` / `completeness`
  (summaries), the `status` facet and the landscapes' `complete` / `incomplete` / `missing_minimum`
  counts are removed from the responses. It is still computed at harvest; the gaps are reviewed
  internally (mosaic-standard `review/minimum_gaps`).

### Added
- Derived landscapes (2026-11-13): a national dataset without a bounding box covers the landscapes in
  its countries; a bounding box of a record that names its countries only matches landscapes in
  those countries.
- MOSAIC records link to their file in the catalogue (`records/<id>/record.yaml` on GitHub) as
  `provenance.record_url`, instead of the website's old dataset address.
- **More filters on `/v1/records`** (website redesign, 2026-11-12): `data_kind`, `access`, `license`
  and `processing_status`, next to `source`, `theme`, `landscape` and `geography`. Same rules (OR
  inside one filter, AND across filters, ids or labels); `include_facets=true` counts them too.
- **`resolution`** on `RecordSummary`: the spatial resolution as text ("30 m"), for result cards.
- **`processing_status`** (standard v0.2, optional): raw / processed / validated as declared by the
  contributor, on the resource and on `RecordSummary`. Never inferred: a record without it is
  `null`, counted as `not_specified`. The vocabulary is read when the standard has it, so the API
  still runs on an older build of the standard.

### Changed
- **Five endpoints, named like the catalogue** (ADR-0007, review of 2026-11-06): `/v1/sources`,
  `/v1/records`, `/v1/records/{source}/{id}`, `/v1/landscapes`, `/v1/landscapes/{code}` (static:
  `v1/records.json`, `v1/records/<source>/<id>.json`). `/v1/resources` is now `/v1/records`
  (`RecordSummary`, `RecordDetail`, `RecordPage`); `/v1/filters` is removed (the website keeps the
  filter options and labels).
- The catalogue keeps only records and landscape profiles; the standard and its tool are in
  MOSAIC-mfl/mosaic-standard. The pipeline clones both and builds with
  `python -m mosaic_catalog --catalog _catalog build`.
- **Standard v0.2** (mosaic-catalog ADR-0009): the MOSAIC record follows the CGIAR Climate Data Hub
  core. `Resource` and `ResourceDetail.record` use its names: `contact` (was `contacts`),
  `license` as an SPDX string plus `license_text`, `spatial.geography` / `spatial.landscapes`,
  `temporal.start_date` / `end_date`, `data[].locations[].url`, `data[].access_method`,
  `data[].geometry_type`, `structures[]` (data dictionary), `access: non-public`. Source format
  `mosaic-v0.2`. The CDH translator now copies the shared fields and only translates
  `cdh.domain`, `cdh.usage` and the climate extension; values it cannot place are issues.
- **Four endpoints** (ADR-0006): `GET /v1/sources`, `GET /v1/filters` (new: versions, totals,
  filter options with label and count, labels; replaces `manifest`, `facets` and `labels`),
  `GET /v1/resources` and `GET /v1/resources/{source}/{id}`, plus the landscape routes.
  Removed: `/v1/manifest`, `/v1/facets`, `/v1/labels`, `/v1/summaries` and the JSON-LD route.
- `/v1/resources` filters: `source`, `theme`, `landscape`, `geography` (plus `q`, sort, paging).
  Removed: `resource_type`, `data_kind`, `geometry`, `spatial`, `method`, `access`, `license`,
  `status`, `bbox`, `year_from`, `year_to`.
- Static export: in-browser search files under `v1/_index/` (internal); `docs/` with Swagger UI
  and a contract of the files on Pages, so `…/mosaic-api/docs/` works; the site root redirects
  there. `v1/resources.json` publishes the whole catalogue (Pages cannot filter).

### Added
- Pipeline `.github/workflows/pages.yml` (replaces `ci.yml` and `publish.yml`): `check` (lint,
  format, types, import layers, tests) on every pull request; from `main`, daily, by hand or on
  `catalog-updated`, `build` clones and builds MOSAIC-mfl/catalog, harvests with
  `config/mosaic-api.ci.yaml`, exports, and `deploy` publishes on GitHub Pages. Actions pinned
  by commit SHA.
- Landscape pages: `GET /v1/landscapes` and `GET /v1/landscapes/{code}` (static:
  `v1/landscapes.json`, `v1/landscapes/<CODE>.json`). Profiles come from mosaic-catalog's
  `dist/landscapes/` (port `LandscapeProfiles`, adapter `DistLandscapes`); the API adds each
  landscape's data status from the catalogue. A catalogue published without profiles gives an empty
  list, not an error.

### Fixed
- **A snapshot of an older model no longer breaks the harvest.** The snapshot file carries
  `snapshot_format` (2 = standard v0.2); one without it, or that does not validate (the v0.1
  snapshot in the pipeline's cache), is ignored with a warning and every record is translated again.
- **Filters, sorting and ids now ignore case, accents and symbols:**
  - `source=MOSAIC`, `geography=Perú`, `theme=Pressures / drivers`, `license=cc by 4.0`,
    `sort=Title` and `/v1/resources/MOSAIC/mfl-2026-079` all work;
  - a filter value can also be given by its label;
  - values that match nothing are reported in `warnings`;
  - one folding rule, `domain/text.py`, is used everywhere. It also handles ß, ø and æ, and keeps
    non-Latin letters, which the first version dropped.
- `/docs` was blank: the strict CSP blocked Swagger UI. The docs pages now get their own CSP
  (scripts and styles from cdn.jsdelivr.net only).

### Added (later)
- `GET /`: a browser (`Accept: text/html`) is redirected to `/docs`. Any other client gets a short
  JSON description. The decision uses content negotiation, not the User-Agent, so `fetch()` from the
  website is never redirected.

### Added
- Hexagonal core:
  - MOSAIC model (Pydantic, frozen);
  - facets: data kind, geometry, spatial, theme, landscape, geography, access, method, licence,
    source, status;
  - search (accent-insensitive, AND words, OR/AND filters, bbox, years, sort, pages);
  - DOI links across catalogues (`same_as`) and landscapes derived from bboxes;
  - JSON-LD (schema.org Dataset).
- Sources:
  - MOSAIC catalogue build (`mosaic_catalog`);
  - git YAML repositories (`git_yaml`: local checkout or GitHub tarball).
- Translators:
  - MOSAIC v0.1;
  - CGIAR Climate Data Hub v0.5 (from mosaic-catalog `crosswalks/cdh.yaml`).
- Quality computed with the MOSAIC level schemas, for every source.
- Harvest is incremental (SHA-256 per record) and resilient (a failing source keeps its previous
  records).
- FastAPI app, GET only:
  - routes: manifest, sources, facets, labels, resources (search), resource, JSON-LD, summaries;
  - errors as RFC 9457 problem+json;
  - security headers, CORS allow-list.
- Static exporter for GitHub Pages: hashed shards, manifest, one file per resource.
- CLI: `harvest`, `export`, `serve`, `openapi`.
- Docs: architecture, adding a source, security, ADR-0001…0005. CI and publish workflows (not
  active).
- First run: 119 resources (102 MOSAIC + 17 CDH); 14 complete, 105 incomplete.
