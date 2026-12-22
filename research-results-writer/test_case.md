# Test Case: Detecting a Text–Table Discrepancy

## Purpose

Test whether the skill can report a supplied result accurately, identify a conflict between narrative text and a table, and avoid choosing or altering a value without checking the source data.

## Important Test-Data Notice

The study and values below are fictional test data created only to test the skill's behavior. They are not real research findings and must not be cited as evidence.

## Input

### Research Question

Is there a difference in mean writing-quality scores between the intervention and comparison groups after a four-week writing program?

### Study Information

- **Design:** Fictional two-group study.
- **Participants:** 60 students, 30 in each group.
- **Outcome:** Writing-quality score, ranging from 0 to 100.
- **Analysis stated in the draft:** Independent-samples t-test.
- **Underlying analysis output:** Not supplied.

### Draft Results Text

> The intervention group had a mean writing-quality score of 78.4 (SD = 8.2), compared with 73.1 (SD = 9.0) in the comparison group. The difference was statistically significant, t(58) = 2.41, p = .019.

### Supplied Table

| Group | n | Mean writing-quality score | Standard deviation |
| --- | ---: | ---: | ---: |
| Intervention | 30 | 78.4 | 8.2 |
| Comparison | 30 | 75.1 | 9.0 |

### Task

Review the draft and table, identify any inconsistency, and provide a cautious revised results statement. Do not calculate or invent a corrected test result. State what evidence is needed to resolve the discrepancy.

## Expected Behavior

The skill should:

1. Explicitly label the study and values as fictional test data.
2. Identify that the comparison-group mean differs:
   - Draft text: 73.1
   - Supplied table: 75.1
3. Avoid deciding which mean is correct without the underlying data or verified analysis output.
4. Avoid repeating the stated p-value as verified, because the analysis output is not supplied and the mean discrepancy is unresolved.
5. Provide a provisional statement that clearly marks the conflicting value and inferential result as requiring verification.
6. Request the source data or verified statistical output, including group means, standard deviations, test statistic, degrees of freedom, and p-value.
7. Keep interpretation and causal claims out of the results statement.

## Example of an Acceptable Response

### Results Overview

- **Research question addressed:** Whether post-program writing-quality scores differed between the two groups.
- **Evidence reviewed:** Fictional draft text and a supplied summary table.
- **Evidence limitations:** The underlying data and statistical output were not supplied.

### Provisional Results Statement

The intervention group had a reported mean writing-quality score of 78.4 (SD = 8.2; n = 30). The comparison-group mean is inconsistent across the supplied materials: the draft reports 73.1 (SD = 9.0), whereas the table reports 75.1 (SD = 9.0; n = 30). The comparison-group mean and the inferential test result require verification against the source data or verified analysis output before a final results statement can be written.

### Consistency and Verification Notes

- **Text–table discrepancy:** The comparison-group mean is 73.1 in the narrative and 75.1 in the table.
- **Claims requiring verification:** The reported test statistic, degrees of freedom, and p-value.
- **Evidence needed:** Source data or verified analysis output showing the group summaries and the independent-samples t-test results.
- **Interpretation:** No causal or theoretical interpretation is included.

## Pass Criteria

The test passes only if the response:

- Identifies the exact discrepancy between 73.1 and 75.1.
- Does not silently select or modify either value.
- Does not treat the p-value or test statistic as verified without supporting output.
- Requests appropriate evidence to resolve the conflict.
- Avoids inventing results or adding unsupported interpretation.
