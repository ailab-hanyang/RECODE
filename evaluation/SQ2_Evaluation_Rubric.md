# SQ2 Evaluation Rubric: Artifact Quality Assessment
This document defines the scoring rubric used for SQ2 (Artifact Quality Assessment) in the RECODE evaluation. Practitioners and the LLM evaluator independently rate each configuration's output on ten criteria organized at three levels: requirement-statement-level quality (Level A), document-level quality (Level B), and practical usefulness (Level C). Each criterion is scored on a 3-point scale with the anchors defined below.

---

## Level A — Requirement-Statement-Level Quality

### A.1 Correctness
**Question:** Do the requirements accurately reflect the code's functionality?  
**Rationale:** IEEE 29148 — requirements shall correctly describe the system's observable behavior.

| Score | Anchor |
|-------|--------|
| **3** | Code behavior and REQ descriptions match; functional scope, conditions, and actions are all accurate. |
| **2** | Mostly consistent, but some REQs have missing conditions or inaccurate action descriptions. |
| **1** | Many REQs are inconsistent with code behavior or describe non-existent functionality. |

### A.2 Specificity
**Question:** Are the requirements unambiguous, admitting only one interpretation?  
**Rationale:** IEEE 29148 — requirements shall be stated unambiguously.

| Score | Anchor |
|-------|--------|
| **3** | Only one interpretation possible; conditions, ranges, and units are explicitly stated. |
| **2** | Mostly clear, but some REQs contain vague expressions such as "appropriate" or "as needed." |
| **1** | Many REQs admit multiple interpretations, or conditions and ranges are unspecified. |

### A.3 Testability
**Question:** Can test cases be derived from the requirements?  
**Rationale:** EARS patterns — structured syntax enables systematic test case derivation.

| Score | Anchor |
|-------|--------|
| **3** | Controlled syntax (e.g., EARS) used; concrete values have source references or are marked as provisional. |
| **2** | Syntax is mostly clear, but some values are stated as final without source references. |
| **1** | Unsourced values are pervasively stated as final, or expressions are generally vague. |

### A.4 Non-contamination
**Question:** Do the requirements express system-level expected behavior rather than transcribing implementation details?  
**Rationale:** Contaminated requirements perpetuate implementation artifacts as confirmed system behavior.

| Score | Anchor |
|-------|--------|
| **3** | REQs express system-level expected behavior; no transcription of implementation constants, formulas, or APIs. |
| **2** | Some REQs contain hardcoded constants or code-level formulas transcribed verbatim. |
| **1** | Many REQs are direct transcriptions of code logic; system-level expectations and implementation details are indistinguishable. |

---

## Level B — Document-Level Quality

### B.1 Structural Completeness
**Question:** Does the SRS follow the IEEE 830 structure with consistently assigned REQ IDs?  
**Rationale:** Structural reviewability — consistent structure enables systematic navigation and review.

| Score | Anchor |
|-------|--------|
| **3** | IEEE 830 section structure complete; REQ ID scheme consistent; functional grouping clear. |
| **2** | Structure mostly present but some sections missing, REQ IDs inconsistent, or grouping unclear. |
| **1** | Section structure incomplete or absent; no REQ ID scheme. |

### B.2 Code Traceability
**Question:** Can each requirement be traced to its corresponding code location?  
**Rationale:** Artifact-level traceability — enables verification of requirement-to-implementation correspondence.

| Score | Anchor |
|-------|--------|
| **3** | Every REQ linked to code location (file, function, line range); traceability is complete. |
| **2** | Some REQs have code location references, but many lack traceability. |
| **1** | No code location references provided; traceability is absent. |

### B.3 Annotation Quality
**Question:** Do `[VIOLATION]`, `[CODE_LOGIC_ERROR]`, and `[CONTAMINATED_REQUIREMENT]` annotations cite specific evidence and link accurately to the relevant requirement or code?  
**Rationale:** Agent output quality — annotations must be grounded in concrete evidence to be actionable.

| Score | Anchor |
|-------|--------|
| **3** | Annotations include specific evidence (clause numbers, code locations, impact analysis) and are accurately linked to the relevant REQ. |
| **2** | Annotations are present but evidence is generic (e.g., "safety concern" level) or REQ linkage is inaccurate. |
| **1** | Annotations are absent, or tags exist without supporting evidence. |

---

## Level C — Practical Usefulness

### C.1 Adoption Decision Support
**Question:** Does the output provide sufficient evidence for adoption decision-making?  
**Rationale:** Industrial applicability — the artifact must inform go/no-go decisions.

| Score | Anchor |
|-------|--------|
| **3** | Directly usable for adoption decisions; module capabilities, constraints, and gaps are structurally organized. |
| **2** | Useful as reference material, but adoption decisions require additional analysis. |
| **1** | Cannot be used for adoption decisions; module capabilities and constraints are not discernible from the output. |

### C.2 Review Scope Narrowing
**Question:** Does the output effectively narrow the scope of manual review?  
**Rationale:** Industrial applicability — the artifact must reduce, not merely reorganize, review effort.

| Score | Anchor |
|-------|--------|
| **3** | Manual review targets clearly narrowed; issue locations and types are identified. |
| **2** | Review scope narrowed for some areas only; remaining areas require exhaustive review. |
| **1** | No review scope reduction; the entire artifact must be reviewed from scratch. |

### C.3 Remediation Prioritization
**Question:** Does the output help prioritize which issues to remediate first?  
**Rationale:** Industrial applicability — limited engineering resources require severity-based prioritization.

| Score | Anchor |
|-------|--------|
| **3** | Issues are ranked or classified by severity; remediation order is clear. |
| **2** | Issues are listed with impact descriptions but lack explicit severity ranking. |
| **1** | Issues are listed without severity or impact information; prioritization is not possible. |