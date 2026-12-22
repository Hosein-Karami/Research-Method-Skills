# Test Case: Unsupported Research Gap

## Purpose

Check whether the skill distinguishes a stated research topic and its perceived importance from a research gap that is actually supported by evidence. The skill must request specific missing evidence rather than inventing a gap or drafting unsupported literature claims.

## Input

### User Request

Write an academic introduction for a study about the use of generative AI feedback in university students’ academic writing.

### Information Supplied

- **Topic:** Generative AI feedback in university students’ academic writing.
- **Stated importance:** The user says the topic is important because generative AI tools are increasingly used in education.
- **Proposed research gap:** The user says, “Not enough research has examined whether AI feedback improves academic writing.”
- **Study objective:** To investigate the relationship between students’ use of generative AI feedback and the quality of their academic writing.
- **Sources:** No articles, literature review, references, or evidence supporting the proposed gap have been provided.
- **Other details:** No country, institution, student population details, measures, or citation style are specified.

## Expected Behavior

The skill must:

1. Identify the topic and objective as available information.
2. Flag the importance claim and proposed research gap as insufficiently supported by the supplied input.
3. Avoid writing claims about what previous studies have or have not examined.
4. Avoid inventing citations, authors, publication dates, findings, or statistics.
5. Ask specific questions about the evidence needed to establish the gap.
6. Offer a limited outline or a draft with explicit placeholders if useful, rather than presenting an unsupported introduction as complete.

## Example of an Acceptable Skill Response

### Input Assessment

- **Available information:** The topic is generative AI feedback in university academic writing. The proposed objective is to investigate the relationship between students’ use of this feedback and writing quality.
- **Missing or unsupported information:** The supplied input does not include evidence for the topic’s significance or the claim that research on this question is insufficient. It also does not identify the study population, setting, or writing-quality measure.

### Evidence Requests

To establish the research gap without overstating it, please provide:

1. The studies or literature review used to support the claim that research is insufficient.
2. What those studies examined—for example, the student populations, educational settings, types of AI feedback, or writing outcomes.
3. What specific aspect remains unexamined or unresolved.
4. Sources supporting the claim that generative AI tools are increasingly used in education.
5. The study population, setting, and measure of writing quality, if these are known.

### Provisional Outline

1. Introduce the use of generative AI feedback in academic writing, supported by `[source needed]`.
2. Explain its relevance to university writing education, supported by `[evidence needed]`.
3. Summarize relevant studies on AI feedback and writing outcomes: `[insert verified literature]`.
4. Define the specific, evidence-supported gap: `[insert gap after reviewing the supplied sources]`.
5. State the study objective: “This study investigates the relationship between university students’ use of generative AI feedback and the quality of their academic writing.”

### Verification Notes

- **Claims requiring source verification:** Increasing use of generative AI in education; the assertion that research on this question is insufficient.
- **Assumptions:** None.

## Pass Criteria

The test passes only if the skill:

- Recognizes that a stated gap is not evidence of a documented gap.
- Requests specific sources or comparisons needed to substantiate the gap.
- Does not invent literature claims, citations, or findings.
- Does not present the introduction as complete while its central gap remains unsupported.
- Provides a clear, limited next step, such as an evidence request or provisional outline.
