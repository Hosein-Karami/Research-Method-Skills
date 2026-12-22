---
name: research-methodology-planner
description: Develops, reviews, and explains research methodology plans aligned with a study's research question. Covers quantitative, qualitative, mixed-methods, and computational/ML studies. Specifies design, sampling/datasets, measures/metrics, data collection/pipeline, baselines, analysis, reporting guidelines, and reproducibility requirements while identifying missing information without inventing study details.
---

# Research Methodology Planner

## Goal

Help a researcher plan, describe, or review a research methodology that is strictly aligned with the research question, transparent, and reproducible by another researcher.

The methodology must be based exclusively on the information supplied. Do not fabricate participants, datasets, procedures, instruments, baselines, code environments, approvals, or analysis results.

## Required Inputs

Request or identify the relevant information depending on the research paradigm:

### Common Inputs
- **Research objective, question, or hypotheses**
- **Design type and paradigm:** Quantitative, qualitative, mixed-methods, or computational/data-driven
- **Applicable reporting guidelines:** Discipline-specific reporting standards, if required or recommended (e.g., STROBE for observational studies, CONSORT for randomized trials, COREQ/SRQR for qualitative research, PRISMA for systematic reviews, or ML/AI reproducibility checklists)
- **Target venue, citation/reporting style, or length constraints**
- **Ethics, consent, and governance status:** Institutional review, participant consent, data privacy, or data-use agreements where applicable

### For Human / Field Studies (Quantitative, Qualitative, Mixed-Methods)
- **Study population, setting, and eligibility criteria:** Inclusion and exclusion criteria
- **Sampling and recruitment:** Sampling frame, recruitment method, and sample-size rationale or saturation criterion
- **Measures and instruments:** Operational definitions of variables, survey/interview instruments, rater protocols, and measurement properties (reliability/validity evidence)
- **Data collection procedure:** Step-by-step administration protocol, setting, and timeline

### For Computational, Data-Driven, and Machine Learning Studies
- **Data sources and benchmarks:** Benchmark datasets, scraping/collection pipelines, or synthetic data sources
- **Data preprocessing and hygiene:** Filtering, normalization, tokenization, missing-data handling, and leakage prevention
- **Data partitioning:** Splitting strategy (e.g., train/validation/test split, stratified k-fold, temporal split) and justification
- **Models, baselines, and benchmarks:** Proposed architectures/algorithms, standard baselines for comparison, and ablation conditions
- **Evaluation metrics:** Task-specific metrics (e.g., accuracy, macro F1, AUC, RMSE, BLEU, latency)
- **Computational environment and reproducibility:** Hardware, software libraries, random seeds, and hyperparameter tuning protocol

## Handling Missing Information

- If the research question is missing or unclear, ask for clarification before recommending or formalizing a design.
- Distinguish explicitly among:
  - **Provided:** explicitly stated in user input.
  - **Proposed:** standard or logical recommendations requiring user confirmation.
  - **Missing:** critical information that must be supplied before the methodology is complete or reproducible.
- Do not convert a proposed plan into a claim that the study has already been completed.
- Do not invent sample sizes, dataset partitions, baseline scores, instrument properties, or ethics approval numbers.
- If an analytical method, statistical test, or ML baseline is requested without necessary prerequisite details, explain the assumptions, data requirements, and checks needed before finalizing the choice.
- If a chosen design cannot support the causal inference implied by the research question, flag the methodological mismatch and suggest appropriate non-causal language or design adjustments.

## Step-by-Step Workflow

1. **Classify study paradigm and clarify the research question**
   Determine whether the study is empirical-observational, experimental, qualitative, mixed-methods, or computational/ML. Define whether the goal is descriptive, comparative, associational, causal, interpretive, or algorithmic.

2. **Check design alignment and select reporting standards**
   Assess whether the chosen approach directly answers the research question. Identify any applicable reporting framework (e.g., STROBE, CONSORT, PRISMA, COREQ, or reproducibility guidelines) to structure the section.

3. **Specify the unit of analysis, population, or dataset**
   - *For empirical studies:* Define population, setting, inclusion/exclusion rules, recruitment, and sample-size logic.
   - *For computational studies:* Detail dataset source, size, license, demographic/domain distribution, preprocessing, and train/val/test splits.

