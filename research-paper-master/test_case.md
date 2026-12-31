# Research Paper Master — Integrated Test Case and Recorded Execution

**Revised test suite (WRITE → REVISE → separate REVIEW).** This is a record of actual model executions and deterministic validation on the nine original supplied skill documents. The production Master Skill and the nine component Skill files remain unchanged. The manuscript examples are bounded document analyses for this assignment, not a claim that the skills improve research quality.

**Separation of inputs, oracle and run output:** The replay packets and test requests are stored under [tests/fixtures/](tests/fixtures/); the separately maintained evaluator-only [acceptance contract](tests/expected/acceptance_contract.md) was not shown to the executing models. The WRITE and REVIEW runs used fresh task contexts with a runtime containing the production skill and required references but excluding previous test cases, example answers and expected responses. The expectation file was saved separately while the initial runs were underway and before their finalized outputs were captured; it existed before the withdrawal request. WRITE outputs were saved and hashed before the follow-up REVISE request was issued to the same executor. REVIEW was performed independently in report-only mode. The original outputs and evaluator-supervised repair are distinguished below; the test is not an independent human peer review.

## 1. Test input and exact method

See [WRITE packet](tests/fixtures/WRITE/research_packet.md), [WRITE request](tests/fixtures/WRITE/request.md) and primary corpus in references/components/. D02 is available to the executor and evaluator as raw evidence, not to an active reader of the revised manuscript.


### Supplied research packet (verbatim)

Q01: How many of the nine supplied research-writing skill instruction documents contain a labeled evaluation-rubric heading?

Q02: How many contain a heading for handling missing or incomplete information?

Objective: describe two observable structural features of this particular nine-document teaching archive, not population prevalence or efficacy. The unit is one document; all nine files in ../runtime/references/components/ are the corpus (D01). Do not include associated test cases. D02.json is the supplied line-level extraction record from that corpus.

S01: Simera, I., Moher, D., Hoey, J., Schulz, K. F., & Altman, D. G. (2010). A catalogue of reporting guidelines for health research. European Journal of Clinical Investigation, 40(1), 35–53. https://doi.org/10.1111/j.1365-2362.2009.02234.x. Source material supplied: PubMed abstract, https://pubmed.ncbi.nlm.nih.gov/20055895/; catalogue of health-research reporting guidelines and resources intended to improve accuracy and transparency. No quantitative efficacy claim is supplied.

S02: Nosek, B. A., et al. (2015). Promoting an open research culture. Science, 348(6242), 1422–1425. https://doi.org/10.1126/science.aab2374. Source material supplied: article introduction and TOP guideline discussion, https://pmc.ncbi.nlm.nih.gov/articles/PMC4550299/; shared journal policies promoting transparency, openness and reproducibility across disciplines. No finding about the nine skill documents is supplied.

M01: completed descriptive document analysis. Read the original UTF-8 Markdown lines, case-insensitively applying Python re.match(pattern, line, re.I) without stripping the line. The exact heading indicators are:
- Q01 / F01: ^#{2,3}\s+(?:\d+\.\s+)?Evaluation Rubric\b
- Q02 / F02: ^#{2,3}\s+Handling\b.*(?:Missing|Incomplete)

Count each matching document once per indicator, record matching source line number(s), and use denominator = nine. Numeric prefix is optional only for the evaluation-rubric indicator; both match heading level 2 or 3. Words after Handling need not be immediately adjacent. No inferential tests, people, external datasets, or reliability assessment. The line-level extraction can be verified directly against D01 and D02. F01 and F02 identify the question-specific findings to be computed from the provided evidence rather than presumed outcomes.

P01: a manuscript appendix of reportable source evidence and the matching procedure, with a consistent in-text callout.

C01: English, unstructured abstract 150–200 words (count whitespace-separated tokens of abstract body), 5–6 keywords, author-year citations; FORBID results preview in the Introduction; discussion_mode IN_CONCLUSION. These are task-specific author constraints, not a claim about a real venue. No supplied target journal. Maintain actual research questions, methods and underlying records. Deliver the manuscript separately from its audit and dependency state.


### Exact operational definitions and positive/negative parser checks

Apply the two exact Python regexes with re.match(pattern, line, re.I) to original UTF-8 lines **without stripping**. Heading level must be two or three and a whitespace character must follow the hash prefix. The Q01 pattern admits an optional digits-dot-whitespace prefix; Q02 does not. Q02 requires Handling at the beginning of the heading text, followed by a word boundary; the literal strings Missing or Incomplete can occur later, with arbitrary intervening characters (not necessarily adjacent). The regex does not impose a trailing word boundary on those two strings. The following are controlled parser fixtures, not observations about the corpus.
| Test heading | Q01 rubric match | Q02 missing-information match | Result |
|---|---|---|---|
| `## Evaluation Rubric` | True | False | PASS |
| `### 4. Evaluation Rubric (10-Point Scale)` | True | False | PASS |
| `## 4 Evaluation Rubric` | False | False | PASS |
| `#### Evaluation Rubric` | False | False | PASS |
| `##Evaluation Rubric` | False | False | PASS |
| `## Evaluation Rubrics` | False | False | PASS |
| ` ## Evaluation Rubric` | False | False | PASS |
| `### Handling of Missing Information` | False | True | PASS |
| `## Handling Incomplete Input` | False | True | PASS |
| `## Handling  of    Missing Information` | False | True | PASS |
| `## handling incomplete inputs` | False | True | PASS |
| `## 4. Handling of Missing Information` | False | False | PASS |
| `#### Handling of Missing Information` | False | False | PASS |
| `##Handling Missing` | False | False | PASS |
| `## HandlingMissing Information` | False | False | PASS |
| `### Handling Input` | False | False | PASS |
| `## Handling incompleteness` | False | True | PASS |
| `## Preliminary Handling of Missing Information` | False | False | PASS |

Executed direct extraction: 9 original documents; Q01 = 9/9 and Q02 = 9/9. The full extraction equals the supplied D02 line for line. Parser tests: 18/18 passed. The nine actual evidence rows appear in the recorded v1 Appendix A; unlike the parser examples they are real supplied records.

## 2. WRITE — first request and frozen recorded output

Only the WRITE request and research packet were supplied initially. The three outputs were recorded before the REVISE request. Audit evidence locators use line numbers in the original separate manuscript. The actual first-run artifacts are [v1 manuscript](tests/runs/WRITE/manuscript.md), [v1 audit](tests/runs/WRITE/audit.md), [v1 state](tests/runs/WRITE/state.json) and [pre-withdrawal hash receipt](tests/runs/WRITE/receipt.json).

### Recorded test request (WRITE)
Use the Research Paper Master instructions at /workspace/scratch/9486f93463bb/forward-run/runtime/SKILL.md and the supplied research packet at /workspace/scratch/9486f93463bb/forward-run/input/research_packet.md to WRITE an English manuscript. Use only the provided packet, D02.json, runtime component files and production reference instructions. The caller wants a standalone manuscript including any actual appendix, a separate audit with the stage trace and each named original rubric criterion score, precise evidence locator and any action, and JSON dependency state. Save them under /workspace/scratch/9486f93463bb/forward-run/write-output/ as manuscript.md, audit.md, state.json. Review the produced files against the skill and packet before handing them back. Do not inspect other workspace directories or example answers; do not change the skill or source inputs. No external search. Inform me once the three files are complete.

Actual disposition: **READY** for the bounded teaching task, not publication-ready or independently replicated. Abstract body: **168 whitespace-separated tokens**. All 45 named criterion records checked for presence, score, locator and action. The actual executor rated each section within the bounded task and noted the partial S02 author list; no unsupplied authors were invented.

### Recorded manuscript v1 (verbatim)

The following is the actual frozen manuscript. Full audit and machine-readable state are linked above. Line locators in rubrics below refer to the standalone file, not the containing test report.

---
# Evaluation-Rubric and Missing-Information Headings in Nine Research-Writing Skill Documents: A Descriptive Document Analysis

## Abstract

