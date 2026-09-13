# Run OdooPLM with Docker

The fastest way to get a working OdooPLM server is the official Docker image. It carries Odoo with the **whole community PLM suite already in the addons path**, and it creates and initialises the database on the first boot — no database wizard, no Python dependency to install by hand.

The images and the Compose stack live in a separate repository: **<https://github.com/OmniaGit/DockerOdooPLM>** (branch `19.0`).

## Quick start

```bash
git clone --branch 19.0 https://github.com/OmniaGit/DockerOdooPLM.git odooplm-19
cd odooplm-19
docker compose up
```

Then open <http://localhost:8069>.

The stack brings up Odoo plus PostgreSQL, creates the `odooplm` database and installs the PLM modules on the first start.

| Item | Value |
|---|---|
| Web | port **8069** |
| Websocket / longpolling | port **8072** |
| Database | `odooplm` |
| PostgreSQL credentials | `odoo` / `odoo` |
| Base image | `odoo:19.0` |

## The two variants

| Variant | Size | Contains |
|---|---|---|
| **full** | ~4.4 GB | the CAD conversion stack (`cadquery`, `ezdxf`, `matplotlib`, `numpy-stl`, `to-3mf`), so `plm_automated_convertion` can batch-convert STEP to 3MF, STL and PNG previews |
| **slim** | ~2.5 GB | the same modules without the conversion stack, for teams that do not convert |

Both variants ship **every community PLM module** in the addons path; you still choose from the Odoo **Apps** menu which ones to install.

## Demo images

Each variant also has a `-demo` tag that boots on an already populated database — the same content the [`plm_demo`](Modules-Reference#plm_demo) module installs: the **LSU-100** sample product over three BOM levels, its 3D models, the ballooned assembly drawings and the spare parts manual that prints from them.

Demo images log in with **`admin` / `admin`**.

## Image names

Published on both registries:

| Registry | Tags |
|---|---|
| **GitHub Container Registry** | `ghcr.io/omniagit/odooplm:19.0`<br>`ghcr.io/omniagit/odooplm:19.0-slim`<br>`ghcr.io/omniagit/odooplm:19.0-demo`<br>`ghcr.io/omniagit/odooplm:19.0-slim-demo` |
| **Docker Hub** | `mboscolo/odooplm:19.0`<br>`mboscolo/odooplm:19.0-slim`<br>`mboscolo/odooplm:19.0-demo`<br>`mboscolo/odooplm:19.0-slim-demo` |

Pull one directly if you don't want the Compose stack:

```bash
docker pull ghcr.io/omniagit/odooplm:19.0-demo
```

The images are **rebuilt every week**, against both the PLM sources and the official Odoo image, and every build is started and verified before it is published.

## Resetting a demo stack

```bash
docker compose down --volumes   # deletes the database and the filestore
docker compose up               # rebuilds it from scratch
```

## Connecting the CAD client to a container

Point the client straight at `http://<host>:8069` with the database `odooplm` — port and protocol are fields on its login screen, so nothing has to sit in front of the container (see [CAD Client Setup](CAD-Client-Setup)). A reverse proxy is only needed for TLS, and in that case the client goes to **443 in `https`**, not to 80: a 301 from 80 is fine for a browser, but the client's XML-RPC layer does not follow it.

## Which install should I use?

| Situation | Path |
|---|---|
| Evaluating OdooPLM, demo, training | the `-demo` image on this page |
| New deployment, no existing Odoo | the Compose stack on this page |
| Existing Odoo instance to extend | [Installation](Installation) — clone into the addons path |

## Next steps

- ➡️ [Core Concepts](Core-Concepts) — revisions, engineering BOMs, the release lifecycle.
- ➡️ [User Guide](User-Guide) — the everyday tasks, step by step.
- ➡️ [CAD Client Setup](CAD-Client-Setup) — connect SolidWorks / Solid Edge / Inventor / AutoCAD.
