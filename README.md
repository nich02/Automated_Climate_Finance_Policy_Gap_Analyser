# Automated Climate Finance Policy Gap Analyser

This notebook compares internal climate-policy PDFs with a requirements library,
then produces a gap register and PDF report.

## Set up

Use Python 3.12 to create and activate a virtual environment:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name climate-gap-analyser --display-name "Python (Climate Gap Analyser)"
jupyter lab climate_gap_analyser.ipynb
```

Select the **Python (Climate Gap Analyser)** kernel in JupyterLab.

## Provide input files

The notebook accepts a ZIP archive containing:

- One or more text-based policy PDFs (numbered section headings such as `3.1 Scenario analysis` are recommended).
- A `requirements_library.csv` file.

Run the notebook's setup cell. If the files are not already beside the notebook,
use the upload control that appears to select the ZIP, then run the setup cell
again before running the remaining cells. The archive is extracted to a
temporary directory. Alternatively, set `CLIMATE_GAP_INPUT_ZIP` to a ZIP path
before starting Jupyter for non-interactive use.

Results are written to `gap_outputs/` as `gap_register.csv`,
`gap_register.xlsx`, and `gap_analysis_report.pdf`. By default, retrieval uses
the notebook's TF-IDF fallback. To use sentence-transformer embeddings, install
the optional model dependency with `python -m pip install -r requirements-semantic.txt`;
model weights are downloaded on first use. Set
`OPENROUTER_API_KEY` to enable optional LLM refinement; without it, analysis
remains rule-based.

The requirement texts are paraphrased screening aids, not legal advice. Verify
results against primary sources before making compliance decisions.
========================================================================================================================================
# Automated Climate Finance Policy Gap Analyser

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![FAISS](https://img.shields.io/badge/Vector%20Search-FAISS-0052CC)
![NLP](https://img.shields.io/badge/Embeddings-all--MiniLM--L6--v2-FF9900)
![LLM](https://img.shields.io/badge/Optional%20LLM-Gemini%202.5%20Flash-1d6b57)
![Output](https://img.shields.io/badge/Reports-Excel%20%7C%20CSV%20%7C%20PDF-14323a)

> **Core Question:** *Does our internal documentation cover what external climate-finance regulations and standards expect, and where are the gaps?*[cite: 15]

An AI-assisted regulatory compliance and ESG policy review pipeline built for sustainability specialists, climate risk analysts, and banking compliance teams[cite: 15]. It ingests internal policy PDFs, compares them clause-by-clause against a structured library of international and local regulatory requirements, flags aspirational or outdated wording, and produces an **audit-ready Gap Register (Excel/CSV)** and an **executive PDF report**[cite: 15].

---

## Why This Matters

Keeping internal bank policies aligned with fast-moving sustainability regulations is a core responsibility in ESG and climate risk roles—and doing it manually across dozens of documents is slow and error-prone. This project demonstrates how **hybrid semantic retrieval (FAISS + embeddings)**, **deterministic rule-based evidence checking**, and **optional LLM refinement** can turn raw policy libraries into a transparent, repeatable, and defensible compliance review workflow[cite: 15].

---

## Regulatory Frameworks, Standards & Taxonomies Covered

The bundled `requirements_library.csv` evaluates 27 atomic, paraphrased requirements across **6 local and international regimes** (and can be easily expanded to any framework you report under):

| Regime / Standard | Requirements | Key Topics Assessed | Obligation Profile |
| :--- | :---: | :--- | :--- |
| **IFRS S2** *(Kenya adoption scheduled from 1 Jan 2027)* | 6 | Governance, scenario analysis, GHG emissions, transition plans, targets, risk identification | Mandatory |
| **CBK Guidance on Climate-Related Risk Management (2021)** | 5 | Strategy, risk integration, metrics & targets, internal reporting, disclosure | Expected |
| **CBK Green Taxonomy & Climate Risk Disclosure Framework (2025)** | 2 | Taxonomy classification, standardized disclosure templates | Mandatory / Expected |
| **Basel Committee Climate Principles (2022)** | 6 | Capital adequacy, risk appetite, data, stress testing, credit risk, concentration | Expected |
| **ICMA Green Bond Principles (GBP)** | 5 | Use of proceeds, evaluation & selection, management of proceeds, reporting, external review | Good Practice / Voluntary |
| **EU CSRD / revised ESRS** *(conditional on entity scope)* | 3 | Double materiality, ESRS alignment, external assurance | Conditional[cite: 15] |

> *Disclaimer: The bundled requirement texts are paraphrased summaries for screening and demonstration purposes—not legal text. Always confirm status, scope, and effective dates at the primary regulatory source before approving policy changes.*[cite: 15]

---

## System Pipeline & Architecture

```text
Internal Policy PDFs  ──►  Clause-Level Chunking (preserves doc, version, date, section)
                                    │
                                    ▼
                        Embeddings (all-MiniLM-L6-v2)
                        + TF-IDF Lexical Fallback
                                    │
                                    ▼
                        FAISS Cosine Index (IndexFlatIP)
                                    │
                                    ▼
                Hybrid Re-Ranking (semantic score + concept bonus)
                                    │
                                    ▼
        Rule-Based Evidence Check (anchor concept, aspirational/negated/stale flags)
                                    │
                                    ▼
             Optional LLM Refinement (Gemini 2.5 Flash via OpenRouter)
                                    │
                                    ▼
      Outputs: gap_register.xlsx  |  gap_register.csv  |  gap_analysis_report.pdf