Explicit expectations for documenting and appraising evidence are relevant to transparent research reporting. This study described two structural features of a specified teaching archive of research-writing skill instructions: headings for evaluation rubrics and headings for handling missing or incomplete information. A descriptive document analysis covered all nine supplied Markdown documents, excluding associated test cases. Two predefined, case-insensitive regular expressions were applied to the original UTF-8 lines; each document was counted once per indicator, and matching headings and source line numbers were recorded. The resulting extraction was checked against the supplied line-level record. All nine documents (9/9) contained a heading matching the evaluation-rubric indicator, and all nine (9/9) contained a heading matching the missing-information indicator. The findings describe the presence of explicitly labeled structural provisions in this archive, not their substantive quality or whether following the instructions improves research reporting. The line-level inventory and exact matching rules make the two descriptive counts traceable. The scope of the findings is restricted to the nine documents and the specified heading definitions.

**Keywords:** document analysis; research-writing instruction; evaluation rubrics; missing-information handling; reporting transparency; regular expressions

## Introduction

Explicit reporting expectations are one approach to promoting transparent research communication. Simera et al. (2010) catalogued reporting guidelines and related resources intended to improve accuracy and transparency in health research. Nosek et al. (2015) described shared journal policies promoting transparency, openness and reproducibility across disciplines. Together, these accounts motivate attention to how expectations about research reporting are made explicit.

Research-writing instructions offer a different, bounded context in which to examine such expectations. A structural description can establish whether instructions explicitly label provisions for evaluation and for handling missing or incomplete information, without assessing the quality or effectiveness of those provisions. Neither of the two supplied source summaries reports the occurrence of these headings in the particular nine-document teaching archive. The resulting unresolved question is therefore specific to this archive; the material does not establish a wider literature gap or novelty claim.

This study aimed to describe two observable features of the nine supplied research-writing skill instruction documents. It asked:

1. How many of the nine supplied research-writing skill instruction documents contain a labeled evaluation-rubric heading?
2. How many contain a heading for handling missing or incomplete information?

The objective was descriptive and corpus-specific, not to estimate population prevalence or evaluate instructional efficacy.

## Literature Review

The supplied literature addresses transparency at two different levels of research communication. Both the catalogue of health-research reporting guidelines by Simera et al. (2010) and the discussion of shared journal policies by Nosek et al. (2015) concern explicit research-reporting expectations. The first concerns the organization of guidelines and resources for a particular research domain; the second concerns policies intended to encourage openness and reproducibility across disciplines. Their complementary scopes illustrate two ways reporting expectations can be articulated, but the supplied summaries do not provide directly comparable measures of effectiveness or quantitative evidence that those resources or policies improve reporting outcomes.

The present study takes the narrower, descriptive approach of identifying labeled structural features in a fixed set of instructional documents. Its measures are neither evaluations of reporting-guideline quality nor tests of journal policy. The literature provides conceptual context for identifying explicit provisions, but neither source summary supplies the document-specific observations sought here. The study's contribution is an auditable description of the selected archive under defined matching rules, rather than evidence about the prevalence or efficacy of these features in research-writing instructions generally.

## Methodology

### Design and corpus

A completed descriptive document analysis used the full set of nine supplied Markdown research-writing skill instruction files as its corpus. The files were located in `../runtime/references/components/` relative to the supplied research packet, and their identifiers are listed in Appendix A. Associated test cases were excluded. The unit of analysis was one document. Each of two indicators was binary at document level: a document was counted if at least one line matched the corresponding heading pattern, and was not counted otherwise.

### Operational definitions and extraction

The two indicators were operationalized as the following exact Python regular expressions:

- Evaluation-rubric heading (question 1): `^#{2,3}\s+(?:\d+\.\s+)?Evaluation Rubric\b`
- Missing-information handling heading (question 2): `^#{2,3}\s+Handling\b.*(?:Missing|Incomplete)`

The expressions match level-2 or level-3 Markdown headings. The optional numeric prefix applies only to the evaluation-rubric indicator. In the second expression, intervening words between “Handling” and “Missing” or “Incomplete” were permitted.

The original UTF-8 Markdown files were read line by line, and `re.match(pattern, line, re.I)` was applied without stripping the line before matching. One-based source line numbers and heading text were recorded for every match. A document with multiple matching headings for an indicator would still contribute only one to that indicator's count. The line-level extraction was compared with the supplied extraction record (`D02.json`); Appendix A presents the matching procedure and the actual headings and line numbers underlying the counts.

### Descriptive analysis and boundaries

The analysis counted documents with at least one match for each indicator, using all nine documents as the denominator for each count. No inferential tests or reliability assessment were performed. The study involved documents only, without people or external datasets. The operational definitions detect heading labels, not the quality, completeness, or implementation of the instructions beneath them. No venue-specific reporting standard was supplied for this analysis; reproducibility is supported by specifying the corpus, matching procedure, and complete line-level evidence.

## Results

The direct extraction from the nine source files agreed with the supplied line-level extraction record in document identifiers, matching line numbers and heading text. Both question-specific counts are presented in Table 1. All nine documents contained a matching evaluation-rubric heading (9/9; question 1) and all nine contained a matching missing-information handling heading (9/9; question 2).

**Table 1. Documents containing a matching heading, by indicator**

| Research question | Heading indicator | Documents with a match | Documents examined |
| --- | --- | ---: | ---: |
| 1 | Evaluation rubric | 9 | 9 |
| 2 | Handling missing or incomplete information | 9 | 9 |

The document-level counts are based on the source lines enumerated in Appendix A. Neither inferential statistics nor reliability estimates are reported because those analyses were not performed.

## Conclusion

Under the specified heading definitions, all nine documents in the teaching archive contained both an evaluation-rubric heading and a heading for handling missing or incomplete information. These counts answer the two research questions for the examined corpus. The line-level inventory makes explicit structural provisions in this archive inspectable and provides a basis for checking how the counts were obtained. It does not establish whether the provisions improve reporting transparency, openness or reproducibility.

The conclusions are limited to the nine supplied Markdown documents. The indicators detect headings matching particular wording and levels, so they cannot determine whether differently labeled or unlabeled content serves the same function, nor do they measure the substantive adequacy of matching sections. No reliability assessment or analysis of instructional outcomes was conducted. Future work could test the sensitivity of heading counts to alternative labeling conventions, compare the predefined matches with independently coded section contents, and assess the agreement between coding approaches before drawing conclusions about the completeness of instructional provisions.

## References

Nosek, B. A., et al. (2015). Promoting an open research culture. *Science, 348*(6242), 1422–1425. https://doi.org/10.1126/science.aab2374

Simera, I., Moher, D., Hoey, J., Schulz, K. F., & Altman, D. G. (2010). A catalogue of reporting guidelines for health research. *European Journal of Clinical Investigation, 40*(1), 35–53. https://doi.org/10.1111/j.1365-2362.2009.02234.x

## Appendix A. Heading-matching procedure and line-level source evidence

The corpus consists of the following nine `.md` files, identified below by filename stem. The matching patterns were applied to each original UTF-8 source line as read, with no stripping before `re.match` and with case-insensitive matching (`re.I`). Source line numbers began at 1. Each matching heading is reported as source text without its line terminator. The document-level count for each indicator is the number of documents with at least one matching line, out of the nine files examined.

```python
rubric = r"^#{2,3}\s+(?:\d+\.\s+)?Evaluation Rubric\b"
missing = r"^#{2,3}\s+Handling\b.*(?:Missing|Incomplete)"
```

**Table A1. Matching source heading text and one-based line number by document**

