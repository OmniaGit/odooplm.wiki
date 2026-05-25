<p align="center">
  <img src="https://www.omniasolutions.website/web/image/9652/odoo_plm_2019_light.png" alt="OdooPLM" width="420">
</p>

<h1 align="center">OdooPLM</h1>

<p align="center">
  <b>Open Source Product Lifecycle Management &amp; Product Data Management for Odoo</b><br>
  Native PLM/PDM integration with the main CAD editors — SolidWorks, Solid Edge, Inventor, AutoCAD, ThinkDesign, FreeCAD, DraftSight.
</p>

<p align="center">
  <a href="https://odooplm.omniasolutions.website/">Website</a> ·
  <a href="https://www.v15.odooplm.cloud">Live demo</a> ·
  <a href="Installation">Install</a> ·
  <a href="CAD-Client-Setup">CAD client</a> ·
  <a href="Modules-Reference">Modules</a> ·
  <a href="Contributing">Contribute</a>
</p>

---

## What is OdooPLM?

OdooPLM is a suite of Odoo modules that turns Odoo into a full **PLM/PDM** system. It manages the complete lifecycle of engineering products — CAD documents, revisions, engineering Bills of Materials (BOM), release workflows and the link between engineering and manufacturing — directly inside Odoo, with no separate PLM server.

The project has been developed by **OmniaSolutions** since 2010 (originally as *OpenERP PLM*) and currently targets **Odoo 19.0**. It is open source, written ~90% in Python.

### Key capabilities

- **CAD/PDM integration** — check-in / check-out of CAD files from a dedicated desktop client, with automatic handling of links between assemblies, parts and drawings.
- **Revision management** — controlled engineering revisions for both documents and products, with full history.
- **Engineering BOM** — manage engineering BOMs and keep them aligned with manufacturing (MRP) BOMs.
- **Release workflow** — `draft → confirmed → released → under modify → obsoleted` lifecycle, with custom workflow actions.
- **3D / drawing web preview** — view 3D models and DXF drawings directly in the Odoo web client.
- **Document synchronization** — mirror documents across multiple sites/servers.
- **Deep ERP integration** — reuses native Odoo Product, MRP, Sale, Purchase and Project, so PLM data flows straight into the rest of the ERP.

See the [README module catalogue](https://github.com/OmniaGit/odooplm#modules) for the full list of all ~35 modules, and [Modules Reference](Modules-Reference) for install and licensing notes.

---

## Quick links

### Live demo

A hosted instance is available for evaluation:

- **URL:** <https://www.v15.odooplm.cloud>
- **Username:** `odooplm`
- **Password:** `odooplm`

### Download the CAD client

The desktop client connects the CAD editors to your Odoo server.

- **Stable client:** [Download from SourceForge](https://sourceforge.net/projects/openerpplm/files/latest/download)
- **Development / Candidate builds:** [SourceForge / Client / Development](https://sourceforge.net/projects/openerpplm/files/Client/Development/)

Full client connection settings are documented in **[CAD Client Setup](CAD-Client-Setup)**.

### Documentation & media

- 📘 Official site: <https://odooplm.omniasolutions.website/>
- 📝 [Release notes / version history](https://www.omniasolutions.website/page/odoo-plm-release-history)
- 🎬 [Video tutorials](https://sourceforge.net/p/openerpplm/home/Video/)
- 📄 [Legacy documentation (pre-v11)](https://sourceforge.net/p/openerpplm/home/Documentation/)

---

## Getting started in 3 steps

1. **Install the server modules** — clone the repo into your Odoo addons path and install `plm`. See [Installation](Installation).
2. **Install and connect the CAD client** — download the client and point it at your server (HTTP, port 80). See [CAD Client Setup](CAD-Client-Setup).
3. **Learn the workflow** — understand revisions, BOMs and the release lifecycle in [Core Concepts](Core-Concepts), then follow the [User Guide](User-Guide).

---

## Need a test environment?

If you need a dedicated cloud server to evaluate the solution, email **info@omniasolutions.eu** and OmniaSolutions can provision one for you.

## Support & contributing

- 🐛 Found a bug or have a feature request? Open an [issue](https://github.com/OmniaGit/odooplm/issues).
- 🤝 Want to contribute code? Read the [Contributing](Contributing) guide first.
- 📧 Commercial support, training and implementation: **info@omniasolutions.eu**
