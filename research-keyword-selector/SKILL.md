---
name: research-keyword-selector
description: Extracts core concepts from a research text and proposes concise, searchable academic keywords. Identifies redundant, synonymous, overly broad, and irrelevant terms. Use this skill when selecting, reviewing, or refining keywords for a research paper.
---

# Research Keyword Selection Skill

## Goal

Identify a concise set of accurate, searchable keywords that represent the main concepts, population, context, and methods of a research paper. Remove or consolidate redundant, synonymous, overly broad, and irrelevant terms without introducing concepts unsupported by the supplied text.

## Required Inputs

The user should provide one or more of the following:

- The article title, abstract, research question, or relevant manuscript excerpt
- The paper's main concepts, variables, or topic
- The target field or discipline, if not clear from the text
- Any journal, assignment, or indexing requirements, including a keyword limit
- An initial keyword list, if the user wants the list reviewed

## Handling Missing Information

- If no research text or topic is provided, ask the user to provide a title, abstract, research question, or relevant excerpt.
- If the field is unclear and affects the choice of terminology, ask for clarification or state the assumption being used.
- If a keyword limit is not specified, propose a concise list and label the number of suggested keywords.
- Do not invent study concepts, populations, methods, or findings that are absent from the supplied material.
- If a controlled vocabulary or thesaurus is required, ask which one to use. Do not claim that a term is an approved descriptor unless it has been verified in the specified vocabulary.

## Step-by-Step Workflow

1. **Read the supplied text**
   Identify its central topic, key concepts, variables, population or context, and method where relevant.

2. **Create an initial candidate list**
   Extract specific terms and established phrases that accurately represent the paper. Prefer terms likely to be used in academic searches and indexing.

3. **Check relevance**
   For each candidate, verify that it represents a substantial concept in the paper. Remove terms that are merely mentioned in passing or unrelated to the research focus.

4. **Check redundancy and synonymy**
   Identify exact synonyms, spelling variants, abbreviations, and near-duplicates.
   - Keep one clear canonical keyword when two entries express the same concept.
   - If useful, record an abbreviation or variant separately as a search synonym, but do not count it as an additional keyword unless the user or publication requires it.
   - Do not merge related concepts that have distinct meanings.

5. **Check specificity**
   Replace vague or overly broad terms with more precise terms when the text supports the change. Keep a broad term only when it adds meaningful search value or is required by the assignment.

6. **Finalize the list**
   Provide a concise, non-redundant set of keywords. Respect any stated keyword limit. Do not claim that the keywords are ranked by search volume unless search-volume evidence was supplied or obtained.

7. **Explain decisions**
   Briefly state why important terms were retained, consolidated, or removed, especially when the user supplies an initial list.

## Rules

- Select keywords from the supplied research text; do not add unsupported concepts.
- Prefer established, specific academic terms over vague phrases.
- Preserve meaningful distinctions between related concepts.
- Avoid using the paper's entire title as a keyword list.
- Avoid duplicate singular/plural forms, spelling variants, or abbreviations as separate keywords unless required.
- Do not use generic terms such as "research," "study," or "article" unless a specific requirement makes them useful.
- Do not treat a keyword as irrelevant solely because it is broad; explain its value or lack of value in context.
- When appropriate, present an abbreviation as a search synonym beside its canonical term.

## Output Format

### Proposed Keywords
1. [Keyword]
2. [Keyword]
3. [Keyword]

### Review of the Initial List
| Initial term | Decision | Reason |
| --- | --- | --- |
| [Term] | Retain / Consolidate / Remove | [Brief explanation] |

### Synonyms or Search Variants
- [Canonical term]: [Synonym, abbreviation, or spelling variant, if applicable]

### Notes
- [State any assumptions, missing information, or applicable keyword limit.]

## Evaluation Rubric

Score each criterion from 0 to 2:

1. **Relevance:** Do the keywords represent the paper's central topic?
2. **Specificity:** Are the terms informative rather than unnecessarily broad?
3. **Searchability:** Are the terms recognizable academic search or indexing terms?
4. **Non-redundancy:** Are synonyms, abbreviations, and duplicate forms handled appropriately?
5. **Evidence alignment:** Is every proposed keyword supported by the supplied text?

Maximum score: 10.

A score of 0 for **Evidence alignment** requires revision. A score of 0 for **Relevance** also requires revision. Do not present an unsupported or unrelated term as a recommended keyword.

## Test Case

Use the input and expected behavior in `test_case.md` to check whether the skill can identify relevant concepts, consolidate synonymous terms, and remove an unrelated term.