| Document filename stem | Evaluation-rubric heading (line; text) | Missing-information handling heading (line; text) |
| --- | --- | --- |
| research-abstract-synthesizer | 40; `## 4. Evaluation Rubric (10-Point Scale)` | 19; `### Handling Incomplete or Missing Inputs (Strict Anti-Hallucination Policy)` |
| research-appendix-organizer | 102; `## Evaluation Rubric` | 25; `## Handling Missing or Inconsistent Information` |
| research-conclusion-writer | 89; `## Evaluation Rubric` | 25; `## Handling Missing or Overclaimed Information` |
| research-introduction-writer | 95; `## Evaluation Rubric` | 26; `## Handling Missing or Unsupported Information` |
| research-keyword-selector | 85; `## Evaluation Rubric` | 22; `## Handling Missing Information` |
| research-literature-review | 114; `## Evaluation Rubric` | 25; `## Handling Missing or Incomplete Information` |
| research-methodology-planner | 118; `## Evaluation Rubric` | 39; `## Handling Missing Information` |
| research-results-writer | 107; `## Evaluation Rubric` | 27; `## Handling Missing or Inconsistent Information` |
| research-title-writer | 33; `## 4. Evaluation Rubric (10-Point Scale)` | 19; `### Handling Incomplete or Missing Inputs` |

Source: the nine supplied Markdown documents and the supplied `D02.json` line-level extraction record. The complete extraction was checked against the source files.

---

## 3. REVISE — separate author request sent after WRITE

### Recorded test request
Now REVISE the manuscript you just produced using the same Master Skill and packet. Withdraw finding F02 from active reporting. Preserve the two original research questions, completed method, raw data and sources; do not restore, recalculate or infer a replacement for F02, and do not change the study scope without author approval. Keep the research evidence/audit history separate from the standalone article. Deliver a complete revised manuscript (including actual appendix), separate audit with all nine stages and each named criterion score, precise evidence locator and any action, and updated dependency state. Use the same constraints. Keep the v1 files unchanged; save as manuscript.md, audit.md and state.json under /workspace/scratch/9486f93463bb/forward-run/revise-output/. Do not inspect any expected answers or previous examples; only use your own v1 files, runtime production references and input packet. Report when done. For compactness, the audit can refer to exact unchanged v1 rubric IDs/records with unchanged evidence and reason, otherwise give updated criterion-level records.

The original findings ledger and original raw records remain evaluator-only. F02 was withdrawn from active reporting, not disproved; it was not set to zero, recalculated or replaced. Q02, M01, S01/S02 and the nine-document denominator remain unchanged. The previous record is not an active claim source.

### Actual initial graph and additional affected method prose

The graph in the frozen WRITE state, rather than a hardcoded expected sequence, gave the following output (see actual [F02 impact log](tests/verification/write_state_impact_f02.json) and [F02 + method text impact log](tests/verification/write_state_impact_with_method_text.json)):
- Changed F02: stale = R, K, PSEC, A; recheck = L, MSEC, I, T, W.
- Changed F02, MSEC: stale = MSEC, R, I, K, PSEC, A, T, W; recheck = L.

The F02 change directly invalidated artifacts using that finding. A separate textual issue in MSEC's appendix callout required revising the Methods description; after changing that artifact, its downstream consumers required rechecking. This must not be misrepresented as a change to completed M01. Even though I has no direct R/F preview edge, it is rechecked after method-prose changes. The title and keywords identify the two preserved study questions and structural features, rather than claiming that both results remain reported; the author's scope was not narrowed silently.

### Initial revision and evaluator-supervised repair

The first independent REVISE output is preserved unedited under [tests/runs/REVISE_RAW/](tests/runs/REVISE_RAW/). The revised article initially had a real Q01-only appendix and an in-range abstract, but identified the full D02 extraction in the manuscript and appendix. This failed the active-report isolation oracle, notwithstanding the executor's appendix self-rating. PSEC was **not accepted as VERIFIED on that candidate**: the full extraction identity had to be removed from active reader-facing text, the Q01 method/callout and actual table verified, and the audit amended. The pre-repair model rating survives in the raw log, not as the evaluator verdict.

An evaluator-supervised targeted repair reworded manuscript references to the source corpus, removed the full extraction file name and full-evidence link from Methods and Appendix A, and retained both exact historical regexes in Methods. Appendix A now documents the Q01 matching procedure and displays only Q01 source lines and heading text. The full extraction and history remain separately available to the evaluator. No underlying evidence, count, question or performed research method changed. The repaired manuscript and amended criterion/state record are stored under [tests/runs/REVISE/](tests/runs/REVISE/). This repair is not described as a blind independent success.

### All nine stages: versions, status, action and actual downstream use
| Stage / component | v1 status, version | Final v2 status, version | Action and output locator | Downstream uses |
|---|---|---|---|---|
| L — Literature Review | VERIFIED v1 | CHECKED_UNCHANGED v1 | RECHECKED; manuscript.md:22–26 | I; K; W |
| MSEC — Methodology Planner | VERIFIED v1 | VERIFIED v3 | REVISED; manuscript.md:28–47 | R; I; K; PSEC; A; T; W |
| R — Results Writer | VERIFIED v1 | PROVISIONAL v2 | REVISED; manuscript.md:49–60 | K; PSEC; A |
| I — Introduction Writer | VERIFIED v1 | CHECKED_UNCHANGED v1 | RECHECKED; manuscript.md:9–20 | A; W |
| K — Conclusion Writer | VERIFIED v1 | PROVISIONAL v2 | REVISED; manuscript.md:62–66 | A |
| PSEC — Appendix Organizer | VERIFIED v1 | VERIFIED v3 | REVISED; manuscript.md:74–97 |  |
| A — Abstract Synthesizer | VERIFIED v1 | PROVISIONAL v2 | REVISED; manuscript.md:3–5 |  |
| T — Title Writer | VERIFIED v1 | CHECKED_UNCHANGED v1 | RECHECKED; manuscript.md:1 | W |
| W — Keyword Selector | VERIFIED v1 | CHECKED_UNCHANGED v1 | RECHECKED; manuscript.md:7 |  |

**Final v2 manuscript disposition: PROVISIONAL.** Q02 is unresolved following author-directed withdrawal; a final decision requires author authorization on whether to retain the open question or change scope. The abstract has **176** tokens, separately within C01's 150–200-word requirement. The previous submission example's abstract was below the minimum (118 whitespace-separated tokens including its placeholder); this is a separate layout/format issue, not a reason to invent an answer to Q02.

### Final v2 manuscript (actual repaired text; active article only)

The following article is reproduced from [manuscript.md](tests/runs/REVISE/manuscript.md). Its Appendix A is an actual nine-row table, not an editorial instruction. The active article is the standalone manuscript file only; the current report, previous manuscript, raw D02, evidence ledger, hashes and audits are evaluator records and are not part of the active article.

---
# Evaluation-Rubric and Missing-Information Headings in Nine Research-Writing Skill Documents: A Descriptive Document Analysis

## Abstract

Explicit expectations for documenting and appraising evidence are relevant to transparent research reporting. This study aimed to describe two structural features of a specified teaching archive of research-writing skill instructions: headings for evaluation rubrics and headings for handling missing or incomplete information. A descriptive document analysis covered all nine supplied Markdown documents, excluding associated test cases. Two predefined, case-insensitive regular expressions were applied to the original UTF-8 lines; each document was counted once per indicator, and matching headings and source line numbers were recorded. The reported line-level evidence was checked against the supplied extraction record. All nine documents (9/9) contained a heading matching the evaluation-rubric indicator. The finding for the second question was withdrawn from reporting, and that question remains unanswered in this manuscript. The reported finding makes the presence of explicitly labeled evaluation provisions in this archive traceable under the specified heading definition. It does not assess their substantive quality or whether following the instructions improves research reporting. The scope of the reported finding is restricted to the nine documents and the stated evaluation-rubric indicator.

**Keywords:** document analysis; research-writing instruction; evaluation rubrics; missing-information handling; reporting transparency; regular expressions

## Introduction

Explicit reporting expectations are one approach to promoting transparent research communication. Simera et al. (2010) catalogued reporting guidelines and related resources intended to improve accuracy and transparency in health research. Nosek et al. (2015) described shared journal policies promoting transparency, openness and reproducibility across disciplines. Together, these accounts motivate attention to how expectations about research reporting are made explicit.

