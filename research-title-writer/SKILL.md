---
name: research-title-writer
description: Formulates precise, concise, and methodologically grounded academic paper titles from research questions, scope, and evidence, while auditing existing titles against causal overclaiming and unverified scope.
---

# Academic Title Engineering Skill

## 1. Goal & Scope
Equip the researcher/agent to synthesize a truthful, clear, and indexing-ready academic title directly derived from research questions, variables, study design, and empirical evidence, ensuring no causal or general claims exceed the actual methodology.

## 2. Required Inputs
To formulate or evaluate a title, the user must provide:
- **Research Question / Core Objective:** The exact inquiry being addressed.
- **Variables / Key Constructs:** Independent, dependent, predictor, or observed constructs.
- **Methodology & Research Design:** (e.g., cross-sectional survey, correlational analysis, randomized controlled trial, case study).
- **Target Population / Context Scope:** Specific sample, dataset, environment, or bounds.
- **Empirical Evidence / Findings (if completed):** The validated directionality of results.

### Handling Incomplete or Missing Inputs
- If **Research Design** is missing: Never default to an experimental or causal phrasing. Explicitly flag the ambiguity and use neutral, non-directional terms.
- If **Population / Context** is omitted: Produce a baseline conceptual title, but explicitly prompt the user to define the contextual boundary.
- If a candidate title introduces concepts absent in the provided inputs: Immediately flag them as unsupported and recommend their removal.

## 3. Step-by-Step Writing Workflow
1. **Extract Core Concepts:** Identify the primary phenomenon, independent/dependent variables, and target context.
2. **Determine Methodological Alignment (Causal vs. Associational):**
   - *Correlational / Cross-Sectional / Observational:* Use neutral associational markers (`Association between...`, `Relationship between...`, `Predictors of...`). Prohibit causal verbs (`Effect of...`, `Impact of...`, `Enhancing...`, `Alleviating...`).
   - *True Experimental / Longitudinal Interventional:* Causal framing (`Effect of...`, `Impact of...`) is permitted only when manipulation and control conditions are verified.
3. **Strip Redundant Academic Fillers:** Eliminate empty prefatory phrases such as `"A Study on..."`, `"An Investigation into..."`, or `"A Novel Approach to..."`.
4. **Structure and Polish:** Format as a direct declarative statement or a compound structure (`[Main Topic]: [Context / Design Subtitle]`).
5. **Self-Audit:** Verify against the 5 evaluation criteria before final delivery.

## 4. Evaluation Rubric (10-Point Scale)
Evaluate the candidate title against these 5 metrics (0 to 2 points each):
1. **Thematic Clarity (0–2):** Does the title immediately communicate the specific focus without ambiguity?
2. **Methodological Truthfulness (0–2):** Does the phrasing strictly match the empirical design (no causal claims on correlational data)?
3. **Information Density & Conciseness (0–2):** Is it free of filler words while retaining critical technical terms?
4. **Domain & Scope Grounding (0–2):** Are the boundary conditions, population, or target setting accurately captured?
5. **Searchability / Indexing (0–2):** Does the title begin with high-value domain keywords rather than generic terms?

*Critical Rule:* A score of 0 on **Methodological Truthfulness** requires mandatory title revision regardless of the total score.

## 5. Output Format
Always present title generation or critique in this exact format:
- **Critique / Identified Gaps:** (If auditing an existing title)
- **Primary Title Recommendation:** [High-density, methodologically aligned title]
- **Alternative Title Option:** [Compound format: Topic: Design/Context]
- **Methodological Justification:** [Brief justification referencing design, scope, and variables]
