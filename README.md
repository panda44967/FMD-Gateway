# FMD Compliance Gateway — a prototype for verifying supplier Full Material Declarations

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.1-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Django REST Framework](https://img.shields.io/badge/DRF-3.15-red?logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Prototype-orange)]()

> An independent prototype (Sep 2026 – present) exploring how supplier Full Material
> Declarations (FMDs) could be checked programmatically: normalized storage,
> mass-balance validation, and re-evaluation when a regulatory threshold changes.
> **This is a working prototype, not a production deployment**, and it is not a
> compliance tool — outputs are exploratory and must not be used for regulatory
> decisions. All data in this repository is synthetic or sample data.

I built this from eight years of regulatory compliance work (RoHS / REACH
material-declaration review), where checking whether declared substances add
up — and re-checking every affected part when a regulation changes — was slow
manual work. The prototype models that problem in Django to see how much of it
can be automated.

---

## Screenshots

| Reviewer workspace (`index.html`) | Supplier view (`supplier.html`) |
| :---: | :---: |
| ![Reviewer workspace](screenshots/dashboard_overview.png) | ![Supplier view](screenshots/supplier_portal.png) |
| *Part list with compliance status and review queue (synthetic data).* | *Supplier-scoped declaration view.* |

| Product BOM roll-up (sample product) |
| :---: |
| ![Product BOM roll-up](screenshots/bom_rollup.png) |
| *Multi-level bill of materials with rolled-up substance totals.* |

---

## The problem it explores

Suppliers declare the chemical composition of parts in inconsistent formats.
Three recurring difficulties motivated this prototype:

1. **Declarations that don't add up.** Declared substance weights for a
   homogeneous material should total roughly 100%. Totals far from 100%
   usually mean missing or inconsistent data.
2. **Regulation changes.** When a restricted-substance list or threshold
   changes (e.g. EU RoHS limits, the REACH SVHC candidate list), every part
   containing the affected substance needs re-checking.
3. **Confidential composition.** Suppliers sometimes withhold part of a
   formulation as confidential business information (CBI), which limits how
   complete any automated check can be.

---

## What the prototype does

- **Normalized schema** (`fmd_core/models.py`): suppliers, parts, homogeneous
  materials, substance declarations, regulatory rules, and part revisions in a
  relational model (SQLite), instead of spreadsheet-shaped storage.
- **Mass-balance validation**: declarations whose substance weights fall
  outside a 98%–102% tolerance are flagged (`mass_balance_valid = False`)
  instead of being silently accepted.
- **Rule evaluation** (`fmd_core/evaluator.py`): checks declarations against
  seeded regulatory rules modelled on EU RoHS, EU REACH SVHC, PFAS, and
  Taiwan RoHS (CNS 15663), including a RoHS Annex III exemption case and a
  simple CBI rule (unspecified chemistry above a set share is flagged as a
  data gap pending attestation). Rules are hand-seeded sample data, not a
  live regulatory feed.
- **Event-driven re-evaluation**: when a rule threshold changes, parts
  containing the affected substance (looked up by CAS number) are re-checked
  programmatically rather than re-audited one by one.
- **Part revisions**: overwriting a declaration keeps the previous version as
  a `PartRevision` record, so changes can be inspected afterwards.
- **Supplier-scoped view**: the supplier page filters data by supplier code
  (`/supplier/?vendor=<SUPPLIER_CODE>`). This is a prototype-level filter,
  not production authentication or tenant isolation.
- **Document-extraction demo** (`fmd_core/ai_parser.py`): returns sample
  extraction payloads for demonstration. It does **not** perform real
  AI/OCR parsing of supplier documents.

### Architecture sketch

```mermaid
flowchart TD
    V["Supplier view (supplier.html)"] -->|"Declaration upload / form"| INGEST["Ingestion & normalization"]
    INGEST --> MB["Mass-balance check: 98% - 102%"]
    MB --> EVAL["Rule evaluator (seeded sample rules)"]
    RULES["Sample rules: RoHS / REACH SVHC / PFAS / Taiwan RoHS"] --> EVAL
    EVAL --> DB[("SQLite, normalized schema")]
    DB --> UI["Reviewer workspace (index.html)"]
    DB --> RE["Re-evaluation on rule change (by CAS number)"]
    RE --> EVAL
```

---

## Tech stack

| Layer | Technology |
| :--- | :--- |
| Backend | Python 3.12 / Django 5.1 |
| API | Django REST Framework |
| Spreadsheet / PDF handling | OpenPyXL / PyPDF / ReportLab |
| Frontend | Vanilla JavaScript / HTML / CSS (no build step) |
| Database | SQLite |
| Tests | Django test runner |

---

## Repository structure

```plaintext
├── fmd_core/            # Core app: models, evaluator, views, demo parser, tests
├── fmd_server/          # Django project configuration
├── screenshots/         # UI screenshots (synthetic data)
├── scripts/             # Offline check scripts
├── test_samples/        # Sample supplier declarations for testing
├── references/          # Public regulation / specification documents consulted
├── index.html           # Reviewer workspace
├── supplier.html        # Supplier-scoped view
├── app.js / engine.js   # Frontend logic
├── styles.css
├── seed_data.py         # Seeds synthetic suppliers, parts, and sample rules
├── manage.py
├── requirements.txt
└── LICENSE              # MIT
```

---

## Running locally

Prerequisites: Python 3.10+ (developed on 3.12) and Git.

```bash
git clone https://github.com/panda44967/FMD-Gateway.git
cd FMD-Gateway

python -m venv .venv
# Windows (PowerShell): .\.venv\Scripts\Activate.ps1
# macOS / Linux:        source .venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python seed_data.py
python manage.py runserver 127.0.0.1:8008
```

- Reviewer workspace: `http://127.0.0.1:8008/`
- Supplier view: `http://127.0.0.1:8008/supplier/?vendor=SUP-TI-001`

## Tests

```bash
python manage.py test
```

The suite covers declaration parsing and evaluation, re-evaluation after a
rule change, the CBI data-gap rule, part-revision creation, and the RoHS
Annex III exemption case.

## Main API endpoints

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/fmd/upload/` | `POST` | Upload a CSV/Excel declaration; runs mass-balance check and rule screening. |
| `/api/parts/` | `GET` | List parts with compliance status and material trees. |
| `/api/parts/{id}/` | `GET`, `PATCH` | Part detail; update CBI attestation flag and reviewer notes. |
| `/api/regulations/reevaluate/` | `POST` | Re-run evaluation of parts against current rules. |
| `/api/regulations/sync/` | `POST` | Simulate a regulatory-list update and show affected parts. |
| `/api/regulations/status/` | `GET` | Summarize seeded rule counts by regulation. |
| `/api/fmd/ai-extract/` | `POST` | Demo document-extraction payload (sample data, not real parsing). |
| `/api/supplier/context/` | `GET` | Supplier-scoped data for the supplier view. |

---

## Limitations

- Prototype only: no production authentication, no live regulatory data feed,
  rules and parts are seeded sample data.
- Document extraction is a demo returning sample payloads.
- Not validated against real supplier declarations and not a compliance tool.

## References consulted

- EU RoHS Directive 2011/65/EU and Delegated Directive (EU) 2015/863
- EU REACH Regulation (EC) No 1907/2006 (SVHC candidate list)
- Taiwan CNS 15663 (Taiwan RoHS)
- US EPA TSCA PFAS reporting rule

## License

MIT — see [LICENSE](LICENSE).