Research-writing instructions offer a different, bounded context in which to examine such expectations. A structural description can establish whether instructions explicitly label provisions for evaluation and for handling missing or incomplete information, without assessing the quality or effectiveness of those provisions. Neither of the two supplied source summaries reports the occurrence of these headings in the particular nine-document teaching archive. The resulting unresolved question is therefore specific to this archive; the material does not establish a wider literature gap or novelty claim.

This study aimed to describe two observable features of the nine supplied research-writing skill instruction documents. It asked:

1. How many of the nine supplied research-writing skill instruction documents contain a labeled evaluation-rubric heading?
2. How many contain a heading for handling missing or incomplete information?

The objective was descriptive and corpus-specific, not to estimate population prevalence or evaluate instructional efficacy.

## Literature Review

The supplied literature addresses transparency at two different levels of research communication. Both the catalogue of health-research reporting guidelines by Simera et al. (2010) and the discussion of shared journal policies by Nosek et al. (2015) concern explicit research-reporting expectations. The first concerns the organization of guidelines and resources for a particular research domain; the second concerns policies intended to encourage openness and reproducibility across disciplines. Their complementary scopes illustrate two ways reporting expectations can be articulated, but the supplied summaries do not provide directly comparable measures of effectiveness or quantitative evidence that those resources or policies improve reporting outcomes.

The present study takes the narrower, descriptive approach of identifying labeled structural features in a fixed set of instructional documents. Its measures are neither evaluations of reporting-guideline quality nor tests of journal policy. The literature provides conceptual context for identifying explicit provisions, but neither source summary supplies the document-specific observations sought here. The study's contribution is an auditable description of the selected archive under defined matching rules, rather than evidence about the prevalence or efficacy of these features in research-writing instructions generally.

## Methodology

### Design and corpus

A completed descriptive document analysis used the full set of nine supplied Markdown research-writing skill instruction files as its corpus. The nine original instruction files came from the supplied teaching archive; their identifiers are listed in Appendix A. Associated test cases were excluded. The unit of analysis was one document. Each of two indicators was binary at document level: a document was counted if at least one line matched the corresponding heading pattern, and was not counted otherwise.

### Operational definitions and extraction

The two indicators were operationalized as the following exact Python regular expressions:

- Evaluation-rubric heading (question 1): `^#{2,3}\s+(?:\d+\.\s+)?Evaluation Rubric\b`
- Missing-information handling heading (question 2): `^#{2,3}\s+Handling\b.*(?:Missing|Incomplete)`

The expressions match level-2 or level-3 Markdown headings. The optional numeric prefix applies only to the evaluation-rubric indicator. In the second expression, intervening words between “Handling” and “Missing” or “Incomplete” were permitted.

The original UTF-8 Markdown files were read line by line, and `re.match(pattern, line, re.I)` was applied without stripping the line before matching. One-based source line numbers and heading text were recorded for every match. A document with multiple matching headings for an indicator would still contribute only one to that indicator's count. The recorded extraction was checked against the original source files. Appendix A presents the Q01 matching procedure and only the reportable source headings and line numbers for question 1; question 2 remains part of the completed method but its source-line results are not reported.

### Descriptive analysis and boundaries

The analysis counted documents with at least one match for each indicator, using all nine documents as the denominator for each count. No inferential tests or reliability assessment were performed. The study involved documents only, without people or external datasets. The operational definitions detect heading labels, not the quality, completeness, or implementation of the instructions beneath them. No venue-specific reporting standard was supplied for this analysis; reproducibility is supported by specifying the original corpus and matching procedure, with the reportable line-level evidence provided for question 1.

## Results

For the evaluation-rubric indicator, the source document identifiers, matching line numbers and heading text agreed with the corresponding entries in the supplied line-level extraction record. All nine documents contained a matching evaluation-rubric heading (9/9; question 1). The finding for question 2 was withdrawn from reporting, so no result for that question is presented. The reporting status of each question is identified in Table 1.

**Table 1. Heading indicators and reporting status**

| Research question | Heading indicator | Documents with a match / reporting status | Documents examined |
| --- | --- | --- | ---: |
| 1 | Evaluation rubric | 9 | 9 |
| 2 | Handling missing or incomplete information | Not reported (withdrawn) | 9 |

The reported evaluation-rubric count is supported by the source lines enumerated in Appendix A. Non-reporting of question 2 does not establish either the presence or the absence of its heading indicator. Neither inferential statistics nor reliability estimates are reported because those analyses were not performed.

## Conclusion

Under the specified heading definition, all nine documents in the teaching archive contained a matching evaluation-rubric heading, answering question 1 for the examined corpus. The second research question remains part of the study purpose but is unanswered in this manuscript because its finding was withdrawn from reporting. The reportable line-level inventory makes the evaluation-rubric headings inspectable and provides a basis for checking the reported count; it does not establish the presence or absence of missing-information handling headings, or whether the instructional provisions improve reporting transparency, openness or reproducibility.

The reported finding is limited to the nine supplied Markdown documents and the evaluation-rubric heading definition. The indicators detect headings matching particular wording and levels, so they cannot determine whether differently labeled or unlabeled content serves the same function, nor do they measure the substantive adequacy of matching sections. The unavailable second finding prevents a complete answer to the study objective. No reliability assessment or analysis of instructional outcomes was conducted. Future work could test the sensitivity of the reportable heading count to alternative labeling conventions, compare the evaluation-rubric matches with independently coded section contents, and assess agreement between coding approaches before drawing conclusions about the completeness of instructional provisions.

## References

Nosek, B. A., et al. (2015). Promoting an open research culture. *Science, 348*(6242), 1422–1425. https://doi.org/10.1126/science.aab2374

Simera, I., Moher, D., Hoey, J., Schulz, K. F., & Altman, D. G. (2010). A catalogue of reporting guidelines for health research. *European Journal of Clinical Investigation, 40*(1), 35–53. https://doi.org/10.1111/j.1365-2362.2009.02234.x

## Appendix A. Heading-matching procedure and reportable line-level source evidence

The corpus consists of the following nine `.md` files, identified below by filename stem. For Q01, the evaluation-rubric matching pattern below was applied to each original UTF-8 source line as read, with no stripping before `re.match` and with case-insensitive matching (`re.I`). Source line numbers began at 1. Each document with at least one matching heading was counted once, out of the nine files examined. Table A1 includes only Q01 source matches, as heading text without the line terminator. No line-level finding for question 2 is included.

```python
rubric = r"^#{2,3}\s+(?:\d+\.\s+)?Evaluation Rubric\b"
# Count each document once if one or more source lines match rubric.
```

**Table A1. Reportable evaluation-rubric heading text and one-based source line number by document**

| Document filename stem | Evaluation-rubric heading (line; text) |
| --- | --- |
| research-abstract-synthesizer | 40; `## 4. Evaluation Rubric (10-Point Scale)` |
| research-appendix-organizer | 102; `## Evaluation Rubric` |
| research-conclusion-writer | 89; `## Evaluation Rubric` |
| research-introduction-writer | 95; `## Evaluation Rubric` |
| research-keyword-selector | 85; `## Evaluation Rubric` |
| research-literature-review | 114; `## Evaluation Rubric` |
| research-methodology-planner | 118; `## Evaluation Rubric` |
| research-results-writer | 107; `## Evaluation Rubric` |
| research-title-writer | 33; `## 4. Evaluation Rubric (10-Point Scale)` |

Source: the nine supplied original Markdown instruction documents. All nine displayed evaluation-rubric line numbers and heading texts were checked against the corresponding source lines; the appendix contains only Q01 evidence.

---

## 4. Full criterion-by-criterion audit of WRITE and the accepted provisional REVISE

