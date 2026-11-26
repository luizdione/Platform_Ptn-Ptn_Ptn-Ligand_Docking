# Installation Guide — Platform Ptn-Ptn & Ptn–Ligand Docking

This guide covers installing and running the containerized **Platform Ptn-Ptn & Ptn–Ligand Docking** on Windows 10/11 (Docker Desktop + WSL2) and Linux.

---

## 1. Prerequisites

| Requirement | Minimum | Recommended |
|---|---|---|
| OS | Windows 10/11 64-bit (WSL2) or Linux (x86_64) | Ubuntu 22.04/24.04 LTS or Windows 11 + WSL2 |
| Container runtime | Docker Engine 24+ / Docker Desktop 4.25+ with Compose v2 | Latest Docker Engine / Desktop |
| RAM | 16 GB | 32 GB+ (for OpenMM MD and HADDOCK3 refinement) |
| GPU *(optional)* | — | NVIDIA GPU (CUDA 12.x) + NVIDIA Container Toolkit (for OpenMM MD & Boltz-2) |
| Disk space | 15 GB free (images + work directories) | 50 GB+ SSD for trajectories and ensembles |

Verify Docker is available:

```bash
docker --version
docker compose version
```

---

## 2. Download the deployment package

Clone this distribution repository (or download a release archive from the **Releases** tab):

```bash
git clone https://github.com/luizdione/Platform_Ptn-Ptn_Ptn-Ligand_Docking.git
cd Platform_Ptn-Ptn_Ptn-Ligand_Docking
```

Create your local environment file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

---

## 3. Configure external data directories

Edit `.env` and point the variables to directories **outside** this repository where your structures, campaigns, and outputs will live:

```env
# Local directory for Protein-Ligand campaigns, poses, trajectories, and reports
DOCKING_DATA_DIR=/path/to/your/ligand_docking_data

# Local directory for Protein-Protein (Boltz-2 predictions, HADDOCK3 runs, gate verdicts)
PPI_DOCK_DATA_ROOT=/path/to/your/ppi_docking_data

# Dashboard port on localhost
LIGAND_DASHBOARD_PORT=5001
```

> **Important:** containers never store your data internally. Anything written outside the mounted `/data` or `/work` volume is discarded when a container stops.

---

## 4. Pull the published images

```bash
docker compose --profile ligand pull
docker compose --profile ppi pull
```

Or pull directly from GitHub Container Registry (GHCR):

```bash
docker pull ghcr.io/luizdione/platform_docking_suite:latest
docker pull ghcr.io/luizdione/ppi-haddock3:latest
```

---

## 5. Verify installation

### Protein–Ligand module

Check AutoDock Vina and campaign registry validation inside the container:

```bash
docker compose --profile ligand run --rm ligand-docking registry.py
```

Start the local web dashboard:

```bash
docker compose --profile ligand up -d
```

Open `http://127.0.0.1:5001` in your browser. To stop:

```bash
docker compose --profile ligand down
```

### Protein–Protein (HADDOCK3 refinement) module

Verify HADDOCK3 and the bundled CNS binary inside the container:

```bash
docker compose --profile ppi run --rm ppi-haddock3 --version
```

To execute a prepared pair configuration (`run-<pair>.cfg`, with `receptor.pdb`, `ligand.pdb`, and `ambig.tbl` in the same folder):

```bash
docker run --rm \
  -v "$PPI_DOCK_DATA_ROOT/<campaign>/haddock/<pair>:/work" \
  -w /work \
  ghcr.io/luizdione/ppi-haddock3:latest run-<pair>.cfg
```

---

## 6. Enabling NVIDIA GPU acceleration (optional)

For OpenMM molecular dynamics in the Protein–Ligand module:

- **Linux:** install the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) and restart Docker.
- **Windows:** ensure recent NVIDIA Game Ready / Studio drivers are installed; Docker Desktop with WSL2 automatically forwards CUDA GPUs.

Run with GPU access:

```bash
docker run --rm --gpus all \
  -v "$DOCKING_DATA_DIR:/data" \
  ghcr.io/luizdione/platform_docking_suite:latest \
  runner.py run --campaign DEMO01 --kind md
```

---

## 7. Updating

Pin specific release tags in `.env` for reproducible research (e.g., `LIGAND_IMAGE_TAG=2.7.2`, `PPI_HADDOCK_IMAGE_TAG=0.1.0`), or update to the latest published build:

```bash
git pull
docker compose --profile ligand --profile ppi pull
```

---

## 8. Troubleshooting

- **Dashboard shows no results:** verify `DOCKING_DATA_DIR` in `.env` points to an existing host folder and run `docker compose --profile ligand run --rm ligand-docking paths.py`.
- **Permission errors on Linux mounted volumes:** ensure the host data folder is writable by your user or pass `--user $(id -u):$(id -g)` to `docker run`.
- **Docker Desktop socket errors on Windows after an unclean shutdown:** restart Docker Desktop and run `wsl --shutdown` in PowerShell before reopening Docker Desktop.
- **Questions or research authorization requests:** contact <luiz.melo@ifrj.edu.br>.
