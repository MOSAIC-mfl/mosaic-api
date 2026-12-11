# mosaic-api

> **Status: v0.1.0, first publication.** Repository: https://github.com/MOSAIC-mfl/mosaic-api.
> API: https://mosaicapi.alliance.cgiar.org · documentation: https://mosaicapi.alliance.cgiar.org/docs
> Served from a CIAT server, deployed by Jenkins ([docs/deployment.md](docs/deployment.md)).

Read-only API of **MOSAIC**, a network of metadata. It reads several catalogues, translates their
records into the **MOSAIC metadata model** (standard v0.2, built on the CGIAR Climate Data Hub core), and serves them as JSON to the website and to anyone
else. The catalogues are the MOSAIC catalogue itself and the CGIAR Climate Data Hub, with others to
follow. Every resource keeps its provenance: MOSAIC links to the data where it lives.

```
 catalogues (repos / APIs)        mosaic-api                                         consumers
 ┌─────────────────────┐   harvest ┌──────────────────────────────────────────────┐   ┌──────────┐
 │ MOSAIC catalog dist │──────────▶│ source adapters → translators → CORE          │──▶│ website  │
 │ cdh-catalog (YAML)  │──────────▶│ (MOSAIC model, quality, filters, search,      │   │ others   │
 │ … (STAC, Dataverse) │──────────▶│  cross-catalogue links)  → FastAPI / exporter │   └──────────┘
 └─────────────────────┘           └──────────────────────────────────────────────┘
```

- **Hexagonal.** The core (domain + use cases) knows no framework, no file format and no source.
  Each catalogue is an adapter plus a translator. Adding a catalogue does not touch the core
  ([docs/adding-a-source.md](docs/adding-a-source.md)).
- **No database.** `harvest` writes one snapshot file and the FastAPI app serves it, live on a
  CIAT server (Jenkins, [docs/deployment.md](docs/deployment.md)). `export` can still write the
  same responses as static files, for local previews.
- **Typed end to end.** Pydantic v2 models, `mypy --strict`, an OpenAPI contract the website
  generates its TypeScript types from, and `import-linter` enforcing the layers.

## Use

Python 3.10+.

```sh
pip install -e ".[dev]"
python -m mosaic_api harvest        # read the sources in config/mosaic-api.yaml -> state/snapshot.json
                                    # exit 0 all read; 2 a source failed (kept its previous records); 1 all failed
python -m mosaic_api serve          # live API on http://127.0.0.1:8000 (docs at /docs)
python -m mosaic_api export         # static API -> site/ (what GitHub Pages serves)
python -m mosaic_api openapi --out docs/openapi.json   # the contract; a test fails when it is behind the code
pytest -q && ruff check src tests && mypy src && lint-imports
```

Local layout expected by the default config (repos side by side):

```
<workspace>/
  mosaic-api/            this repo
  catalog/               MOSAIC-mfl/catalog (records, landscape profiles)
  catalog/dist/          built with MOSAIC-mfl/mosaic-standard:
                         python -m mosaic_catalog --catalog ../catalog build --out ../catalog/dist
  mosaic-standard/       MOSAIC-mfl/mosaic-standard (the standard and its tool; pip install -e .)
  cdh/cdh-catalog/       CDH records (git clone)
```

Another layout: copy `config/mosaic-api.yaml`, change its paths, and point `MOSAIC_API_CONFIG` to
the copy.

## Checks (GitHub Actions)

[.github/workflows/check.yml](.github/workflows/check.yml) runs `ruff check`, `ruff format --check`,
`mypy`, `lint-imports` and `pytest` on every pull request and every push to `main`. It publishes
nothing: the API is deployed by Jenkins.

## Deployment (Jenkins)

[Jenkinsfile](Jenkinsfile) deploys the API to `/opt/mosaic-api` on a CIAT server, published at
https://mosaicapi.alliance.cgiar.org (port 4201 behind CIAT's proxy, conda environment
`mosaic-api`, Python 3.14): it updates the code, installs the pinned dependencies, harvests with
[config/mosaic-api.server.yaml](config/mosaic-api.server.yaml) (all https, from the published
catalogue and the CDH) and restarts the API. It deploys on each push to `main`, within 15 minutes
of a new published catalogue, and at least once a day. Set-up and commands:
[docs/deployment.md](docs/deployment.md).

## Endpoints (v1)

Five, nothing else ([ADR-0007](docs/adr/0007-five-endpoints-records.md)):

| Endpoint | Static export (`export`) | What |
|---|---|---|
| `GET /v1/sources` | `v1/sources.json` | The catalogues MOSAIC reads (MOSAIC, CGIAR Climate Data Hub, …): records, last harvest, errors |
| `GET /v1/records?q=&source=&theme=&landscape=&geography=` | `v1/records.json` (the whole catalogue, no filters) | The records: search and filters, sorted and paged; `include_facets=true` adds the count of each filter value over all the results |
| `GET /v1/records/{source}/{id}` | `v1/records/{source}/{id}.json` | One record: the MOSAIC record, provenance |
| `GET /v1/landscapes` | `v1/landscapes.json` | Every living landscape: its page sections, dataset counts, the records its profile names |
| `GET /v1/landscapes/{code}` | `v1/landscapes/{CODE}.json` | One landscape page: its profile and its data status |

The names follow the catalogue (`records/`, `landscapes/`). There is no filters endpoint: the
website keeps the filter options and their labels, and counts them over the records it receives.

Documentation: https://mosaicapi.alliance.cgiar.org/docs (Swagger UI, "Try it out" works). The full
contract is https://mosaicapi.alliance.cgiar.org/openapi.json, kept in the repository as
[docs/openapi.json](docs/openapi.json).

**Filters** of `/v1/records`: `source`, `theme`, `landscape`, `geography`. Values are
comma-separated, combined with OR inside a filter and AND across filters; a value can be given by
its id or by its label, ignoring case, accents and symbols (`geography=Perú` = `PER`). Also `q`
(every word must appear), `sort` (`relevance`, `title`, `updated`, `year`), `order`, `page`,
`page_size` (at most 100).

**The static export has no `?q=` and no filters:** files ignore the query string.
`v1/records.json` is the whole catalogue (every card carries its filter values in `facets`). It is
used only for local previews; the website reads the live API, where search and filters run on the
server.

Landscape profiles are written in the catalogue (`landscapes/<CODE>/`, published in its
`dist/landscapes/`) and read from the same place as the standard. The API serves them as published
and adds what only the catalogue knows: which records cover the landscape, by kind, theme and access
(`data_status`). The code is case-insensitive in the live API (`KEN-LVB` or `ken-lvb`);
the files of the static export use capitals.

## Documentation

- [docs/architecture.md](docs/architecture.md): layers, flows, the static export, how the website uses the API.
- [docs/adding-a-source.md](docs/adding-a-source.md): connect a new catalogue.
- [docs/security.md](docs/security.md): threats and measures.
- [docs/deployment.md](docs/deployment.md): the live API on the CIAT server (Jenkins).
- [docs/adr/](docs/adr/): decisions.
- [CHANGELOG.md](CHANGELOG.md).

## Rules for changes

- A branch per topic, pull request, green checks (`check` runs on every pull request).
- Lizeth reviews changes to the model, the translators or what is published.