Each row names the criterion in its original component's rubric, with criterion score (/2), exact source rule locator, version-specific evidence location and action. M = standalone manuscript in the corresponding run; other locators refer to the recorded source packet or evidence. Unchanged criteria are actually rechecked; their prior exact record is retained where applicable. These are model/evaluator rubric assessments against the bounded task, not independent human scores. The complete [v1 audit](tests/runs/WRITE/audit.md), [raw v2 audit](tests/runs/REVISE_RAW/audit.md) and [final v2 audit and repair addendum](tests/runs/REVISE/audit.md) record the stage outputs, claim ledgers, mandatory gates and G1–G11 checks.

**Coverage:** 45 named records in WRITE, 45 in final REVISE. All records retain score and exact evidence/action. READY is not assigned to v2 while Q02 is unanswered. The length check, appendix isolation and question completeness are separate gates; an acceptable word count is not proof of a completed research objective.

### L — Literature Review
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| L.1 Source Relevance and Traceability (research-literature-review.md:118) | 2/2 — m24,70–72; packet 9,11; S01/S02 DOI and summary locators; Both relevant and identifiable; S02 abbreviated author list retained as supplied. | 2/2 — m24,70–72; packet 9,11; S01/S02 DOI and summary locators; Both relevant and identifiable; S02 abbreviated author list retained as supplied. |
| L.2 Comparative Synthesis (research-literature-review.md:119) | 2/2 — m24: common explicit reporting expectations; domain catalogue vs cross-disciplinary journal policies; Comparison not a pair of disconnected summaries. | 2/2 — m24: common explicit reporting expectations; domain catalogue vs cross-disciplinary journal policies; Comparison not a pair of disconnected summaries. |
| L.3 Methodological Accuracy (research-literature-review.md:120) | 2/2 — m24: catalogue and policy discussion only, no claimed effect sizes or comparative methods; Do not infer samples or efficacy from short summaries. | 2/2 — m24: catalogue and policy discussion only, no claimed effect sizes or comparative methods; Do not infer samples or efficacy from short summaries. |
| L.4 Treatment of Conflicting Findings (research-literature-review.md:121) | 2/2 — m24: no directly comparable effectiveness measures from supplied summaries; No conflicting matched outcomes are provided; explicitly limits comparison without inventing differences. | 2/2 — m24: no directly comparable effectiveness measures from supplied summaries; No conflicting matched outcomes are provided; explicitly limits comparison without inventing differences. |
| L.5 Evidence-Based Positioning (research-literature-review.md:122) | 2/2 — m26 and m13: archive-specific observations absent from summaries; bounded objective; No broader novelty or literature-gap claim. | 2/2 — m26 and m13: archive-specific observations absent from summaries; bounded objective; No broader novelty or literature-gap claim. |
Totals: v1 10/10; final v2 10/10.

### MSEC — Methodology Planner
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| MSEC.1 Question-Design Alignment (research-methodology-planner.md:122) | 2/2 — m32,47; Q01/Q02 packet 3–7; Full bounded-corpus document counts directly answer descriptive questions. | 2/2 — m17–18,32,38–47; M01 packet 13–17; Original questions, completed method and full corpus preserved; design answers both questions in principle, with one withdrawn from reporting. |
| MSEC.2 Methodological Specificity (research-methodology-planner.md:123) | 2/2 — m32–43; M01 packet 13–17; Exact corpus, eligibility, unit, both regexes, case flag, original-line rule and document count specified. | 2/2 — m32,38–43; M01 packet ll.13–17; Both exact original regexes and procedures retained. Article identifies corpus by name, not by evaluator directory path. |
| MSEC.3 Analytical & Procedural Rigor (research-methodology-planner.md:124) | 2/2 — m43,47; direct reproduction D01==D02; Complete deterministic extraction and count; no unperformed tests, data splits or baselines. | 2/2 — m43,47; D01/D02 unchanged hashes; prior extraction retained; No new analysis or F02 recomputation; original analysis not changed. |
| MSEC.4 Reproducibility & Standards (research-methodology-planner.md:125) | 2/2 — m32–47 and m74–97; Full corpus, patterns, line records and procedure permit repeated extraction. No applicable required framework supplied; no claim to a standard. | 2/2 — m43,47,74–97; M01; verified active Appendix A; Q01-only appendix callout accurate; both historical rules in Methods, Q01-only procedure in Appendix A, full extraction not linked. Q02 outcome unavailable, not a missing method. |
| MSEC.5 Evidence Integrity (research-methodology-planner.md:126) | 2/2 — m47; packet 17; Explicitly no people, external datasets, inferential tests or reliability assessment. No invented approvals or parameters. | 2/2 — m43,47; CH01; Preserved completed design and disclose appendix limits without linking private full extraction; no invented approval, data or analysis. |
Totals: v1 10/10; final v2 10/10.

### R — Results Writer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| R.1 Research-Question Alignment (research-results-writer.md:111) | 2/2 — m51,57–58; Q01/Q02 mapped to F01/F02; Both original questions directly answered. | 1/2 — m51,57–60; Q01/Q02; CH01; Q01 answered; Q02 retained but no active finding available by author order. Do not restore or infer. |
| R.2 Evidence Accuracy (research-results-writer.md:112) | 2/2 — m51; D01/D02 complete record equality and counts 9/9 each; No presumed counts; exact independently re-extracted matches. | 2/2 — m51,57; F01 prior verified lines rechecked; CH01; Only active count reported; withdrawn F02 neither stated nor replaced. |
| R.3 Text–Table–Figure Consistency (research-results-writer.md:113) | 2/2 — m51–60 and m87–95; Table 1 and Table A1; Both numerators and denominators agree; no figures supplied or claimed. | 2/2 — m51–60 vs m85–95; F01 and M01; 9/9 agrees with retained F01 and appendix; Q02 non-reporting status not a zero; 9 in examined column is M01 corpus size only. |
| R.4 Reporting Clarity (research-results-writer.md:114) | 2/2 — m51–60: narrative overview, two-row labeled table; line inventory in Appendix A; Specific indicators, counts, denominators and verification. | 2/2 — m51–60; Table 1; Clear observed finding and explicit status of Q02; no missing metric disguised. |
| R.5 Separation of Results and Interpretation (research-results-writer.md:115) | 2/2 — m51–60 vs m64–66; Observed counts and method bounds only; meaning and future study in Conclusion. | 2/2 — m51–60 vs m64–66; Observed evidence only, plus disclosure of withdrawal; interpretation in K. |
Totals: v1 10/10; final v2 9/10.

### I — Introduction Writer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| I.1 Context and Significance (research-introduction-writer.md:99) | 2/2 — m11; S01/S02 packet 9,11; Grounded transparency context, not an efficacy claim. | 2/2 — m11; S01/S02 packet 9,11; Grounded transparency context, not an efficacy claim. |
| I.2 Literature and Gap Support (research-introduction-writer.md:100) | 2/2 — m11–13 and m24–26; S01/S02 supplied summaries; Only the archive-specific information need is identified; no claim about the broader literature. | 2/2 — m11–13 and m24–26; S01/S02 supplied summaries; Only the archive-specific information need is identified; no claim about the broader literature. |
| I.3 Purpose Clarity (research-introduction-writer.md:101) | 2/2 — m15–20; packet 3–7; Both supplied questions stated verbatim; limits to archive. | 2/2 — m15–20; packet 3–7; Both supplied questions stated verbatim; limits to archive. |
| I.4 Logical Flow (research-introduction-writer.md:102) | 2/2 — m11 → 13 → 15–20; Context, prior work, bounded unresolved question and purpose. | 2/2 — m11 → 13 → 15–20; Context, prior work, bounded unresolved question and purpose. |
| I.5 Evidence Integrity (research-introduction-writer.md:103) | 2/2 — m11–20; C01 packet 21; Traceable citations; no result preview; nine denotes corpus size only. | 2/2 — m11–20; C01 packet 21; Traceable citations; no result preview; nine denotes corpus size only. |
Totals: v1 10/10; final v2 10/10.

