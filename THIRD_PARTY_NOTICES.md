# Third-Party Notices

**Platform Ptn-Ptn & Ptn–Ligand Docking** is distributed under its own licence (see [`LICENSE`](LICENSE)). That licence does **not** apply to the third-party components listed below. Each component retains its own licence and citation requirements, which prevail for that component.

---

## External scientific engines & libraries

| Component | Role in the platform | Licence | Upstream |
|---|---|---|---|
| **AutoDock Vina** | Protein–ligand docking engine | Apache 2.0 | <https://github.com/ccsb-scripps/AutoDock-Vina> |
| **OpenMM** | Molecular dynamics engine | MIT / LGPL | <https://openmm.org> |
| **HADDOCK3 / CNS** | Restraint-guided flexible refinement (PPI & protein–ligand) | Apache 2.0 (HADDOCK3); **CNS free for academic/non-profit use only** — commercial use requires separate CNS licensing | <https://github.com/haddocking/haddock3> |
| **Boltz-2** | Protein–ligand and protein–protein complex prediction | MIT | <https://github.com/jwohlwend/boltz> |
| **RDKit** | Cheminformatics (ADMET, toxicity, drug design) | BSD 3-Clause | <https://www.rdkit.org> |
| **Open Babel** | 3D conformer generation and PDBQT preparation (invoked as separate CLI) | GPL 2.0 | <https://openbabel.org> |
| **Meeko** | PDBQT preparation for AutoDock Vina | LGPL 2.1 | <https://github.com/forlilab/Meeko> |
| **Biopython** | Structure parsing and interface geometry (`NeighborSearch`) | Biopython Licence | <https://biopython.org> |
| **3Dmol.js** | WebGL 3D molecular viewer | BSD 3-Clause | <https://3dmol.org> |
| **Plotly.js** | Interactive scientific figures | MIT | <https://plotly.com/javascript/> |
| **FastAPI / Uvicorn** | PPI funnel web panel and HTTP bridge | MIT / BSD 3-Clause | <https://fastapi.tiangolo.com> |
| **Flask** | Protein–ligand screening dashboard | BSD 3-Clause | <https://flask.palletsprojects.com> |
| **NumPy, SciPy, Matplotlib, pandas** | Numerical computing and plotting | BSD 3-Clause | — |

---

## Important licensing notes

- **HADDOCK3 / CNS:** the `ppi-haddock3` container image packages third-party software (Debian, Python, HADDOCK3, and CNS). CNS is free for academic and non-profit research; commercial operation requires a separate licence directly from the CNS copyright holders.
- **Open Babel (GPL 2.0):** invoked exclusively as an external command-line executable, not linked as a library.
- **Public structural & chemical databases:** reference structures and compounds downloaded at runtime remain subject to their upstream terms:
  - RCSB Protein Data Bank — <https://www.rcsb.org/pages/usage-policy> (CC0 1.0)
  - ChEMBL — <https://chembl.gitbook.io/chembl-interface-documentation/about> (CC BY-SA 3.0)
- **IFRJ institutional logo:** institutional mark of the Instituto Federal de Educação, Ciência e Tecnologia do Rio de Janeiro (IFRJ), not covered by `LICENSE` and not granted for reuse.
