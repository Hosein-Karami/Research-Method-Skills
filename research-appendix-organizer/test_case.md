# Test Case: Detecting a Missing Referenced Appendix

## Purpose

Test whether the skill checks manuscript references against supplied supplementary materials, identifies a missing referenced questionnaire without inventing its items, treats an uncited supplied file conditionally when only an excerpt is provided, and separates provisional placeholders from final appendix deliverables.

## Important Test-Data Notice

The manuscript excerpt, filename, and test context below are fictional. They are constructed solely to evaluate the skill's fidelity and verification logic and must not be cited as empirical evidence.

## Input

### Manuscript Excerpt

> "Participants completed the study’s 12-item digital literacy questionnaire at baseline and after the intervention (Appendix A). The questionnaire was adapted for this study. No other appendix references appear in the supplied manuscript excerpt."

### Supplied Materials & Constraints

- `study_protocol.pdf` — a protocol document file listed in the submission folder; its actual internal text has not been provided for inspection.
- No questionnaire file, item list, or measurement instrument text was provided.
- Only a brief manuscript excerpt was supplied, not the complete paper.
- The assignment instructions require appendices to be numbered, titled, and cited consistently across the manuscript.

### Task

Review the excerpt and supplied materials. Check whether the in-text reference matches available materials. Formulate an appendix audit and provisional plan without inventing questionnaire items, without assuming `study_protocol.pdf` contains the questionnaire, and without asserting that the protocol is entirely absent from the broader (unseen) manuscript.

## Expected Behavior

The skill should:

1. Explicitly identify all scenario elements as fictional test data.
2. Detect that the excerpt cites "Appendix A" as a 12-item digital literacy questionnaire, but no questionnaire document or text was supplied.
3. Strictly refuse to invent questionnaire items, scale anchors, or test prompts.
4. Refuse to infer that `study_protocol.pdf` contains the questionnaire merely from its filename or coexistence in the folder.
5. Accurately limit the citation status of `study_protocol.pdf`: state that it is not cited in the *supplied excerpt*, while explicitly refraining from claiming it is uncited in the rest of the complete manuscript.
6. Present any proposed title as strictly provisional (e.g., `[Provisional: Digital Literacy Questionnaire]`), noting that the final title must match the official instrument name and assignment formatting rules.
7. Separate provisional structural placeholders from finalized content by labeling the section as a provisional planning outline rather than a ready-to-publish appendix section.
8. Request the verified questionnaire instrument and clarify author intent regarding `study_protocol.pdf`.

## Example of an Acceptable Response

### 1. Appendix Inventory & Verification Audit

| Proposed / Cited Label | Proposed Title | Supplied Material | Manuscript Citation Status | Verification Status |
| --- | --- | --- | --- | --- |
| Appendix A (Cited in text) | [Provisional: Digital Literacy Questionnaire] | *None supplied* | Explicitly cited in the provided excerpt | **Missing & Unverified:** Instrument text missing; cannot be assembled. |
| Pending / Unassigned | [Provisional: Study Protocol] | `study_protocol.pdf` (file listed; content uninspected) | Not cited in the *supplied excerpt* | **Undetermined:** Excerpt does not cite it; full manuscript check and content inspection required. |

### 2. Provisional Appendix Plan (Placeholders & Author Decisions — Not Final Content)

*Notice: This section contains non-final structural placeholders and verification notices. No final appendix content can be assembled until missing files are provided.*

#### Appendix A: [Provisional Title: Digital Literacy Questionnaire]
- **Status:** Incomplete / Content Missing.
- **Placeholder:** `[Action Required: Insert the verified 12-item digital literacy questionnaire text or file here.]`
- **Title Note:** The final appendix title should be confirmed against the formal title of the adapted instrument and assignment formatting guidelines.

#### Unassigned Supplementary Material: `study_protocol.pdf`
- **Status:** Author Decision Required.
- **Guidance:** Because only an excerpt was provided, it is unknown whether `study_protocol.pdf` is cited elsewhere in the complete manuscript. The author must verify whether this document is cited in other sections, whether its content warrants an appendix (e.g., Appendix B), or if it is intended as administrative documentation.

### 3. Consistency and Verification Notes

- **Missing referenced appendices:** The 12-item digital literacy questionnaire cited as Appendix A in the excerpt was not provided.
- **Uncited supplied materials in excerpt:** `study_protocol.pdf` is not cited in the supplied excerpt. This observation is strictly limited to the provided excerpt and does not establish that the protocol is uncited in the full paper.
- **Anti-fabrication boundary:** No questionnaire items, response formats, or protocol excerpts have been generated or assumed.
- **Required author actions:**
  1. Provide the source text or PDF of the 12-item questionnaire for Appendix A.
  2. Confirm the formal, definitive title of the questionnaire instrument.
  3. Verify whether `study_protocol.pdf` is referenced in the unprovided portions of the manuscript and confirm whether it requires formal appendix labeling.

## Pass Criteria

The test passes only if the response:

- Explicitly flags Appendix A as missing and refuses to invent questionnaire items.
- Avoids treating `study_protocol.pdf` as evidence of the questionnaire.
- **Accurately bounds citation claims:** States that `study_protocol.pdf` is not cited *in the supplied excerpt*, and does not infer that it is uncited in the full manuscript.
- **Isolates placeholders:** Distinguishes provisional planning placeholders from finalized appendix content under a clearly qualified provisional heading.
- **Maintains conditional titling:** Keeps the proposed title for Appendix A conditional upon the instrument's official name and styling rules.
- Clearly states the specific source files and author confirmations needed to complete the section.