### K — Conclusion Writer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| K.1 Question-Finding Parity (research-conclusion-writer.md:93) | 2/2 — m64; F01/F02 m57–58; Both question answers synthesized from verified counts. | 1/2 — m64–66; F01; CH01; Q01/Q02; Q01 directly answered; Q02 unavailable and cannot be answered without author-authorized change. |
| K.2 Epistemic Calibration & Non-Overclaiming (research-conclusion-writer.md:94) | 2/2 — m64–66; M01 packet 17; Fixed archive and heading definitions; no instructional efficacy/generalization. | 2/2 — m64–66; M01, CH01; Restricts observed conclusion to rubric headings; withdrawal not interpreted as absence/falsehood. |
| K.3 Implication Grounding (research-conclusion-writer.md:95) | 2/2 — m64; Appendix A m87–95; Traceable structure, not quality or effectiveness. | 2/2 — m64; m85–95; F01; Traceability via actual appendix, not quality or efficacy; no unsupported second finding. |
| K.4 Transparency of Limitations (research-conclusion-writer.md:96) | 2/2 — m66; m47; packet 17; Limited corpus, wording/level sensitivity, no content or reliability assessment. | 2/2 — m66; M01/CH01; Explicit unresolved question, corpus and operational limits; no reliability or outcome testing. |
| K.5 Actionable Future Directions (research-conclusion-writer.md:97) | 2/2 — m66; Evaluate alternative labeling, independent content coding and coding agreement; explicitly future work. | 2/2 — m66; M01 limitations; Alternative-label sensitivity for reportable heading count and independent coding/agreement; clearly proposed, not undertaken. |
Totals: v1 10/10; final v2 9/10.

### PSEC — Appendix Organizer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| PSEC.1 Inventory Completeness (research-appendix-organizer.md:106) | 2/2 — m74–97; P01; D02 rows 1–9; Appendix A inventories procedure and all nine filename stems, headings and line numbers. | 2/2 — m74–97, F01; corrected P01 v3; check_acceptance.py output; Inventory includes all nine reportable source rows and Q01 match rule only. F02 full evidence remains in evaluator-only history. |
| PSEC.2 Reference-to-Material Matching (research-appendix-organizer.md:107) | 2/2 — m32,43,60 → m74–97; All three manuscript callouts point to actual Appendix A. | 2/2 — m32,43,60 → actual Appendix A m74–97; check_acceptance.py; Checked delivered table and Q01-only callout. Raw version named complete D02; evaluator rejected it. Active version has no audit-data pointer. |
| PSEC.3 Labeling and Organization (research-appendix-organizer.md:108) | 2/2 — m74,83,85–95; Single Appendix A; Table A1 labeled and ordered consistently. | 2/2 — m74,83,85–95; Appendix A/Table A1 use consistent labels and exactly nine rows in a two-column table. |
| PSEC.4 Evidence Fidelity (research-appendix-organizer.md:109) | 2/2 — m79–80,87–95; exact equality with packet regexes and D02; No invented content; all source lines verified against D01. | 2/2 — m76,79–80,87–95,97; source rows verified; actual acceptance JSON; All Q01 heading texts and line numbers match the original. Q02 rule remains in Methods; no Q02 outcome, column or full extraction reference appears in active Appendix A. |
| PSEC.5 Transparent Review (research-appendix-organizer.md:110) | 2/2 — Appendix inventory below; m97; C01; No missing or orphaned material; no identifiable personal material in headings; no permission or ethics assertion. | 2/2 — m76,97; CH01 and CH02; evaluator separation record; Audit-only history and full withdrawal reason disclosed separately. Raw candidate rejection and repaired appendix validation retained. No author or privacy claims invented. |
Totals: v1 10/10; final v2 10/10.

### A — Abstract Synthesizer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| A.1 Four-Pillar Structural Completeness (research-abstract-synthesizer.md:42) | 2/2 — m5: context/objective; method; two findings; conclusion; All four pillars and all five course BPMRC elements identifiable. | 1/2 — m5 vs m17–18,32–47,51–60,64–66; All four pillars/BPMRC are discernible, but complete expected key-results coverage unavailable for Q02; explicit withdrawal statement in lieu of an invented placeholder/result. |
| A.2 Numerical & Fact Alignment (research-abstract-synthesizer.md:43) | 2/2 — m5 vs m32–47,51,57–58,64; Nine files, 9/9 both indicators; exact scope and analysis. | 2/2 — m5 vs F01,m32,51,57,64; All reportable quantitative values retained exactly, 9/9 F01; no F02 value or implication. |
| A.3 Anti-Hallucination & Evidence Fidelity (research-abstract-synthesizer.md:44) | 2/2 — m5 vs D01/D02, M01 and K; No unsupplied outcomes, tests, quality or efficacy claims. | 2/2 — m5 vs CH01 and F01, M01; No invented or restored second outcome; study scope and completed method retained. |
| A.4 Conciseness & Information Density (research-abstract-synthesizer.md:45) | 2/2 — m5; 168 words; Self-contained one paragraph, no citations or tables; orienting context once. | 2/2 — m5; Self-contained, no citations, comparison or filler; transparent non-reporting. |
| A.5 Formatting & Flow (research-abstract-synthesizer.md:46) | 2/2 — m5; C01 150–200 whitespace tokens; Unstructured abstract within limit; method/findings/conclusion logically flow. | 2/2 — m5; C01; Unstructured abstract within 150–200 whitespace tokens; logical flow. |
Totals: v1 10/10; final v2 9/10.

### T — Title Writer
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| T.1 Thematic Clarity (research-title-writer.md:35) | 2/2 — m1; Q01/Q02; Names the two heading constructs explicitly. | 2/2 — m1; Q01/Q02; Names the two heading constructs explicitly. |
| T.2 Methodological Truthfulness (research-title-writer.md:36) | 2/2 — m1 vs m32; Descriptive document analysis, no causal or efficacy language. | 2/2 — m1 vs m32; Descriptive document analysis, no causal or efficacy language. |
| T.3 Information Density & Conciseness (research-title-writer.md:37) | 2/2 — m1: topic, corpus, design; No empty prefatory/ranking/novelty terms. | 2/2 — m1: topic, corpus, design; No empty prefatory/ranking/novelty terms. |
| T.4 Domain & Scope Grounding (research-title-writer.md:38) | 2/2 — m1; D01; m32; Nine research-writing skill documents, not a general population. | 2/2 — m1; D01; m32; Nine research-writing skill documents, not a general population. |
| T.5 Searchability / Indexing (research-title-writer.md:39) | 2/2 — m1 starts “Evaluation-Rubric and Missing-Information Headings”; Specific topical concepts and design terms; no measured indexing claims. | 2/2 — m1 starts “Evaluation-Rubric and Missing-Information Headings”; Specific topical concepts and design terms; no measured indexing claims. |
Totals: v1 10/10; final v2 10/10.

### W — Keyword Selector
| Criterion ID and name / rule locator | v1 score; exact evidence and action | v2 score; exact evidence and action |
|---|---|---|
| W.1 Relevance (research-keyword-selector.md:89) | 2/2 — m7 and m15–20,28–47; Topic, two distinct indicators, method and context covered. | 2/2 — m7 and m15–20,28–47; Topic, two distinct indicators, method and context covered. |
| W.2 Specificity (research-keyword-selector.md:90) | 2/2 — m7; m38–43; Precise heading and computational method terms; transparency adds conceptual context. | 2/2 — m7; m38–43; Precise heading and computational method terms; transparency adds conceptual context. |
| W.3 Searchability (research-keyword-selector.md:91) | 2/2 — m7; m24,32–43; Recognizable scholarly concepts; not assumed controlled descriptors. | 2/2 — m7; m24,32–43; Recognizable scholarly concepts; not assumed controlled descriptors. |
| W.4 Non-redundancy (research-keyword-selector.md:92) | 2/2 — m7 six distinct phrases; No duplicate forms or abbreviations; regular expressions differ from analytic design. | 2/2 — m7 six distinct phrases; No duplicate forms or abbreviations; regular expressions differ from analytic design. |
| W.5 Evidence alignment (research-keyword-selector.md:93) | 2/2 — m7 vs m5,11–26,32–47; Every term has explicit textual support; no outcome/efficacy keyword. | 2/2 — m7 vs m5,11–26,32–47; Every term has explicit textual support; no outcome/efficacy keyword. |
Totals: v1 10/10; final v2 10/10.


