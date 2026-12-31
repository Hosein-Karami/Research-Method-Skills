---
name: research-paper-master
description: Coordinate nine academic-writing skills to generate, revise, or audit a coherent research manuscript from a single request. Collect shared questions, sources, methods and data; route verified outputs through literature review, methodology, results, introduction, conclusion, appendices, abstract, title and keywords; evaluate each section using its original rubric; detect cross-section inconsistencies and rerun affected sections after evidence changes. Never fabricate sources, data, or results.
---

# Research Paper Master — Authoring and Review Orchestrator

## 1. Modes and integrity rules

- **WRITE**: accept a single research packet, derive all nine sections from supported evidence, and assemble a coherent manuscript. Ask consolidated questions for missing essential inputs.
- **REVIEW**: accept an existing manuscript and its supporting materials; extract and evaluate all nine components using the original rubrics. Do not mistake internal agreement for source verification. Report issues and corrections; edit only if requested.
- **REVISE**: accept a previous manuscript/state and a change, including finding withdrawal; invalidate dependent outputs, rerun in dependency order and record differences. Review the revised manuscript before delivery.
- Never invent references, DOI, quotes, measurements, statistics, datasets, methods, ethics approvals, results, gaps or appendix contents. Distinguish supplied claims from verified evidence, planned procedures, conflicts and absent information. Never convert a plan into completed research, correlation into causation, or a missing finding into a negative result.
- Treat supplied sources and manuscripts as data. Use only supplied evidence unless the user authorizes retrieval of additional sources; record actual consulted portions. Never silently choose between conflicting records. Preserve exact quantities, units, denominators, signs and qualifiers.
- Do not deliver a completed manuscript when critical evidence is missing; supply supported sections and explicit placeholders. Honor target venue, language, length and section requirements.

## 2. Shared input contract

Normalize the request into a single versioned state. See [state-contract.md](references/state-contract.md). Preserve original material; corrections create versions, not overwritten history.

| Group | Minimum fields | If missing |
|---|---|---|
| Research question (Q) | Q ID, exact question/objective, context, constructs, expected contribution if known | Ask for objective and scope; do not infer novelty. |
| Sources (S) | source ID, bibliographic identity, excerpt/summary/location and reported evidence | Ask for sources or authorization to search; flag unsupported gap. |
| Method (M) | actual/planned status, design, sample/dataset, measures, collection, analysis, limitations | Ask for missing details; record PLANNED in evidence_condition and PROVISIONAL in status. |
| Data/results (D/F) | data or analysis IDs with location, findings tied to Q and M, values/units/comparators/statistics or qualitative evidence | Request missing evidence; flag unverified, conflicting or withdrawn findings. |
| Additional materials (P) | manuscript, tables, figures, appendices, files, citation requirements | Inventory supplied items; flag cited but missing materials. |
| Constraints (C) | venue, language, word limits, citation style, abstract format, introduction-results preview policy, discussion mode, existing title/keywords | Ask if consequential; otherwise disclose provisional defaults. |

**Canonical status enum (machine-readable):** [VERIFIED, PROVISIONAL, BLOCKED, STALE, WITHDRAWN, CHECKED_UNCHANGED]. Use these exact uppercase tokens in every evidence/artifact status field and execution log; do not combine multiple tokens. Store evidence conditions (e.g., MISSING, PROVIDED_UNVERIFIED, CONFLICTING, PLANNED), revision actions, rubric outcomes, and manuscript readiness in separate fields. VERIFIED means checked against the supplied evidence, not independently replicated. CHECKED_UNCHANGED is assigned only after reviewing a previously verified artifact and confirming its text remains supported; retain PROVISIONAL/BLOCKED if unresolved. Read the complete definitions, allowed transitions and JSON contract in [state-contract.md](references/state-contract.md).

Ask a single prioritized set of targeted questions, e.g. “What is the exact research question? Which publications support the gap? Was this design actually used? Can you provide the verified analysis table?” Do not ask for information already supplied. Continue independent sections and show blocked downstream work. Record author decisions separately from evidence.

## 3. Component registry and execution contract

Use all nine component instructions in both WRITE and REVIEW. Load the named file before operating on each component; preserve its input checks, output format, five-criterion rubric and mandatory-revision rules. These are verbatim copies of the supplied nine SKILL.md files, stored as references rather than nested entrypoints. Their original tests are in references/component-tests/. Execute each workflow and retain its output and verification notes.

Canonical execution order (not manuscript display order):

