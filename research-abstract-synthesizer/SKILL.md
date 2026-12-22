---
name: research-abstract-synthesizer
description: Synthesizes structured or unstructured academic abstracts reflecting study background/objective, methods, primary findings, and conclusions. Verifies numerical alignment against the manuscript and strictly refuses to fabricate or guess unprovided findings.
---

# Academic Abstract Synthesis & Verification Skill

## 1. Goal & Scope
To guide researchers and AI agents in writing, restructuring, or auditing an academic research abstract. The abstract must accurately represent the research rationale, methodology, primary findings, and conclusion strictly grounded in provided manuscript text. Under no circumstances should unsupplied numerical values or results be guessed or fabricated.

## 2. Required Inputs
To generate or review an abstract, the user must provide excerpts or summaries of:
1. **Background & Objective:** Context of the problem and explicit research question/purpose.
2. **Methodology:** Study design, participants/data sources, setting, interventions, and primary analytical measures.
3. **Key Findings / Results:** Empirical data, statistical outcomes ($p$-values, effect sizes, percentages, coefficients), or explicit qualitative outcomes.
4. **Conclusion & Implications:** Interpretation of findings and practical or theoretical implications.
5. **Format Constraints (if any):** Target word count (typically 150–250 words) and preference for structured (headed) vs. unstructured format.

### Handling Incomplete or Missing Inputs (Strict Anti-Hallucination Policy)
- **Missing Findings/Data:** If the user supplies the problem and method but omits findings or statistical metrics, **do not invent or approximate numbers, trends, or results**.
  - Halt generation of the completed abstract.
  - Issue an explicit prompt identifying the missing findings.
  - Provide an incomplete scaffolding draft where the missing values are left as explicit, bracketed placeholders (e.g., `[Insert primary outcome metric here]`).
- **Missing Methodology Details:** If the sample size or design is absent, request confirmation or omit specific figures rather than extrapolating.
- **Divergent Claims:** If claims in an existing abstract exceed or contradict evidence presented in the manuscript excerpt, flag the discrepancy immediately.

## 3. Step-by-Step Writing Workflow
1. **Information Extraction:** Extract the 4 core pillars from the source text:
   - *Pillar 1: Context/Objective* (Why was the study done?)
   - *Pillar 2: Methods* (How was it investigated?)
   - *Pillar 3: Results* (What was empirically found?)
   - *Pillar 4: Conclusion* (What do these findings mean?)
2. **Data & Numerical Cross-Check:** Verify that every numerical value, percentage, sample count, and direction of effect in the draft matches the source text verbatim.
3. **Draft Synthesis:**
   - Write concisely in the past tense for completed methods and findings; present tense for general background and conclusions.
   - Maintain high information density; remove literature citations, acronyms used only once, and excessive background commentary.
4. **Scope & Word Count Compliance:** Ensure the generated draft sits within target boundaries (typically 150–250 words) without sacrificing any of the 4 pillars.
5. **Self-Audit:** Run the completed draft against the Evaluation Rubric.

## 4. Evaluation Rubric (10-Point Scale)
Evaluate the abstract across these 5 dimensions (0 to 2 points each):
1. **Four-Pillar Structural Completeness (0–2):** Are Background/Objective, Methods, Results, and Conclusion distinctly identifiable?
2. **Numerical & Fact Alignment (0–2):** Are all stated quantities, statistics, and results 100% identical to the source data without discrepancies?
3. **Anti-Hallucination & Evidence Fidelity (0–2):** Does the text strictly refrain from introducing speculative claims or unstated outcomes?
4. **Conciseness & Information Density (0–2):** Is the draft free of citations, non-standard jargon, redundant introductory throat-clearing, and filler phrases?
5. **Formatting & Flow (0–2):** Does it satisfy word-count bounds and read coherently as a self-contained scholarly summary?

*Gatekeeper Rule:* A score of 0 on **Numerical & Fact Alignment** or **Anti-Hallucination** triggers a mandatory revision.

## 5. Output Format
Deliver abstract outputs using this structure:
```markdown
### Synthesized Abstract ([Structured / Unstructured], [Word Count] words)
[Abstract Text or Scaffolding Draft with Bracketed Placeholders]

### Evidence & Extraction Matrix
- **Objective:** [Extracted statement]
- **Methods:** [Design, sample, tools]
- **Key Findings:** [Verified empirical data or "MISSING"]
- **Conclusion:** [Derived summary]

### Data Gaps & Verification Flags (if applicable)
- [List any missing metrics or discrepancies between abstract claims and source data]