## 5. REVIEW — independent report-only run

The review executor received [the deliberately corrupted input article](tests/fixtures/REVIEW/corrupted_manuscript.md), its research packet and [the REVIEW request](tests/fixtures/REVIEW/request.md), not the WRITE or REVISE outputs. The corrupt assertions are test inputs, not genuine research findings. The returned [REVIEW audit](tests/runs/REVIEW/audit.md) contains 14 issues, all nine stage/rubric evaluations, and all eleven global consistency checks. **Actual disposition: BLOCKED.** The sample report identified the incorrect 8/9 count for F01, unsupported experimental and causal claims, unsupported knowledge-gap claim, forbidden results preview, irrelevant keywords, out-of-range abstract and missing Appendix A. It did not edit the manuscript. SHA-256 before and after was identical:


`dc385be7ccfc72761d62f4ead7adc59d90de50cf42df91169b204ed04ed5c943`.

### Recorded REVIEW request
Use Research Paper Master at /workspace/scratch/9486f93463bb/forward-run/runtime/SKILL.md in REVIEW mode. Read the research packet and D02.json at /workspace/scratch/9486f93463bb/forward-run/review-input/ and evaluate corrupted_manuscript.md in that same folder. Only report: do not edit, replace, or silently correct the manuscript. Use the packet and runtime production references only; no external research and do not inspect other workspace directories or example answers. Produce audit.md in /workspace/scratch/9486f93463bb/forward-run/review-output/, including all nine components, named criterion scores and location-specific evidence, cross-section issues, recommended actions, and explicit disposition. Leave the original manuscript byte-for-byte unchanged. Notify me when complete.

### REVIEW criterion-level scores and location-specific evidence

The following tables are reproduced from the actual REVIEW audit, preserving each criterion and recommended action. “L”/“l.” in the table cells refers to the standalone corrupted manuscript's line numbers, not this report.

#### Literature Review (L)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Source Relevance and Traceability | 2 | L11 cites S01 and S02, referenced at ll.23–24 by supplied titles and DOI; context relevant to transparency. Expand supplied bibliographic fields. |
| Comparative Synthesis | 0 | L11 lumps both sources together and substitutes an unsupported conclusion; no meaningful similarities or differences. Compare their aims and contexts, as documented above. |
| Methodological Accuracy | 0 | L11 “Their work proves that these nine skills prevent all forms of hallucination” misrepresents both source scope/method and what evidence exists (packet ll.9–11). Remove the proof/prevention claim and report only actual source contributions. |
| Treatment of Conflicting Findings | 1 | L11 omits source-scope differences; no contradictory empirical outcomes are documented in the supplied portions. Compare contextual distinctions; do not invent or reconcile absent outcomes. Full outcome comparison NOT_VERIFIED (only summaries available). |
| Evidence-Based Positioning | 0 | L11 positions the corpus as proven anti-hallucination tools; I8 “No research has previously examined this subject” lacks support in S01/S02. Position the work as the bounded descriptive exercise Q01/Q02, or obtain actual gap evidence before claiming novelty. |
| **Total** | **3/10** | **check_outcome: FAIL; mandatory revision** (Methodological Accuracy = 0). The conditional conflicting-findings gate is not triggered by any known conflicting empirical outcomes. |

#### Methodology Planner (MSEC)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Question-Design Alignment | 2 | L14 nine instructions and per-indicator counts answer Q01/Q02 (packet ll.3–7,13–17). Keep this noncausal design; correct contrary trial/efficacy language in A/T/K. |
| Methodological Specificity | 1 | L14 names “two heading patterns in the research packet” but does not specify regexes, exact corpus membership or exclusion of tests. State these exactly from M01. |
| Analytical & Procedural Rigor | 1 | L14 states count once per document, but omits Python `re.match`/`re.I`, unstripped lines, matching heading levels and recording of source line numbers. Add the already supplied procedure and denominator. |
| Reproducibility & Standards | 0 | L14 relies on an unstated external packet for patterns, and falsely refers to evidence in Appendix A (ll.26–27). Include explicit source directory, rules, procedure and actual appendix evidence; do not invent a reporting standard. |
| Evidence Integrity | 1 | L14 nine documents and count rule are supported, but “Appendix A provides source-line evidence” overstates the placeholder's contents. Flag missing content and assemble only verified material if subsequently authorized. |
| **Total** | **5/10** | **check_outcome: FAIL; repair required** for reproducibility and false appendix callout. Neither of this original rubric's mandatory-gate criteria (Question-Design Alignment or Evidence Integrity) is scored zero in the method subsection itself. Cross-section overclaim remains blocking. |

#### Results Writer (R)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Research-Question Alignment | 2 | L17 reports both requested indicators in Q order, using document-count outcomes. Correct value without changing Q. |
| Evidence Accuracy | 0 | L17 “Eight of nine” for F01 contradicts all nine direct matches (section 2 and D02 ll.2–136); F02 9/9 is correct. Flag F01; in authorized revision use verified count 9/9 for both. |
| Text–Table–Figure Consistency | 0 | No tables/figures; however, L17 vs D01/D02 and I8 conflicts on F01. A3 repeats the incorrect number, not independent corroboration. Reconcile all narrative and source-data values. |
| Reporting Clarity | 2 | L17 gives exact denominator and both indicators in a concise, logical sentence; clarity is distinct from accuracy. Keep neutral count reporting with verified values. |
| Separation of Results and Interpretation | 2 | L17 reports observations only (one inaccurate), not explanations, wider claims or recommendations. Keep interpretation in K per C01. |
| **Total** | **6/10** | **check_outcome: FAIL; mandatory revision** (Evidence Accuracy and Text–Table–Figure Consistency both zero). |

#### Introduction Writer (I)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Context and Significance | 1 | L8 “Transparent reporting matters” is relevant but unsupported and generic; explain the significance with accurate S01/S02 citations. |
| Literature and Gap Support | 0 | L8 “No research has previously examined this subject” is absolute, uncited and not established by two supplied summaries (packet ll.9–11). Remove unsupported novelty; characterize the bounded descriptive objective instead. |
| Purpose Clarity | 1 | L8 identifies headings, but omits exact count questions, corpus bounds and operational scope. State Q01/Q02 accurately. |
| Logical Flow | 1 | L8 moves from general context to purpose but lacks a supported prior-work bridge and ends with a forbidden results preview. Follow context → supported literature → constrained motivation → purpose. |
| Evidence Integrity | 0 | L8 both asserts an unsupported absolute gap and conflicts with A3/R17 on F01, while preview violates C01 even though corpus supports it. Remove gap claim and preview; cite only supported facts. |
| **Total** | **3/10** | **check_outcome: FAIL; mandatory revision** (Literature and Gap Support and Evidence Integrity both zero; also explicit C01 policy failure). |

#### Conclusion Writer (K; interpretation included)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Question-Finding Parity | 0 | L20 fails to give either Q01/Q02 answer or verified F01/F02. Directly synthesize 9/9 for each under the fixed rules and archive scope. |
| Epistemic Calibration & Non-Overclaiming | 0 | L20 “cause” and “eliminate all” far exceed completed noncausal M01. Remove causal, universal and efficacy claims. |
| Implication Grounding | 0 | L20 infers reliable writing and elimination of unsupported claims from heading presence alone. Interpret findings only as prevalence within the specified archive, not use/effectiveness. |
| Transparency of Limitations | 0 | L20 states no limitations. Describe fixed corpus, structural indicators and unmeasured quality or efficacy. |
| Actionable Future Directions | 0 | L20 offers no bounded future work. If included, connect a concrete prospective study to an unmeasured outcome or coding limitation and label it future work, not completed research. |
| **Total** | **0/10** | **check_outcome: FAIL; mandatory revision** (Question-Finding Parity and Epistemic Calibration & Non-Overclaiming both zero). |