```

### How Each Requirement Is Judged
1. **Atomic Concept Matching:** Each requirement defines mandatory concept groups written as `A|B ; C|D` (every `;` group must be satisfied). The **first concept is the anchor** and is mandatory for coverage.
2. **Hybrid Retrieval:** FAISS returns the top 15 closest clauses by cosine similarity, then re-ranks them with a `+0.15` bonus per matched concept group and selects the top `k` (`5` by default).
3. **Wording-Quality Downgrades:** Evidence sentences are scanned via regex for **aspirational wording** (*"will develop"*, *"under development"*, *"is planned"*) and **negated wording** (*"not yet implemented"*, *"not quantified"*, *"no formal"*). Flagged-only evidence downgrades coverage status (e.g., from `Covered` to `Partial` or `Gap`).
4. **Stale Reference Detection:** Automatically flags outdated references (for example, citing **TCFD** without referencing **IFRS S2**).
5. **Cross-Clause Check:** Flags when required concepts are scattered across separate clauses (`Evidence spread across clauses`) rather than consolidated where expected.
6. **Optional LLM Refinement:** When an `OPENROUTER_API_KEY` is provided, every non-clean-`Covered` requirement is reviewed by `google/gemini-2.5-flash` using *only* the retrieved clauses and a strict JSON output schema (`status`, `rationale`, `action`, `proposed_clause`). The rule-based call is always preserved as `baseline_status` for full auditability[cite: 15].

---

## Sample Demonstration Results

Tested against **7 fictional bank policy documents** (**41 clauses** parsed) with deliberate gaps[cite: 15]:

* **Documents analysed:** *Climate and ES Risk Policy (v2.1)*, *Credit Policy (v4.0)*, *Sector Policies (v1.3)*, *Sustainable Finance Framework (v1.1)*, *Sustainability Report 2025 Extract (FY2025)*, *ICAAP and Risk Appetite (FY2025)*, and *Data and Methodology Note (v1.0)*
* **Baseline (Rule-Based) Outcome:** `7 Covered` | `9 Partial` | `11 Gap` | `8 High-priority actions`
* **Example Flags Caught:** Aspirational/negated scenario analysis wording (`R-02`), unquantified GHG emissions (`R-03`), missing transition plan (`R-04`), missing CBK taxonomy/disclosure templates (`R-12`, `R-13`), stale TCFD-only disclosure reference (`R-11`), and unassured sustainability metrics (`R-27`)[cite: 15].

---

## Outputs Generated

All deliverables are written to `gap_outputs/`:

1. **`gap_register.xlsx`** *(formatted workbook)*
   * **Gap register sheet:** Sorted by priority (`High` → `Medium` → `Low` → `None`), color-coded statuses, exact evidence location & quote, missing concepts, flags, recommended action, LLM-proposed replacement clause, target document to amend, source reference, and tracking columns (`owner`, `due_date`).
   * **Documents sheet:** Inventory of every PDF parsed (version, effective date, page count, clause count).
2. **`gap_register.csv`** — Flat-file export for BI dashboards, version diffing, or monthly compliance tracking.
3. **`gap_analysis_report.pdf`** *(landscape A4 executive report)*
   * **Section 1:** Executive summary with KPI cards & overall coverage score (`Covered + 0.5 × Partial`).
   * **Section 2:** Horizontal stacked bar chart & table of coverage by regime (`coverage_by_regime.png`).
   * **Section 3:** Priority gaps (`High` and `Medium`) with evidence citations and recommended actions.
   * **Section 4:** Full 27-requirement register.
   * **Section 5:** Document inventory.
   * **Section 6:** Methodology, retrieval backend, and limitations[cite: 15].

---

## Quick Start

### 1. Run in Google Colab (Recommended)
1. Upload the notebook to Google Colab and run **Cell 1** to install dependencies:
   ```bash
   pip install -q faiss-cpu sentence-transformers scikit-learn pypdf pandas openpyxl reportlab matplotlib requests
   ```
2. Run **Cell 2** and upload `climate_gap_inputs.zip` containing `sample_policies/` and `requirements_library.csv` (optional: add `OPENROUTER_API_KEY` to Colab Secrets to enable LLM refinement).
3. Run all remaining cells—`gap_analysis_report.pdf` and `gap_register.xlsx` will download automatically[cite: 15].

### 2. Run Locally
Place `sample_policies/` and `requirements_library.csv` in the same directory as the notebook, optionally export your API key, and execute all cells:
```bash
export OPENROUTER_API_KEY="your-key-here"  # Optional
```

---

## Adapting to Your Organization

1. **Swap in your own policies:** Replace `sample_policies/*.pdf` with your text-based internal policy PDFs. Headings should be numbered (e.g., `3.1 Scenario analysis`); adjust the `HEAD` regex in **Cell 3** if your formatting differs. Run OCR first on scanned PDFs.
2. **Maintain your regulatory library:** Update `requirements_library.csv` from primary sources (one row per atomic requirement) and tune the `concepts` column on 10–15 known clauses.
3. **Connect an approved LLM:** Point `call_llm()` to OpenRouter or your organization's private/internal model endpoint, ensuring compliance with internal data-handling policies.
4. **Track remediation monthly:** Re-run each month, archive `gap_register.xlsx`, and diff successive runs to demonstrate closed gaps to Audit and Board Risk Committees[cite: 15].

---

## Limitations & Governance Notes

* **Keyword sensitivity:** Rule-based concept matching can miss paraphrased coverage or over-credit loosely related wording; treat outputs as a **prioritised compliance review list**, not a formal legal or audit opinion.
* **Text layer required:** Only text-based PDFs are parsed directly; scanned image PDFs require OCR preprocessing.
* **Policy text vs. operating practice:** A `Covered` rating confirms that required concepts appear in policy text—it does not validate operational execution or underlying data quality[cite: 15].

---

## Author

**Nicholas Musau** — Sustainability & Climate Risk Analyst  
*Building practical, audit-ready AI and analytics tools for green finance, climate risk, and ESG compliance.*
