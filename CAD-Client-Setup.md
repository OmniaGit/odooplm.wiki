# CAD Client Setup

OdooPLM provides a **desktop client** that integrates your CAD editor with the Odoo server. It handles check-in / check-out of CAD files, revision creation, and the upload of parts, assemblies and drawings into Odoo as PLM documents.

Supported CAD editors include **SolidWorks, Solid Edge, Autodesk Inventor, AutoCAD, ThinkDesign, FreeCAD and DraftSight**.

> The client is a **proprietary** application distributed by OmniaSolutions on SourceForge. The server modules in this repository are open source (see [Modules Reference](Modules-Reference#licensing-notes)); the desktop client is not.

## 1. Download the client

| Build | Link |
|---|---|
| **Stable** | [Download from SourceForge](https://sourceforge.net/projects/openerpplm/files/latest/download) |
| **Development** | [SourceForge / Client / Development](https://sourceforge.net/projects/openerpplm/files/Client/Development/) |
| **Candidate** | [SourceForge / Client / Development](https://sourceforge.net/projects/openerpplm/files/Client/Development/) |

The stable build is recommended for production. Development/candidate builds expose newer features that may not yet be final.

## 2. Connection settings

Configure the client login screen with the address of your Odoo server, its port and protocol, the database name, and your Odoo user credentials. There is no fixed port: the right one depends on how the server is published.

| Server | Protocol | Port | Database |
|---|---|---|---|
| Odoo.sh and standard hosting | `http` | **80** | your database name |
| Public demo `v19.odooplm.cloud` | `https` | **443** | `odooplm` |
| [Docker](Docker) stack, local | `http` | **8069** | `odooplm` |
| Your own server behind a TLS proxy | `https` | **443** | your database name |

<p align="center">
  <img src="https://www.omniasolutions.website/web/image/11741/odooPLM_login.png" alt="OdooPLM client login" width="420">
</p>

> **Login over Odoo.sh / standard hosting:** use port **80** in HTTP. A step-by-step guide for logging in (including the Odoo.sh case) is here:
> [How to login OdooPLM to Odoo.sh](https://www.omniasolutions.website/blog/our-blog-1/post/login-odooplm-to-odoo-sh-34)

### Trying it without your own install

Two options:

- **A server of your own, in one command** — run the [Docker](Docker) stack (`-demo` tag for a populated database) and point the client straight at `http://<host>:8069`, database `odooplm`. A reverse proxy is only needed if you want TLS, not to reach the container.
- **The public demo** — point the client at:
  - **URL:** `https://v19.odooplm.cloud`
  - **Port:** `443`
  - **Database:** `odooplm`
  - **Username:** `admin`
  - **Password:** `admin`

  For a dedicated evaluation server, ask **info@omniasolutions.eu**.

## 3. Typical workflow from the CAD editor

Once connected, the client lets you:

1. **Upload / check-in** — push the active CAD document (and its linked components) into Odoo as PLM documents, creating the corresponding products automatically.
2. **Check-out** — lock a document for editing so other users can't overwrite it.
3. **Revise** — create a new controlled revision of a part/assembly and its drawing.
4. **Open from server** — browse the PLM structure and open documents directly in the CAD editor.

The exact menu names depend on your CAD editor, but the concepts (check-in, check-out, revise, release) are the same across all of them. See [Core Concepts](Core-Concepts) for what these states mean, and the [User Guide](User-Guide) for a full walkthrough.

The client communicates with Odoo over the **document REST API** exposed by the `plm` module (e.g. `/plm_document_upload/download`, `/plm/download`, `/plm/download_structure`). You normally never call these directly — the client does — but they're worth knowing about for integrations or debugging. The full set of endpoints used during login and upload is described in the [repository README](https://github.com/OmniaGit/odooplm#cad-client).

## Viewing 3D models and drawings in the browser

With the `plm_web_3d` module you don't even need the CAD editor to inspect a model. The web viewer (built on Three.js) opens engineering documents directly in Odoo and supports **3MF, STEP, GLTF, STL, OBJ, DXF and SVG**. Its features include:

- **Section planes** with a capped (stencil) cross-section view;
- a **measurement tool** with point/face snapping;
- **zoom-to-window**;
- per-part **colour and transparency** picker with persistence;
- a **markup system** integrated with the Odoo chatter;
- **model screenshots** saved as the attachment preview.

This makes it possible for non-engineers (sales, purchasing, shop floor) to review geometry without any CAD software installed.

## Troubleshooting connection

If the client cannot connect, the most common causes are:

- Wrong port or protocol — they must match how the server is published: **80** in `http` on Odoo.sh, **8069** in `http` on a local [Docker](Docker) stack, **443** in `https` behind your own TLS proxy. On a proxy that redirects 80 to 443, configure the client on 443 in `https` directly: the redirect is fine for a browser, but the client's XML-RPC layer does not follow it and the login fails.
- Wrong database name — if the server hosts multiple databases, the DB name must be set explicitly.
- Credentials — the user must exist in Odoo and have the PLM access rights.

More cases are listed in [FAQ & Troubleshooting](FAQ-Troubleshooting).