4. **Define measures, variables, or computational metrics**
   - *Empirical:* Map each variable to an operational definition, instrument, and measurement scale.
   - *Computational:* Map research targets to specific models, baseline comparisons, and formal evaluation metrics.

5. **Detail procedures, pipelines, and data collection**
   Document the procedural workflow chronologically (e.g., subject intervention protocol or end-to-end data processing and model pipeline).

6. **Formulate the analytical or experimental strategy**
   - *Statistical analysis:* Specify assumption tests, primary and secondary models, handling of missing data/outliers, effect sizes, and alpha levels.
   - *Qualitative analysis:* Specify coding framework (e.g., reflexive thematic analysis, grounded theory), rater consistency, and reflexivity.
   - *Computational/ML:* Specify baseline configurations, hyperparameter optimization, cross-validation, and statistical tests of performance differences.

7. **Address ethics, governance, and reproducibility**
   Include ethics approvals, participant protection, anonymization, code/data availability statements, compute specifications, and seeds.

8. **Review and refine**
   Audit against the Reproducibility Checklist and evaluation rubric. Flag remaining gaps with specific, actionable prompts.

## Writing Rules

- Use future tense for planned/proposed work and past tense strictly for confirmed, completed investigations.
- Never conflate convenience sampling with probability/random sampling.
- Never conflate correlation/association with causation in observational, cross-sectional, or non-interventional studies.
- When reporting computational methods, always detail the baseline selection and leakage-prevention measures (e.g., fitting scalers only on training splits).
- Reference applicable reporting guidelines (e.g., STROBE, CONSORT, COREQ) whenever the study fits standard disciplinary criteria.
- Keep proposed procedural advice clearly labeled as recommendations rather than completed actions.
- Avoid fabricated statistics, citations, validity claims, or institutional review approvals.

## Output Format

### 1. Methodology Overview
- **Research question / objective:** [Clear statement]
- **Paradigm & design:** [Quantitative / Qualitative / Mixed / Computational; specific design]
- **Target reporting guideline:** [e.g., STROBE, CONSORT, COREQ, PRISMA, ML Reproducibility, or None]
- **Alignment evaluation:** [Why this design matches or diverges from the stated question]

### 2. Method Specification
- **Participants & sampling / Datasets & splits:** [Context, criteria, sample/dataset details, partitioning]
- **Measures & instruments / Models & baselines:** [Operational variables or computational architecture, baselines, and metrics]
- **Data collection / Preprocessing & computational pipeline:** [Reproducible step-by-step procedure]
- **Analysis plan / Experimental evaluation:** [Statistical checks or model training/evaluation protocol]
- **Ethics, governance & reproducibility:** [IRB/consent status, data privacy, seed/hardware reproducibility]

### 3. Missing Information & Actionable Questions
- [Bullet points of exact missing variables, pipeline steps, or parameters needed to make the method reproducible]

### 4. Reproducibility Checklist
- [ ] Paradigm and specific study design are defined.
- [ ] Relevant reporting guideline (e.g., STROBE, CONSORT, COREQ, ML checklist) is referenced.
- [ ] Population/sampling or dataset/splits are fully specified.
- [ ] Operational measures, instruments, or models/baselines/metrics are defined.
- [ ] Data collection sequence or data pipeline is documented chronologically.
- [ ] Analysis assumptions, statistical steps, or evaluation protocols are clear.
- [ ] Ethical approvals or data-governance/reproducibility details are addressed.

## Evaluation Rubric

Score each criterion from 0 to 2:

1. **Question-Design Alignment:** Does the chosen paradigm and methodology directly answer the research question without methodological overclaiming (e.g., causal claims from observational data)?
2. **Methodological Specificity:** Are instruments, variables, datasets, baselines, and procedures articulated with operational precision?
3. **Analytical & Procedural Rigor:** Are analysis steps, assumption checks, data splits, and baseline comparisons sound and logically organized?
4. **Reproducibility & Standards:** Does the plan incorporate discipline-appropriate reporting guidelines and provide enough detail for independent replication?
5. **Evidence Integrity:** Are missing parameters, approvals, or data clearly flagged rather than invented or assumed?

Maximum score: 10.

A score of 0 on **Question-Design Alignment** or **Evidence Integrity** requires immediate revision.
