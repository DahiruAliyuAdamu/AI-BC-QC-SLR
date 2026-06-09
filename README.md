# Triadic Convergence of AI, Blockchain, and Quantum Technologies: A Systematic Literature Review

This repository contains the supporting materials for the systematic literature review (SLR) on the convergence of Artificial Intelligence (AI), Blockchain (BC), and Quantum Computing (QC). It supports transparency, reproducibility, and reuse of the search strategy, screening workflow, coded dataset, analysis scripts, figures, and supplementary materials.

---

## Paper Overview

The study examines how AI, blockchain, and quantum technologies are integrated in emerging digital systems. It focuses on integration patterns, application domains, functional technology roles, maturity levels, validation rigor, and reproducibility evidence.

<p align="center">
  <img src="outputs/figures/Triadic%20Synergy%20of%20AI-BC-QC.png" width="760"/>
</p>

---

## Research Questions

1. What integration patterns characterize AI–Blockchain–Quantum convergence?
2. What application domains and problem classes are most represented?
3. What functional roles do AI, blockchain, and quantum technologies play in integrated systems?
4. What is the technological maturity level of existing AI–BC–QC studies?
5. How rigorous are the validation strategies and reproducibility practices?

---

## Integration Taxonomy

The review classifies studies into three main integration patterns:

- **T1:** Quantum-enhanced AI for blockchain optimization  
- **T2:** Blockchain-enabled governance for AI–quantum systems  
- **T3:** AI-supported quantum-safe blockchain and post-quantum resilience  

---

## Screening Workflow

The SLR used a PRISMA-style multi-stage screening process. Bibliographic records exported in `.ris` format were first categorized according to the presence of the three core technology pillars: AI, blockchain, and quantum computing. Records with strong triadic relevance were retained, two-pillar records were refined, and irrelevant or noisy records were excluded.

The screening workflow consisted of:

1. **Stage 1: Categorical screening**  
   Records were classified as `include`, `maybe`, or `exclude` based on whether they contained three, two, or fewer relevant technology pillars.

2. **Stage 2: Maybe-set refinement**  
   Two-pillar records were rechecked for meaningful inter-pillar synergy, especially AI–QC and AI–BC relationships.

3. **Stage 3: Rigorous SLR screening**  
   Candidate records were screened using inclusion/exclusion rules, date limits, literature-type filters, and domain-specific noise filters.

4. **Full-text eligibility and quality assessment**  
   Final candidate papers were manually reviewed and scored using a structured quality assessment rubric before inclusion in the final synthesis.

<p align="center">
  <img src="outputs/figures/PRISMA%20flowchart%20of%20the%20systematic%20literature%20process.png" width="760"/>
</p>

---

## Screening Criteria

The screening process applied formal exclusion and inclusion checks, including:

- publication period eligibility
- exclusion of editorials, letters, newsletters, and non-research records
- exclusion of secondary studies where required by the review protocol
- exclusion of unrelated quantum physics/materials papers without computational relevance
- exclusion of cryptocurrency price speculation or market forecasting papers
- confirmation of AI, blockchain, and quantum relevance
- full-text review for vague abstracts or unclear AI methodology


## Search Strategy

A structured search strategy was applied across five scholarly databases: **Web of Science**, **Scopus**, **IEEE Xplore**, **ScienceDirect**, and **ACM Digital Library**. The search terms were grouped around the three core technology pillars of the review: **blockchain**, **quantum technologies**, and **artificial intelligence**. Database-specific syntax was used where necessary, while preserving conceptual consistency across all searches. The publication period was limited to **2016--2025**.

### Summary of Database Search Criteria

