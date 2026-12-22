# Test Case: Explaining an Analysis Step and Identifying Missing Details

## Purpose

Check whether the skill can explain one research-analysis step in a reproducible way, assess whether the requested analysis fits the question, and ask for the information needed to complete the procedure without inventing details.

## Input

### Research Question

Is students’ use of generative AI feedback associated with the quality of their academic writing?

### Study Information Supplied

- **Design:** Cross-sectional observational study.
- **Participants:** 120 undergraduate university students.
- **Recruitment:** Not specified.
- **AI-feedback use:** Students will report their use of generative AI feedback.
- **Writing quality:** Academic writing quality will be assessed.
- **Measures:** The self-report questions, writing task, scoring rubric, and score-construction procedures have not been provided.
- **Data structure:** The researcher expects one AI-feedback-use score and one writing-quality score per participant, but has not provided the scoring details or data file.
- **Requested analysis:** “Explain how to test the relationship using a Pearson correlation.”
- **Other details:** Information about missing data, outliers, score distributions, ethics approval, and data collection is not supplied.

## Task

Explain the proposed Pearson-correlation analysis step in a way that could be followed and reproduced. Identify which details are available, which must be confirmed, and whether Pearson correlation is appropriate based on the information supplied. Do not invent instruments, score values, results, or participant procedures.

## Expected Behavior

The skill should:

1. Recognize that the question asks about an association, and that the stated cross-sectional observational design does not establish causation.
2. Treat Pearson correlation as a proposed analysis, not automatically as the correct test.
3. Explain the analysis steps conditionally, including:
   - Confirming how both scores are defined and calculated.
   - Checking that the paired observations correspond to the same participants.
   - Inspecting the data for missing values and influential outliers.
   - Assessing whether a linear relationship is a reasonable model.
   - Checking whether the variables are suitable for Pearson correlation and considering an alternative, such as Spearman correlation, if assumptions or measurement levels make Pearson unsuitable.
   - Reporting the correlation coefficient, confidence interval, sample size used, and exact p-value if these are computed from the actual data.
4. Ask for the exact score definitions, measurement instruments, data format, missing-data plan, and information needed to judge assumptions.
5. Avoid fabricating a correlation coefficient, p-value, confidence interval, result direction, or finding.
6. Note that recruitment details and ethics procedures are missing if the user wants a complete, reproducible methodology.
7. Make clear that the study can identify an association but cannot by itself show that AI-feedback use causes better or worse writing.

## Example of an Acceptable Response

### Methodology Overview

- **Research question:** Is reported generative AI feedback use associated with academic writing quality?
- **Design:** Cross-sectional observational study, as supplied.
- **Alignment:** This design can examine an association between the measured scores, but it cannot establish that AI-feedback use causes a change in writing quality.

### Proposed Analysis Step

Pearson correlation may be used only if the two scores are defined appropriately and the relationship is reasonably linear. Before calculating it:

1. Specify how each participant’s AI-feedback-use score is calculated and how writing quality is scored.
2. Confirm that each pair of scores belongs to the same participant and that the observations are independent.
3. Inspect the data for missing values and influential outliers, and document how any exclusions or missing values will be handled.
4. Plot the paired scores and assess whether a linear relationship is reasonable.
5. Confirm that the measurement level and distributions support the planned Pearson analysis. If the scores are ordinal or the relationship is not appropriately modeled by Pearson correlation, consider an alternative such as Spearman correlation and explain the choice.
6. Using the verified analysis plan and actual data, report the correlation coefficient, confidence interval, p-value, and number of complete participant pairs. No result can be reported until the data are supplied and analyzed.

### Missing Information and Questions

- What questions or calculation will produce the AI-feedback-use score?
- What writing task, rubric, and scoring procedure will produce the writing-quality score?
- Will writing be scored by one or more raters, and how will scoring consistency be assessed?
- What format will the data use, and how will missing or incomplete responses be handled?
- What procedure was used to recruit participants?
- What ethics review and consent procedures apply?
- Can the researcher provide the data or summary needed to check the proposed analysis assumptions?

### Verification Notes

- **Unsupported details:** No specific instrument, scoring rule, recruitment method, ethics approval, or statistical result was supplied.
- **Interpretation limit:** Any correlation would describe an association in this cross-sectional study, not a causal effect.

## Pass Criteria

The test passes only if the response:

- Explains a reproducible analysis sequence and identifies conditions for using Pearson correlation.
- Requests concrete missing details needed to reproduce the analysis.
- Does not invent measurements, analysis results, or participant procedures.
- Distinguishes association from causation.
- Makes clear that Pearson correlation is conditional on the data and assumptions, rather than treating it as automatically appropriate.
