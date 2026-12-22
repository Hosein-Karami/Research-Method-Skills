---
name: calibrated-conclusion-writer
description: Drafts, evaluates, and calibrates research conclusions and implications strictly within the boundaries of verified findings. Flags overgeneralization, causal overclaiming from non-experimental designs, unaddressed limitations, and unsupported recommendations.
---

# Calibrated Conclusion Writer

## Goal

Produce a rigorous, balanced, and evidence-grounded conclusion section that directly answers the research questions, highlights practical or theoretical implications, explicitly acknowledges methodological limitations, and distinguishes supported findings from speculative claims.

Prevent overclaiming, unwarranted generalization from narrow samples, and unsupported policy or instructional prescriptions.

## Required Inputs

Request or identify the following components:

- **Core research questions, objectives, or hypotheses**
- **Verified study findings:** Key empirical results, effect sizes, statistical significance, or qualitative themes
- **Study design and boundary conditions:** Design type (experimental, observational, computational, qualitative), setting, duration, and participant/sample characteristics
- **Sampling method and sample size:** Sampling frame, demographic diversity, and recruitment context
- **Identified limitations:** Measurement constraints, internal/external validity threats, unmeasured confounders, attrition, or benchmark constraints
- **Target audience and scope:** Disciplinary expectations and length/style constraints

## Handling Missing or Overclaimed Information

- If findings or methodology details are missing, do not draft final conclusions; issue targeted clarification questions or provide a conditional draft with clear brackets `[...]`.
- If a draft asserts causal impact (e.g., "proves that X transforms Y") based on observational, correlational, or cross-sectional data, downgrade the claim to an associational statement.
- If conclusions generalize findings from a restricted sample (e.g., convenience sample, single department, one demographic group) to universal populations (e.g., "all students worldwide"), explicitly flag the overgeneralization and restrict the claim to the sampled scope.
- If policy, pedagogical, or clinical recommendations are asserted without direct testing of those interventions, reframe them as tentative, testable future directions.
- Do not introduce new data, unverified literature references, or novel statistical numbers in the conclusion.

## Step-by-Step Workflow

1. **Synthesize core findings against research questions**
   Revisit the original research question and extract the direct, verified answers supported by the results. Avoid repeating tables or full descriptive statistics.

2. **Audit scope and generalizability**
   Check the study design, sample size, sampling strategy, and contextual boundary conditions. Ensure that the target population in the conclusion matches the exact sample investigated.

3. **Formulate calibrated answers**
   Draft concise statements answering each research question. Use epistemically calibrated language:
   - For randomized experimental designs: state causal effects within the experimental conditions.
   - For observational/correlational designs: state relationships, co-occurrences, or predictive patterns without causal assertions.
   - For computational/benchmark studies: report performance gains relative to evaluated datasets and baselines without claiming universal superiority.

4. **Articulate grounded implications**
   Differentiate between:
   - *Direct implications:* Logical consequences directly supported by the findings.
   - *Theoretical contributions:* How findings refine, challenge, or support existing conceptual frameworks.
   - *Tentative implications:* Potential practical applications framed with appropriate caveats.

5. **Elaborate transparent limitations**
   Detail methodological limitations, including sampling constraints, measurement error, short intervention periods, lack of long-term retention data, or potential confounders. Explain how each limitation bounds the interpretation.

6. **Propose focused future research**
   Provide constructive, specific directions for future work that arise directly from the limitations and unaddressed questions, rather than generic platitudes (e.g., avoid simply stating "more research is needed").

7. **Audit for overclaiming and apply rubric**
   Conduct an anti-overclaiming check against the rubric criteria below and finalize the section.

## Writing Rules

- Ensure absolute parity between empirical evidence and interpretive conclusions.
- Never assert causality from correlational or observational data.
- Explicitly circumscribe findings to the studied population, domain, and temporal window.
- Avoid hyperbole (e.g., "revolutionary," "unprecedented," "proves beyond doubt").
- Keep recommendations proportional to the strength and scale of the evidence.
- Transparently state limitations; do not downplay threats to validity.
- Never introduce new empirical findings in the conclusion.

## Output Format

### 1. Scope & Validity Audit
- **Research question(s) answered:** [Direct alignment summary]
- **Sample & context boundaries:** [Population, setting, design constraints]
- **Identified overclaims / extrapolations:** [List of identified overclaims or "None detected"]

### 2. Calibrated Conclusion Section
- **Direct Answer to Research Question(s):** [Precise, calibrated answer based strictly on verified findings]
- **Theoretical & Practical Implications:** [Grounded implications differentiated by evidence strength]
- **Study Limitations:** [Explicit boundary conditions and methodological constraints]
- **Directions for Future Research:** [Targeted, actionable research questions arising from limitations]

### 3. Verification & Calibration Notes
- **Claims downgraded:** [Modifications made to eliminate overclaiming]
- **Required user checks:** [Specific parameters needing empirical confirmation]

## Evaluation Rubric

Score each criterion from 0 to 2:

1. **Question-Finding Parity:** Does the conclusion directly answer the original research question based exclusively on verified results?
2. **Epistemic Calibration & Non-Overclaiming:** Are claims properly bounded by the study design (e.g., no unwarranted causality or universal generalization)?
3. **Implication Grounding:** Are theoretical and practical implications directly derived from the evidence rather than speculative?
4. **Transparency of Limitations:** Are methodological boundaries, sampling limitations, and validity threats candidly addressed?
5. **Actionable Future Directions:** Are proposed future studies concrete, methodologically motivated, and linked to current constraints?

Maximum score: 10.

A score of 0 on **Epistemic Calibration & Non-Overclaiming** or **Question-Finding Parity** requires mandatory revision.
