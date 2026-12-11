# The API on the CIAT server (Jenkins)

The API runs on a CIAT server, deployed by Jenkins, and is published at
https://mosaicapi.alliance.cgiar.org (documentation at `/docs`, health at `/health`). It serves the
contract in `docs/openapi.json`. The static copy that used to be published on GitHub Pages is
retired; the website reads this API.

| | |
|---|---|
| Folder | `/opt/mosaic-api` (a clone of this repository, branch `main`) |
| Address | https://mosaicapi.alliance.cgiar.org, through CIAT's proxy to port `4201` on the server |
| Python | conda environment `/home/mosaic-api/.miniforge3/envs/mosaic-api` (the server user's miniforge), Python 3.14 |
| Configuration | [config/mosaic-api.server.yaml](../config/mosaic-api.server.yaml) |
| Data | `state/snapshot.json` (harvested resources); logs in `logs/api.log` and `logs/harvest.log` |
| Pipeline | [Jenkinsfile](../Jenkinsfile), which runs [deploy/server.sh](../deploy/server.sh) over SSH |
| Dependencies | pinned in [deploy/requirements-server.txt](../deploy/requirements-server.txt) |

## How it works

The server reads everything over https from what is already published:

- the MOSAIC catalogue build (standard, records, landscape profiles) at `https://mosaic-mfl.github.io/catalog`;
- the CDH catalogue on GitHub.

It does not clone or build the catalogue.

Each Jenkins run:

1. **Updates the code.** It fast-forwards `/opt/mosaic-api` to `origin/main`; the first time, it clones the repository. It never deploys over local changes.
2. **Installs.** It installs the pinned dependencies and the package into the environment (`server.sh install`).
3. **Harvests** (`server.sh harvest`). The snapshot is incremental, so only changed records are translated again. A source that fails keeps its previous records: the build turns **unstable** (yellow) and the API is still restarted. If every source fails, the API keeps the previous snapshot.
4. **Restarts the API** and waits up to 30 s for `/health` (`server.sh restart`). If it does not answer, the build fails and shows the end of `logs/api.log`.

The API reads the snapshot when it starts, which is why every run restarts it. The restart takes a few seconds.

**When it runs:**

- after a push to `main` (`pollSCM`, within 15 minutes): it always deploys;
- every 15 minutes (`cron`): it first asks the server whether there is anything new (`server.sh check`, stage "Anything new?"). It deploys only when the published catalogue changed since the last harvest, or the last harvest is older than 24 hours (which picks up CDH changes). Otherwise the build stops there, grey, with the description "Nothing new";
- by hand (**Build Now**): it always deploys.

**How a catalogue merge reaches the live API.** After a merge, the catalogue's Publish workflow builds and publishes the catalogue on its GitHub Pages; its `manifest.json` carries the commit of the catalogue and of the standard it was built from. `server.sh check` reads that manifest and compares the two commits with `state/catalog.version`, which `server.sh harvest` writes after every harvest that did not fail completely. A new commit means a new harvest. A merged record is therefore live within about 15 minutes of the catalogue being published, and Jenkins needs no inbound access from GitHub. The settings are `MOSAIC_CATALOG_URL` (default `https://mosaic-mfl.github.io/catalog`) and `MOSAIC_MAX_AGE_H` (default 24).

The catalogue's Publish workflow also sends a notice after each merge (GitHub App, `repository_dispatch: catalog-updated`). It used to rebuild the static copy of the API; with that copy retired, nothing in this repository listens to it, and the job can be removed from the catalogue.

## Set up once

**On the server** (as the deploy user):

- Make sure `/opt/mosaic-api` exists and belongs to the deploy user. It should be empty, or already be a clone of this repository.
- The conda environment `mosaic-api` exists with Python 3.14 and pip: today `/home/mosaic-api/.miniforge3/envs/mosaic-api`, in the miniforge of the user `mosaic-api`.
  - The Jenkinsfile passes that full path as `CONDA_ENV`, and that miniforge's `conda.sh` as `CONDA_SH` (`SERVER_ENV`). If the environment moves, change both there.
  - Without `CONDA_SH`, `deploy/server.sh` looks in `~/.miniforge3`, `~/miniforge3`, `/opt/miniforge3`, `/opt/anaconda3`, `/opt/conda`, `~/anaconda3` and `~/miniconda3`.
  - When the environment is not found, it prints the environments that conda sees.
- Outbound https to `mosaic-mfl.github.io`, `github.com`, `codeload.github.com` and `raw.githubusercontent.com`. If the server goes out through a proxy, set `HTTPS_PROXY` for the deploy user; the API honours it.
- Port 4201 is open to whoever must reach the API (the website calls it from the browser).
- Optional: `fuser` (package `psmisc`), used to free the port if something else holds it.

**In Jenkins:**

1. Add two credentials:
   - `mosaic_api_host`: **Secret text**, the server's host name or IP;
   - `mosaic_api_deploy`: **SSH Username with private key**: the SSH user that owns `/opt/mosaic-api` and its private key, with a passphrase if the key has one. The matching public key goes in that user's `~/.ssh/authorized_keys` on the server.
   If they already exist under other ids, change the ids in the Jenkinsfile.
2. Create a **Pipeline** job with "Pipeline script from SCM":
   - Git: `https://github.com/MOSAIC-mfl/mosaic-api.git`
   - branch `*/main`
   - script path `Jenkinsfile`
   The job needs the **SSH Pipeline Steps** plugin (`sshCommand`).
3. Run it once with **Build Now**. The first run clones the repository and harvests every record, which takes about a minute.

## On the server by hand

Run from `/opt/mosaic-api`:

```sh
bash deploy/server.sh status     # running? what /health answers
bash deploy/server.sh harvest    # harvest now (the running API sees it after a restart)
bash deploy/server.sh restart
bash deploy/server.sh stop
tail -f logs/api.log
```

The defaults (`MOSAIC_API_HOME=/opt/mosaic-api`, `MOSAIC_API_PORT=4201`, `CONDA_ENV=mosaic-api`) can be changed with these environment variables. The header of `deploy/server.sh` lists them all.

## Website

The website reads this API: in its deployment workflow, `PUBLIC_MOSAIC_API_MODE: live` and `PUBLIC_MOSAIC_API_URL: https://mosaicapi.alliance.cgiar.org`. The origins allowed to call the API from a browser are in `http.cors_origins` of the server configuration; the website's origin, `https://mosaic-mfl.github.io`, is there.

## Updating dependencies

`deploy/requirements-server.txt` pins every package for Python 3.14 on Linux. After changing `pyproject.toml`, regenerate the file with the command in its header, run the tests on Python 3.14 and merge. The next deploy installs the new versions.