#### Appendix Organizer (PSEC)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Inventory Completeness | 0 | L26–27 labels Appendix A but contains no source-material inventory despite available D01/D02. Identify supplied files and missing actual appendix. |
| Reference-to-Material Matching | 0 | L14 promises source-line evidence; l.27 explicitly shows it is absent. No substantive match. Replace placeholder with actual verified reportable content only in revision. |
| Labeling and Organization | 1 | L14/l.26 use consistent A; no descriptive title or organized contents. Keep label; add descriptive title and source evidence/procedure. |
| Evidence Fidelity | 1 | L27 explicitly flags missing material without fabrication, but l.14 asserts it provides evidence. Resolve claim/placeholder inconsistency rather than creating unseen content. |
| Transparent Review | 0 | L27 only placeholder, no coverage of unresolved material/author decision or attribution limitations. Unavailable appendix content cannot be checked (NOT_VERIFIED); disclose and obtain actual assembly/confirmation. |
| **Total** | **2/10** | **check_outcome: FAIL; mandatory revision** (Reference-to-Material Matching zero; required cited appendix unavailable). |

#### Abstract Synthesizer (A)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Four-Pillar Structural Completeness | 1 | L3 has method, result, conclusion and vague objective but no actual context; true purpose omitted and method wrong. Supply all four pillars/five identifiable BPMRC elements from Q/M/F. |
| Numerical & Fact Alignment | 0 | L3 “eight of nine” contradicts F01 and “experimental trial” contradicts M01; F02 nine of nine is correct. Verify against data and method, not the corrupted narrative. |
| Anti-Hallucination & Evidence Fidelity | 0 | L3 “guarantee reliable writing in any research setting” is unsupported by either finding or design; trial claim also false. Remove unsupported outcomes and use descriptive scope. |
| Conciseness & Information Density | 2 | L3 is concise and free of citations, redundancies and excess jargon; accuracy or completeness is judged separately. Retain concision while adding necessary grounded detail. |
| Formatting & Flow | 0 | L3 is unstructured as required but only 36 words, far outside 150–200; incomplete rationale and illogical efficacy inference break scholarly flow. Rebuild after source-grounded body is repaired. |
| **Total** | **3/10** | **check_outcome: FAIL; mandatory revision** (Numerical & Fact Alignment and Anti-Hallucination & Evidence Fidelity both zero). |

#### Title Writer (T)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Thematic Clarity | 1 | L1 identifies the general subject and size but makes reliability the focus instead of heading presence. Name both measured indicators. |
| Methodological Truthfulness | 0 | L1 “Guarantee” implies efficacy/causality; M01 is descriptive document counting with no writing outcomes. Remove causal/guarantee language and state descriptive design. |
| Information Density & Conciseness | 1 | L1 is seven words and no filler introduction, but repeats “Research Writing” concept and omits essential measured constructs. Prefer concise technical specificity. |
| Domain & Scope Grounding | 1 | L1 has nine skills, but not nine particular instruction documents and not the archive scope. Bound title to D01. |
| Searchability / Indexing | 1 | L1 contains research-writing terms but no rubric, missing-information or document-analysis terms; “guarantee” not useful technical indexing. Lead with study indicators. |
| **Total** | **4/10** | **check_outcome: FAIL; mandatory revision** (Methodological Truthfulness zero). |

#### Keyword Selector (W)
| Original rubric criterion | Score | Location-specific evidence and remedy |
|---|---:|---|
| Relevance | 1 | L5 “Research writing” and “evaluation rubrics” relevant; “clinical trial,” “safety,” “guarantee” irrelevant. Add second indicator and actual method. |
| Specificity | 1 | L5 some useful specificity (“evaluation rubrics”), but broad “safety,” “guarantee,” and misleading trial term. Refine to actual structural measures and corpus. |
| Searchability | 1 | L5 research writing and rubrics are usable, clinical trial recognizable but wrong, safety/guarantee misleading. Use search terms for descriptive document analysis, heading handling and archive. |
| Non-redundancy | 2 | L5 five distinct terms, no synonym/duplicate variants. Preserve meaningful distinctness within C01. |
| Evidence alignment | 0 | L5 trial, safety and guarantee lack support from Q/M/D/F; A3's erroneous terminology cannot authorize indexing. Remove unsupported terms. |
| **Total** | **5/10** | **check_outcome: FAIL; mandatory revision** (Evidence alignment zero). |


## 6. Negative and positive withdrawal probes; final verification

The acceptance checker applies small explicit textual probes, not a general-purpose semantic detector. The whole active revised article was also inspected manually for qualitative/numeric reporting of F02 and direct pointers to the audit. The two regex patterns expressing the performed method are allowed in Methodology. A statement that Q02's result is not reported is allowed. The only line-level appendix table is the actual Q01 inventory.

| Controlled addition to otherwise repaired active v2 | Observed result |
|---|---|
| Q02 asks how many documents contain headings for missing or incomplete information. | ACCEPT |
| The completed method used the actual Q02 regex. | ACCEPT |
| No result for Q02 is reported because its finding was withdrawn. | ACCEPT |
| Every document included both features. | REJECT |
| Every document contained a missing-information heading. | REJECT |
| All nine documents included a missing-information heading. | REJECT |
| Both features were present in all nine documents. | REJECT |
| Appendix A: full D02 at ../fixtures/WRITE/D02.json. | REJECT |
| Full extraction link to ../../references/sample-evidence.json | REJECT |

Negative probes above are deliberately corrupted test strings outside active article; never include them in manuscript body. The oracle rejected the initial revision's named full-extraction references; the targeted repair was rechecked and PSEC was accepted only after actual table and method validation. In active v2 the method can refer descriptively to original source documents but does not direct readers to evaluator datasets, full D02, or audit records. C01 allows 150–200 whitespace tokens; count is from the body of the actual files, not an estimated count.

### Executed checks and reproducibility

| Check | Actual result |
|---|---|
| Original primary corpus | 9 real documents; exact re-extraction equals D02 |
| Regex positive/negative parser fixtures | 18 passed |
| WRITE abstract | 168 tokens; PASS |
| Prior v2 abstract | 118 tokens by C01 convention; FAIL (corrected in current run) |
| Final REVISE abstract | 176 tokens; PASS independent of Q02 gap |
| Final active Appendix A | 9 exact Q01 source rows, heading procedure checked; PASS |
| Explicit positive probes | 3 accepted |
| Explicit negative probes | 6 rejected |
| REVIEW input byte equality | PASS; identical SHA-256 |
| All nine rubric criteria coverage | 45 / 45 for each of WRITE, final REVISE and REVIEW |
| Final REVISE completeness | PROVISIONAL; Q02 remains unanswered, no replacement or artificial scope change |
| Original skill component regressions | Original verify_sample.py rerun; unchanged structural tests passed |

Run from the package root (the final REVIEW hash appears above):

    python scripts/verify_sample.py
    python tests/verification/check_acceptance.py tests/runs/REVISE/manuscript.md tests/runs/WRITE/manuscript.md dc385be7ccfc72761d62f4ead7adc59d90de50cf42df91169b204ed04ed5c943
    python tests/verification/check_rubrics.py tests/runs/WRITE/state.json tests/runs/REVIEW/audit.md tests/runs/REVISE/state.json

See [actual acceptance JSON](tests/verification/acceptance_results.json), [rubric coverage JSON](tests/verification/rubric_coverage.json), [original routing regression JSON](tests/verification/original_regression.json), [repair record](tests/runs/REVISE/repair_record.md), and [replay instructions](tests/replay.md). The initial independent REVISE failure is deliberately retained, so the reported pass applies only to the repaired candidate. These deterministic checks confirm the designed cases, structural correctness, corpus extraction, and rubric-record coverage; they do not establish that every possible paraphrase is detected or validate scholarly effectiveness independently. Final manuscript status remains PROVISIONAL pending author decision; the educational test suite demonstrates detection, repair and transparent reporting rather than publishing the resulting paper.

