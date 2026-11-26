# Platform Ptn-Ptn & Ptn–Ligand Docking

[![Licence](https://img.shields.io/badge/licence-Custom%20Non--Commercial-orange)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-GHCR-2496ED)](INSTALL.md)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--2445--9943-A6CE39)](https://orcid.org/0000-0003-2445-9943)

An **umbrella platform for computational structural biology and molecular docking** that unifies two complementary workflows under one installation and governance model:

1. **Protein–Ligand Docking & Screening** *(formerly `Platform_docking_suite`)* — structure-based antiparasitic and small-molecule virtual screening with a declarative campaign registry, AutoDock Vina, OpenMM molecular dynamics, Boltz-2, ADMET, toxicity/selectivity, drug design, and β-cyclodextrin formulation modules.
2. **Protein–Protein (PPI) Confidence Funnel** *(formerly `Platform_ppi_docking`)* — an auditable two-gate funnel that takes an AI-predicted protein–protein complex (Boltz-2), evaluates interface confidence (`ipTM`, `ipSAE`, interface PAE, pLDDT, BSA, heavy-atom contacts), runs restraint-guided flexible refinement in HADDOCK3 (including non-circular homologous-template restraints), and certifies pairs ready for molecular dynamics.

> **Public distribution repository:** this repository holds the installation guides, container deployment configuration (`docker-compose.yml`), licence, citation metadata, and published releases. **Source code is maintained in a private development repository, and no research data or experimental results are published here.** All input structures, trajectories, and outputs stay strictly on the user's machine.

---

## Architecture overview

```
Platform Ptn-Ptn & Ptn–Ligand Docking
│
├── Module A — Protein–Ligand Screening
│     Declarative Registry (targets × ligands × protocols)
│       ├── Docking: AutoDock Vina
│       ├── Structure / Affinity: Boltz-2
│       ├── Molecular Dynamics: OpenMM (replicas + resume)
│       ├── Cheminformatics: ADMET, Toxicity/Selectivity, FBDD/BRICS/GA, β-Cyclodextrin
│       └── Dashboard: Web UI (port 5001) + Provenance Runner (run.json)
│
└── Module B — Protein–Protein (PPI) Confidence Funnel
      AI Complex Prediction (Boltz-2, external)
        ├── Scoring Engine: ipTM · interface ipTM · ipSAE · interface PAE · BSA · contacts
        ├── GATE 1: Explicit accept/reject verdict with auditable thresholds
        ├── Split + Interface AIRs (model-based or non-circular homologous template)
        ├── HADDOCK3 Refinement (containerized CNS runner)
        ├── GATE 2: CAPRI DockQ / i-RMSD verdict -> MD-ready pair
        └── Dashboard & HTTP Bridge: FastAPI panel + job queue
```

### Core principles

1. **Zero research data in the repository or containers.** Every container mounts an external host directory at `/data`; nothing experimental is baked into images.
2. **System peculiarities live in configuration, not hidden code.** Targets, cofactors, oligomeric states, macrocycle flexibility, and PPI gate thresholds are declarative and versioned per run.
3. **Never degrade silently or approve by omission.** Missing decisive metrics reject explicitly (`MISSING`), and quality gates record full provenance for every verdict.

---

## Quick start (Docker)

Full installation prerequisites (Windows Docker Desktop / WSL2, Linux, NVIDIA GPU setup, and offline usage) are detailed in [`INSTALL.md`](INSTALL.md).

### 1. Download deployment configuration

```bash
git clone https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking.git
cd Platform_Ptn-Ptn_Ptn-Ligand_Docking
cp .env.example .env
```

Edit `.env` and set `DOCKING_DATA_DIR` / `PPI_DOCK_DATA_ROOT` to your local data folders.

### 2. Pull the container images

```bash
docker pull ghcr.io/luizdione/platform_docking_suite:latest
docker pull ghcr.io/luizdione/ppi-haddock3:latest
```

### 3. Run Protein–Ligand Docking (Dashboard or CLI job)

```bash
# Start the web dashboard on http://127.0.0.1:5001
docker compose --profile ligand up -d

# Or run a single docking campaign job (GPU optional)
docker compose --profile ligand run --rm ligand-docking \
  runner.py run --campaign DEMO01 --kind docking
```

### 4. Run Protein–Protein (HADDOCK3 refinement container)

```bash
docker run --rm \
  -v "$PPI_DOCK_DATA_ROOT/<campaign>/haddock/<pair>:/work" \
  -w /work \
  ghcr.io/luizdione/ppi-haddock3:latest run-<pair>.cfg
```

> **Releases:** versioned installation bundles, release notes, and SHA-256 checksums are published on the [**Releases**](https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking/releases) page.

---

## Documentation

| File | Description |
|---|---|
| [`INSTALL.md`](INSTALL.md) | Step-by-step installation, GPU setup, volume mounts, and troubleshooting |
| [`docker-compose.yml`](docker-compose.yml) | Container orchestration for Protein–Ligand and Protein–Protein modules |
| [`.env.example`](.env.example) | Environment variables template for external data paths and image tags |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | Third-party engines, licences, and academic-use notices (including CNS/HADDOCK3) |
| [`LICENSE`](LICENSE) | Bilingual licence (Portuguese prevailing under Brazilian Law) |
| [`CITATION.cff`](CITATION.cff) | Machine-readable citation metadata |

---

## Licence

Use is governed by [`LICENSE`](LICENSE) — a custom non-OSI licence (bilingual; the Portuguese text prevails):

- **Personal use and teaching:** free, no permission needed.
- **Research use:** allowed **only with the author's prior written authorization**, requested by e-mail to <luiz.melo@ifrj.edu.br> (covers dissertations, theses, reports, grants, preprints, articles, posters, presentations, and patents). Evaluating the software without generating research data counts as personal use.
- **Commercial use:** not permitted under this licence. Contact the author to negotiate a specific licence.
- **Redistribution, modification, and derivative works:** not permitted without written authorization.

Third-party scientific engines keep their own licences — see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). In particular, **HADDOCK3/CNS** is free for academic/non-profit use and requires separate CNS licensing for commercial use.

Your data stays yours: the platform runs locally in your environment, and the author neither collects nor accesses any input or output data.

---

## Citation

If authorized research use leads to a publication, cite this platform according to [`CITATION.cff`](CITATION.cff):

> De-Melo, L.D.B. *Platform Ptn-Ptn & Ptn–Ligand Docking: unified umbrella platform for protein–protein and protein–ligand molecular docking*, version 1.0.0. Instituto Federal de Educação, Ciência e Tecnologia do Rio de Janeiro (IFRJ). <https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking>

Please also cite the underlying scientific methods and engines you actually executed (AutoDock Vina, OpenMM, HADDOCK3, Boltz-2, RDKit, Open Babel, ipSAE — Dunbrack *et al.*, 2025; DockQ — Basu & Wallner, *PLoS ONE* 2016).

---

## Author

**Luiz Dione Barbosa De-Melo** (De-Melo, L.D.B.)  
Instituto Federal de Educação, Ciência e Tecnologia do Rio de Janeiro (IFRJ), Rio de Janeiro, Brazil  
ORCID [0000-0003-2445-9943](https://orcid.org/0000-0003-2445-9943) · <luiz.melo@ifrj.edu.br>