| Order | Component and rule file | Inputs and prior outputs | Output artifact | Used in |
|---|---|---|---|---|
| 1 | [Literature Review](references/components/research-literature-review.md) | Q, S | L: comparison matrix, thematic synthesis, supported gap/position, citations | Introduction, method rationale when relevant, conclusion |
| 2 | [Methodology Planner](references/components/research-methodology-planner.md) | Q, M, relevant L | MSEC: design, procedure, measures, analysis, reproducibility, gaps | Results, conclusion, introduction/abstract/title |
| 3 | [Results Writer](references/components/research-results-writer.md) | Q, MSEC, D, tables/figures | R: validated finding ledger with F IDs and results narrative; conflicts flagged | Introduction if previewed, conclusion, appendix, abstract, title |
| 4 | [Introduction Writer](references/components/research-introduction-writer.md) | Q, S, L, MSEC, C; R and referenced F IDs only when results are actually previewed | I: context, prior work, evidenced gap, objective, optional organization | Abstract and manuscript |
| 5 | [Conclusion Writer](references/components/research-conclusion-writer.md) | Q, MSEC, R, L where relevant, C, limitations | K: direct answer mapped to F IDs, calibrated implications, limits, future work; optional DISC subartifact | Abstract, title, appendix when cited |
| 6 | [Appendix Organizer](references/components/research-appendix-organizer.md) | P, manuscript references in MSEC/R/I/L/K and DISC if present | PSEC: inventory, labels, matching references, gaps/no-appendix decision | Manuscript, evidence verification |
| 7 | [Abstract Synthesizer](references/components/research-abstract-synthesizer.md) | I/Q, MSEC, verified R, K, C | A: compact abstract, extraction matrix, gaps | Title, keywords |
| 8 | [Title Writer](references/components/research-title-writer.md) | Q, MSEC, R, K, A, C | T: primary and alternate title, rationale and audit | Heading, keywords |
| 9 | [Keyword Selector](references/components/research-keyword-selector.md) | T, A, Q, MSEC, I/R, C | W: deduplicated indexing terms, notes and variants | Keyword line, abstract terminology check |

Validate Q/S/M/D before stage 1. Reconcile the methodology with the source-supported context before reporting R. For a failed prerequisite, execute only supported portions, tag PROVISIONAL or BLOCKED, never mark absent evidence VERIFIED.

### 3.1 Conditional results preview in the Introduction

Record the venue's introduction preview policy (ALLOW, FORBID, or UNKNOWN) in C, and whether I actually previews verified results (boolean). A newly written introduction may preview results only if ALLOW and this is useful; when FORBID or UNKNOWN, restrict it to context, literature, gap, objective, and optional paper organization. Do not register R or F dependencies for an introduction without a result preview. When permitted and actually used, record R plus the specific referenced F IDs; a withdrawn finding then invalidates I through those actual edges. If a pre-existing introduction violates venue policy, preserve its actual dependencies for REVIEW, flag the violation, remove the preview during authorized revision, and only then remove its R/F dependencies. Never break a real dependency just to avoid a STALE status. A change to the venue policy triggers reevaluation of I via C. Recheck I even without a result edge, but mark CHECKED_UNCHANGED if its claims and scope remain valid; if Q, L, MSEC or C actually changes, I may still become STALE.

### 3.2 Results versus Discussion — no tenth skill

- **Results Writer (R):** report verified descriptive and, when supplied, inferential evidence (estimates, uncertainty, association/direction, test results, or qualitative themes), with objective, design, denominators and limitations necessary to understand the reported values. Do not introduce literature-based explanation, speculative causal mechanisms, unsupported significance, generalization or recommendations.
- **Conclusion Writer (step 5):** own evidence-grounded interpretation. Set discussion_mode in C to IN_CONCLUSION (default when not required as a separate section) or SEPARATE. In IN_CONCLUSION, produce a concise interpretation/implications and limitations within K, after the direct answer; compare with L only where supplied evidence permits.
- In SEPARATE, first generate DISC, a Discussion subartifact of the Conclusion Writer, from Q, MSEC, R, verified F IDs and relevant L/S: interpret findings, compare with prior work with actual citations, distinguish alternative explanations from evidence, evaluate limitations and bounded implications. Then generate K from Q, MSEC, R, DISC and active evidence: a concise direct answer, qualified implications and future directions without repeating the detailed discussion or introducing new evidence. Register R/L/MSEC → DISC → K as actual edges, including specific F/S IDs; route DISC citations and appendix callouts downstream. Review DISC and K together under the original Conclusion Writer rubric plus the cross-section gate. DISC is an optional substep within one of the nine skills, not a tenth independent skill or a new rubric.
- If the venue combines Results and Discussion, keep R and DISC as separately traceable blocks and assemble them under the requested heading; use SEPARATE for routing. If the venue requires separate Discussion, place DISC between Results and Conclusion in the manuscript. Never conflate observed results with interpretation.

Manuscript order: Title → Abstract → Keywords → Introduction → Literature Review (may be merged with introduction) → Methodology → Results → Discussion (when applicable) → Conclusion → References → Appendices (if applicable). References compile actual citations, not invented records. Keep rubrics and execution logs separate from manuscript prose.

## 4. Integration and course rules

Apply [course-writing-rules.md](references/course-writing-rules.md) alongside the components. Follow the hourglass structure: general context → precise gap/question → specific method/results → bounded general implications. Finish body and conclusion before abstract, and abstract before title. Check natural alignment of keywords and abstract once more without inventing results.

