# RECODE: REquirements recovery from CODE for adoption review of autonomous driving software

[![Status](https://img.shields.io/badge/Status-Accepted_at_RE_2026-brightgreen)]()
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> Companion repository for the paper:
> *"RECODE: REquirements recovery from CODE for adoption review of autonomous driving software"*
> Accepted to the **Industrial Innovation Track**, [IEEE International Requirements Engineering Conference (RE'26)](https://conf.researchr.org/home/RE-2026), Montréal, Canada · 17–21 August 2026.
>
> **Hanyang University** · Department of Automotive Engineering\
> **Hyundai Motor Company** · Autonomous Driving System Development Team

---

## News

- **2026-05-18** — Paper accepted to the **Industrial Innovation Track** at **RE'26** (IEEE International Requirements Engineering Conference), Montréal, Canada.

## Paper

- 🔗 DOI: _to be added once assigned by IEEE_
- 🎤 Venue: IEEE International Requirements Engineering Conference (RE'26), Industrial Innovation Track — Montréal, Canada, 17–21 August 2026

## Overview

RECODE is a hierarchical multi-agent pipeline that recovers reviewable requirements artifacts and safety review evidence from under-documented autonomous driving (AD) open-source software (OSS) repositories.

The pipeline addresses **requirements debt** — the accumulated cost of missing, outdated, or disconnected requirements artifacts — by decomposing the reverse requirements engineering task into three phases:

| Phase | Agents | Output |
|-------|--------|--------|
| **Feature Recovery** | Feature Engineer + Feature Verifier | Verified hierarchical feature graph |
| **SRS Construction** | SRS Writer + SRS Verifier | IEEE 830-structured SRS with stable REQ IDs |
| **Adoption Review** | Automotive Standard Expert + Automotive SW Engineer | Reviewed SRS with `[VIOLATION]`, `[CODE_LOGIC_ERROR]`, and `[CONTAMINATED_REQUIREMENT]` annotations |

![Pipeline Architecture](figures/RECODE_Architecture.svg)

## Key Concepts

- **I-type (Implementation-type) defects**: Code-local issues identifiable from code alone (e.g., missing bounds checks, uninitialized variables)
- **O-type (Omission-type) gaps**: Requirements/safety gaps that become visible only after expected behavior has been established (e.g., missing timeout handling, absent safe-state transitions)
- **Contaminated requirements**: Syntactically well-formed requirement statements that reflect implementation artifacts rather than system-level expectations

## Evaluation

### SQ1: Mutation-Based Defect Detection
Controlled benchmark with 36 intentionally injected I-type and O-type mutations across AEB and Multi Object Tracker modules, evaluated via LLM-assisted human evaluation.

### SQ2: Artifact Quality Assessment
Practitioner evaluation using a structured rubric with 10 criteria across three levels (requirement-statement quality, document quality, practical usefulness).

### Compared Configurations

Both configurations receive **identical task definitions** (same LLM (Claude Sonnet 4.6), source snapshot, and six task descriptions); artifact quality is independently assessed by practitioners and an LLM evaluator (Claude Opus 4.6). The only difference is orchestration: single-agent vs. multi-agent decomposition.

| | **Mono** (Single-agent) | **RECODE** (Multi-agent) |
|---|---|---|
| Orchestration | All six tasks in one pass | Six specialized agents across three phases |
| Intermediate artifacts | None | Verified feature graph, verified SRS |
| Verification | None | Iterative verifier feedback (Feature Verifier, SRS Verifier) |
| Review perspectives | Conflated in single pass | Independent (standards-based + implementation-based) |

### Results

| | Mono | RECODE |
|---|---|---|
| **SQ1: Detection Rate** | 47.2% (17/36) | **83.3% (30/36)** |
| > I-type | 65.0% | 95.0% |
| > O-type | 25.0% | 68.8% |
| **SQ2: Practitioner Score** (3-point scale) | 1.92 | **2.61** |

## Supplementary Materials

| Material | Location | Description |
|----------|----------|-------------|
| Agent prompts | [`prompts/`](prompts/) | Complete system prompts for all six agents (RECODE multi-agent prompt to be released with the camera-ready version) |
| Mutation catalog | [`evaluation/SQ1_Mutation_Catalog.md`](evaluation/SQ1_Mutation_Catalog.md) | 36 ground-truth mutations (20 I-type + 16 O-type) with injection details and ISO references |
| Evaluation rubric | [`evaluation/SQ2_Evaluation_Rubric.md`](evaluation/SQ2_Evaluation_Rubric.md) | 10-criteria scoring rubric (Levels A/B/C) used for artifact quality assessment |

## Citation

```bibtex
@inproceedings{na2026recode,
    author    = {Na, Yuseung and Park, Jeongwoo and Koo, Jahyun and Kim, Chanwoo and Heo, Seungwoo and Bong, Sechang and Choi, Junyeol and Jo, Kichun},
    booktitle = {2026 IEEE 34th International Requirements Engineering Conference (RE)},
    title     = {{RECODE: REquirements recovery from CODE for adoption review of autonomous driving software}},
    year      = {2026},
    volume    = {},
    number    = {},
    pages     = {},
    doi       = {},
}
```

## License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).

## Acknowledgments

This work was supported in part by the Autonomous Driving System Development Team, Hyundai Motor Company and in part by the National Research Foundation of Korea (NRF) funded by the Korean Government Ministry of Science and ICT (MSIT) under grant No. RS-2024-00421129.