| Database | Search Field / Scope | Core Search Strategy | Limit Applied |
|---|---|---|---|
| **Web of Science** | All Fields | Combined blockchain-related terms with quantum/post-quantum terms and AI/ML-related terms. | 2016--2025 |
| **Scopus** | TITLE-ABS-KEY | Used equivalent blockchain, quantum, and AI/ML terms across titles, abstracts, and keywords. | 2016--2025 |
| **IEEE Xplore** | All Metadata | Combined blockchain/distributed ledger terms with quantum/post-quantum and AI/ML/deep learning terms. | Database filtering and metadata search |
| **ScienceDirect** | Keyword-based search | Combined blockchain or smart contract terms with post-quantum/quantum-safe/QKD terms and machine learning/deep learning terms. | 2016--2025 |
| **ACM Digital Library** | All Fields | Combined blockchain, distributed ledger, smart contract, quantum, post-quantum, QKD/QRNG, QML, and AI/ML-related terms. | 01/01/2016--12/31/2025 |

<details>
<summary><strong>View exact database search strings</strong></summary>

#### Web of Science

```text
((blockchain OR "distributed ledger" OR DLT OR "smart contract*")
AND (quantum OR "post-quantum" OR "quantum-safe" OR "quantum resistant"
OR "quantum key distribution" OR QKD OR QRNG OR "quantum machine learning"
OR QML OR "quantum blockchain")
AND ("artificial intelligence" OR "machine learning" OR "deep learning"
OR "reinforcement learning" OR "neural network*"))

Field: All Fields
Year range: 2016--2025
```

#### Scopus

```text
TITLE-ABS-KEY((blockchain OR "distributed ledger" OR DLT OR "smart contract*")
AND (quantum OR "post-quantum" OR "quantum-safe" OR "quantum-resistant"
OR "quantum key distribution" OR QKD OR QRNG OR "quantum machine learning"
OR QML OR "quantum blockchain")
AND ("artificial intelligence" OR "machine learning" OR "deep learning"
OR "reinforcement learning" OR "neural network*"))
AND PUBYEAR > 2015 AND PUBYEAR < 2026
```

#### IEEE Xplore

```text
("All Metadata":"blockchain" OR "All Metadata":"distributed ledger"
OR "All Metadata":"DLT")
AND ("All Metadata":"quantum" OR "All Metadata":"post-quantum"
OR "All Metadata":"quantum-safe")
AND ("All Metadata":"artificial intelligence" OR "All Metadata":"machine learning"
OR "All Metadata":"deep learning")
```

#### ScienceDirect

```text
(blockchain OR "distributed ledger" OR "smart contract")
AND ("post-quantum" OR "quantum-safe" OR "quantum key distribution")
AND ("deep learning" OR "machine learning")

Year range: 2016--2025
```

#### ACM Digital Library

```text
[[All: "blockchain"] OR [All: "distributed ledger"] OR [All: dlt]
OR [All: "smart contract*"]]
AND [[All: quantum] OR [All: "post quantum"] OR [All: "quantum-safe"]
OR [All: "quantum resistant"] OR [All: "quantum key distribution"]
OR [All: qkd] OR [All: qrng] OR [All: "quantum machine learning"]
OR [All: qml] OR [All: "quantum blockchain"]]
AND [[All: "artificial intelligence"] OR [All: "machine learning"]
OR [All: "deep learning"] OR [All: "reinforcement learning"]
OR [All: "neural network*"]]
AND [E-Publication Date: (01/01/2016 TO 12/31/2025)]
```

</details>

The main screening outputs include:

```text
final_screened_papers.csv
final_include.ris
final_maybe.ris
final_exclude.ris
quality_assessment_scores.csv
quality_assessment_rubric.md
```

The file `screening/quality_assessment_scores.csv` contains the study-level quality assessment scores used to support final inclusion decisions. It records the paper identifier, authors, year, title, individual QA criterion scores, and total quality score. This file is included to improve transparency and traceability of the screening process. It should be interpreted as quality assessment evidence, not as the full analytical coding dataset. The full coding matrix is provided separately as `data/coded_dataset.csv`.


---

## Quality Assessment

The final included studies were assessed using a structured quality assessment process. The scoring considered relevance to AI–BC–QC convergence, methodological clarity, technical depth, validation evidence, and contribution to the review objectives.

<p align="center">
  <img src="outputs/figures/Quality%20score%20distribution%20of%20the%20publications.png" width="760"/>
</p>

---

## Maturity and Research Trajectory