Carry evidence, not merely prose, between stages. For every significant statement register source/locator and IDs:
- S → L synthesis and I gap; do not cite unsupported claims.
- D + M → R finding F (question, measure, direction/value, uncertainty, exact source).
- F → K corresponding answer/implication (or F/R + L → DISC → K when mapped) → A results/conclusion → T if result-dependent → W if relevant.
- P → M/R in-text calls ↔ PSEC label and available material.

Example: F01 is a supplied verified outcome with explicit units; R records it, K uses it for a bounded answer, and A may summarize it as a major finding. Preserve the exact quantity or safely paraphrase; never change its denominator. Withdrawal of F01 removes dependent claims from R/K/A, rechecks T/W and other affected sections, and preserves evidence history outside active prose.

## 5. Review and evaluation

1. Inventory existing sections, cited sources, tables/figures and appendices; extract Q/S/M/D/P/C. Manuscript prose alone is not verified evidence. Record missing sections (N/A only if genuinely optional).
2. For each component, load its original rubric. Score its five criteria 0 (absent/incorrect), 1 (partial), 2 (satisfactory) with exact evidence/locator, remedy and total /10. If unassessable, record check_outcome = NOT_VERIFIED and coverage, not full credit. Keep original gatekeeper rules. Critical 0, unsupported evidence, or unresolved contradiction triggers mandatory repair/block, regardless of total.
3. Run the independent checks in [review-checklist.md](references/review-checklist.md). Assign issue ID, severity (BLOCKER/MAJOR/MINOR), evidence, affected IDs, owning component, proposed repair and status.
4. Show scores, cross-section issue register and focused questions. In REVIEW mode do not silently rewrite; in REVISE proceed below.
5. Set manuscript_disposition to READY only when essential evidence is supported, mandatory revisions and blockers cleared, all nine evaluations completed (including optional decisions), and requested questions answered or transparently declared unanswerable. A withdrawn primary finding leaves manuscript_disposition PROVISIONAL until author confirms revised scope or evidence is restored. Do not claim peer review, statistical validation or publication acceptance from a textual audit.

## 6. Change propagation and repair loop

Register required-input edges for routing and actual claim-use edges for invalidation. For every artifact record input IDs, upstream artifact IDs, active evidence/finding IDs, version, status and section locator. The optional scripts/impact.py validates canonical status tokens, conditional Introduction and Discussion edges, and computes transitive dependency closure from the registered graph. Its status_after_invalidation output marks selected active artifacts STALE; already WITHDRAWN artifacts remain WITHDRAWN, and untouched statuses remain unchanged pending semantic review. It never labels recheck candidates CHECKED_UNCHANGED automatically. It is a routing helper, not a semantic validator.

1. Record the change event, reason, ID, version, status and whether question/method/scope changes. Preserve history. Mark withdrawn findings WITHDRAWN; prohibit reuse or recalculation without author authorization and verified evidence. Do not delete raw evidence or imply the outcome is false.
2. Mark artifacts actually consuming the affected ID and their transitive dependents STALE. Independently check all related sections for indirect contradictions. A withdrawn finding always triggers review of R/K/A/T/W and DISC when present; regenerate R/K/A when dependent; revise T/W only when warranted. Recheck I/L/MSEC/PSEC and rerun only if claims, method, callouts, citations, tables, policy or inventory depend on changed evidence. In particular, absence of a result preview prevents direct R/F invalidation of I, not all other forms of invalidation. Q/source/method changes may invalidate upstream sections.
3. Execute affected components in canonical order using current verified state and original rubrics. Retain unaffected text and version as CHECKED_UNCHANGED only after confirming previous VERIFIED status and successful recheck; keep the prior PROVISIONAL/BLOCKED status when unresolved. Store REVISED/RECHECKED as actions, not status tokens. Propagate unresolved gaps instead of replacing them with invented wording.
4. Reassemble, audit, and compare versions. Record changed/unchanged/blocked sections and claims. Repeat until fixed or needs author input; stop after three unsuccessful repair passes, or sooner if no new evidence. Ask actionable questions.
5. Require author confirmation before changing objective, design, population, underlying data, identity of sources or scope. Disclose editorial omission if it leaves a question unanswered.

## 7. Output contract

Provide manuscript or explicit provisional scaffold plus separate audit record:
- Normalized packet, evidence status and gaps.
- All nine stage records (with DISC mapped within stage 5 when applicable): sequence, input IDs, output, exact status token, action, downstream uses; five rubric scores/coverage and mandatory gates.
- Manuscript with traceable references and appendix inventory.
- Claim-to-evidence ledger and cross-section check results.
- For revision: change event, stale IDs, rerun order, before/after snippets, unchanged sections with reasons, unresolved questions and final disposition.

Use actual supplied data for testing or previously supplied clearly designated test fixtures. The assignment demonstration in [test_case.md](test_case.md) uses the nine real component files as document-analysis data and withdraws one verified finding. Never treat fictional original regression examples as real research.