The review examines how AI–BC–QC research is progressing from conceptual and simulation-based studies toward more mature, interoperable, and deployment-oriented systems.

<p align="center">
  <img src="outputs/figures/Evolution%20toward%20scalable%20and%20interoperable%20triadic%20systems.png" width="760"/>
</p>

<p align="center">
  <img src="outputs/figures/Maturity%20gap%20between%20prototype%20validation%20and%20real-world%20deployment.png" width="760"/>
</p>

---

## Repository Structure

```text
AI-BC-QC-SLR/
│
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
│
├── search_strategy/
│   ├── database_search_strings.xlsx
│   ├── prisma_identification_summary.csv
│   ├── search_log.xlsx
│   └── first_collection.ris
│
├── screening/
│   ├── final_screened_papers.csv
│   ├── final_include.ris
│   ├── final_maybe.ris
│   ├── final_exclude.ris
│   ├── quality_assessment_scores.csv
│   └── quality_assessment_rubric.md
│
├── data/
│   ├── included_studies_metadata.csv
│   ├── bibliometric_dataset.csv
│   ├── coded_dataset.csv
│   ├── coded_dataset_template.csv
│   └── keyword_normalization_dictionary.csv
│
├── coding_framework/
│   ├── integration_taxonomy.md
│   ├── coding_examples.xlsx
│   └── variable_dictionary.xlsx
│
├── scripts/
│   ├── screening_script.py
│   ├── refine_maybe.py
│   ├── rigorous_screening.py
│   ├── preprocess_metadata.py
│   ├── publication_trend_analysis.py
│   ├── integration_pattern_analysis.py
│   ├── maturity_analysis.py
│   ├── validation_analysis.py
│   ├── reproducibility_analysis.py
│   └── generate_figures.py
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── supplementary_materials/
│   ├── appendix_full_included_studies.xlsx
│   ├── appendix_coding_matrix.xlsx
│   └── supplementary_methods.pdf
│
└── docs/
    ├── reproducibility_guide.md
    └── how_to_run_analysis.md
```

---

## Data Description

The repository includes cleaned metadata, coded review data, bibliometric data, keyword normalization records, screening records, and supplementary coding materials. These files support replication of descriptive, bibliometric, maturity, validation, and reproducibility analyses.

Copyrighted full-text articles are not included. Only metadata, review-derived coding outputs, screening records, and supplementary materials are provided.

---

## Reproducibility

Install the required packages and run the analysis scripts:

```bash
pip install -r requirements.txt

python scripts/preprocess_metadata.py
python scripts/publication_trend_analysis.py
python scripts/integration_pattern_analysis.py
python scripts/maturity_analysis.py
python scripts/validation_analysis.py
python scripts/reproducibility_analysis.py
python scripts/generate_figures.py
```

To run the screening pipeline:

```bash
python scripts/screening_script.py
python scripts/refine_maybe.py
python scripts/rigorous_screening.py
```

Further instructions are provided in:

```text
docs/how_to_run_analysis.md
docs/reproducibility_guide.md
```

---

## Key Outputs

The repository provides:

- PRISMA screening record
- search strategy and RIS screening files
- quality assessment rubric and study-level QA scores
- AI–BC–QC integration taxonomy
- coded dataset of included studies
- publication trend analysis
- integration pattern distribution
- application domain mapping
- technological maturity assessment
- validation and reproducibility assessment
- supplementary coding and quality assessment materials

---


## Authors

Author-identifying information has been removed to preserve anonymity during peer review.

---

## Citation

If you use this repository, please cite the associated paper and repository after the peer-review process is completed.

```bibtex
@article{AI_BC_QC_SLR,
  title   = {Triadic Convergence of Artificial Intelligence, Blockchain, and Quantum Technologies: A Systematic Literature Review and Research Agenda},
  author  = {Anonymous},
  journal = {Journal Name},
  year    = {2026},
  note    = {Repository supporting systematic review materials}
}
```

---

## License

This repository is released for academic and research use. Please see the `LICENSE` file for details.

---

## Contact

Contact information has been removed to preserve author anonymity during peer review.
