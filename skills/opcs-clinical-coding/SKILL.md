---
name: opcs-clinical-coding
description: Use when asked to find, parse, validate, place in a chapter, or sequence OPCS-4 (OPCS Classification of Interventions and Procedures) codes for operations, procedures, and interventions recorded in NHS hospital data, or to build or review tooling that does this, including a Rust crate. Covers code structure, chapters, Y and Z subsidiary codes, Volume II indexing, and the National Clinical Coding Standards. Distinct from [[loinc-clinical-coding]], which identifies laboratory tests and observations rather than procedures, and from [[digital-health-guide]], which covers delivering digital health services in general.
---

# OPCS-4 clinical coding

OPCS-4 is the UK procedure classification. NHS clinical coders use it to record operations, procedures, and interventions from inpatient stays, day cases, and some outpatient treatment in England, Scotland, Wales, and Northern Ireland. The records feed hospital reporting, service planning, and funding. OPCS-4 codes procedures; diagnoses are coded separately, in ICD-10. It is maintained by NHS England (previously NHS Digital and, before that, the Health and Social Care Information Centre) and is Crown copyright.

The name comes from the Office of Population Censuses and Surveys, whose fourth revision of the surgical operations classification it descends from. The long-term intention has been to replace it with SNOMED CT, but it remains the mandated procedure classification until further notice.

## Input required

- The procedure text, operation note, or the code or codes to check.
- The OPCS-4 edition and National Clinical Coding Standards (NCCS) edition in force on the date of the episode. Editions take effect on 1 April.
- The task: choose a code, validate a code, place a code in its chapter, sequence a set of codes, or review code or tooling.
- The data context: a hospital spreadsheet, a national extract, or software. Extracts often drop the full stop in a code.
- Whether a qualified clinical coder will review the result.

## Questions to ask first

1. Do you want codes chosen from procedure text, existing codes checked, or tooling built or reviewed?
2. Which OPCS-4 and NCCS edition applies, and what is the episode date?
3. Do you have the official classification files or the NCCS book to hand, or only the text?
4. Which country's service is this for, since some national datasets add rules?
5. Who will approve the final codes: an accredited clinical coder or someone else?

## Concepts

### Code structure

- A code has four characters: a letter, two digits, and a digit, written with a full stop between the third and fourth characters, for example `A01.1`.
- The letter is the chapter. The first three characters (`A01`) are a category, and the fourth character gives the specific rubric. There are no three-character codes: a category on its own is not a valid code to assign.
- The fourth character conventionally includes an "other specified" and an "unspecified" rubric, usually `.8` and `.9`. Choose them only after the record does not support anything more specific.
- A valid format check is therefore: one letter, two digits, a full stop, one digit. The NHS Data Dictionary records the code as four alphanumeric characters (without the stop). Normalise by adding or removing the stop, and keep one form internally.
- A format check does not prove a code exists. Check against the classification file for the edition in force.

### Chapters

Volume I, the tabular list, is arranged in lettered chapters:

| Chapter | Subject |
| --- | --- |
| A | Nervous System |
| B | Endocrine System and Breast |
| C | Eye |
| D | Ear |
| E | Respiratory Tract |
| F | Mouth |
| G | Upper Digestive System |
| H | Lower Digestive System |
| J | Other Abdominal Organs, Principally Digestive |
| K | Heart |
| L | Arteries and Veins |
| M | Urinary |
| N | Male Genital Organs |
| P | Lower Female Genital Tract |
| Q | Upper Female Genital Tract |
| R | Female Genital Tract Associated with Pregnancy, Childbirth and the Puerperium |
| S | Skin |
| T | Soft Tissue |
| U | Diagnostic Imaging, Testing and Rehabilitation |
| V | Bones and Joints of Skull and Spine |
| W | Other Bones and Joints |
| X | Miscellaneous Operations |
| Y | Subsidiary Classification of Methods of Operation |
| Z | Subsidiary Classification of Sites of Operation |

- There is no chapter I, and no code begins with I.
- There is no chapter O, but codes beginning with O exist. These are "overflow" codes added when a chapter ran out of three-character blocks. They sit at the end of their related chapter, and the index shows the chapter letter in parentheses after the code, for example a code `O04.-` indexed with `(L)`. So the first letter of an O code is not its chapter: take the chapter from the tabular list.
- OPCS-4 chapters do not line up with ICD-10 chapters. Chapter A of OPCS-4 is not the procedure counterpart of any ICD-10 chapter.

### Y and Z codes

Chapters Y and Z are subsidiary. They add detail to a main procedure code: Y describes the method (how it was done) and Z describes the site (where it was done). They are used alongside a main code from chapters A to X. Whether a Y or Z code is required, optional, or not permitted with a given main code is set by the tabular list and the NCCS, so check both.

### Volume I and Volume II

- **Volume I** is the tabular list: the authoritative codes, notes, inclusions, and exclusions.
- **Volume II** is the alphabetical index. Terms are indexed by What (the action), Where (the site), and How (the method). Use the index to find a candidate, then confirm in Volume I. An index trail can end at a three-character category, so never code from the index alone.
- The abbreviation "NEC" means "not elsewhere classified".
- The eponyms index is retained for legacy purposes and is no longer maintained.

### National Clinical Coding Standards

The NCCS for OPCS-4 explain how to apply the classification: what to code, how to select and sequence codes, and how to handle common situations, with examples. A new book accompanies each edition, and updates and corrections arrive between editions through NHS England. Coding rules come from the NCCS, not from the shape of the code, so a sequence check requires the NCCS for the right edition.

## Method

1. **Fix the edition.** Identify the OPCS-4 and NCCS editions by episode date. The edition changes on 1 April. Confirm the current edition from NHS England; do not assume it.
2. **Read the source.** Use the operation note or procedure record. Do not code from a diagnosis, and do not code something the record does not state.
3. **Find the candidate through Volume II.** Trail the What, Where, and How, and note the category or code it points to.
4. **Confirm in Volume I.** Read the category, the inclusion and exclusion notes, and the available fourth characters. Pick the most specific code the record supports.
5. **Add Y and Z codes where the standards call for them.** Note the method, the site, and any laterality from the record.
6. **Parse and validate each code.** Check the format, confirm the code is in the edition's classification, and place it in its chapter. Treat O codes as a special case for chapter placement.
7. **Sequence the codes.** Order them as the NCCS requires, with the main procedure first, and check each subsidiary code against its main code.
8. **Record uncertainty.** If the record is ambiguous, name the missing fact and the codes it would change. Ask the clinician or coder rather than guessing.
9. **Hand off.** An accredited clinical coder should approve codes that affect reporting or funding.

## Tooling: validating codes in software

A validator should layer its checks and report which layer failed:

1. **Syntax.** Normalise the code, then check the pattern of a letter, two digits, a stop, and a digit. Reject three-character categories where a full code is required.
2. **Membership.** Check the code against the edition's code list, loaded as data. Do not hard-code the list in source.
3. **Placement.** Map the first letter to its chapter, using the overflow-code table for O codes.
4. **Sequence rules.** Apply NCCS-derived rules, such as Y and Z codes needing a suitable main code, as configuration that is versioned with the edition.
5. **Reporting.** Return the code, its chapter, its edition, and a reason for each failure, so a coder can act on it.

Notes for a Rust implementation:

- A zero-dependency crate is a reasonable choice for a parser, because it embeds easily in pipelines and has a small audit surface. Keep parsing pure (no I/O), return typed errors, and make the data tables and edition explicit inputs.
- The user described an `opcs` crate that parses and validates OPCS-4 codes, places them in chapters, and checks coded sequences against the NCCS. A search of crates.io for a crate named `opcs` returned no result when this skill was written, and no public documentation was found. Treat the crate's API and behavior as unverified: read its source and tests, and check which edition it encodes, before depending on it.
- Test with real boundary cases: codes with and without the stop, lowercase input, the letters I and O, three-character categories, and codes valid in one edition but not another.

## Output format

1. The edition used and the episode date.
2. Each code with its description, chapter, and the reason it was chosen.
3. Y and Z codes and the main codes they accompany.
4. The sequence, if more than one code, and the NCCS rule behind it.
5. Gaps in the record, and questions for the clinician or coder.
6. For tooling reviews, which validation layers exist and which are missing.

## Ground rules

- Never invent an OPCS-4 code, title, chapter, or rule. If a code cannot be confirmed against the classification, say it is unverified and show how to check it.
- Do not use codes from memory for production work. Use the official classification files for the edition in force.
- Code only what the record states. Do not infer a procedure from a diagnosis.
- Follow the NCCS for the right edition; do not apply an older edition's rule to a newer episode.
- Do not mix up OPCS-4, which codes procedures, with ICD-10, which codes diagnoses, or with LOINC, which codes tests.
- Coding affects reporting and funding, so approval belongs to a qualified clinical coder.
- The classification is Crown copyright. Check the licence terms before redistributing its content.

## Self-check before answering

- Did I name the OPCS-4 and NCCS editions and the episode date?
- Did I confirm each code in Volume I, not only the index?
- Does each code have a valid format and a place in the edition's list?
- Did I treat O codes, and chapters Y and Z, correctly?
- Did I separate what the record states from what I assumed?

## Common pitfalls

- Coding from the index alone, ending at a three-character category.
- Assigning a three-character category as if it were a code.
- Reading the first letter of an O code as its chapter.
- Looking for a chapter I or a chapter O.
- Choosing ".9 unspecified" or ".8 other specified" when the record supports a specific code.
- Applying the wrong edition because the episode date and the edition date were not compared.
- Forgetting that extracts drop the full stop, so comparisons fail.
- Treating a format check as proof that a code exists.
- Omitting or misusing Y and Z subsidiary codes.
- Relying on the retired eponyms index.
- Trusting a third-party library without checking which edition it encodes.

## Example prompt

> Here is an operation note and the OPCS-4 codes our coder entered. Check each code's format and chapter, tell me which Y or Z codes the standards would expect, flag anything the note does not support, and say which edition you used.

## Learn more

- NHS England standards page for OPCS-4: <https://standards.nhs.uk/published-standards/opcs-classification-of-interventions-and-procedures>
- NHS Data Dictionary entry for OPCS Classification of Interventions and Procedures: <https://www.datadictionary.nhs.uk/>
- NHS England Clinical Classifications browser, including the NCCS books: <https://classbrowser.nhs.uk/>
- NHS England Terminology Reference data Update Distribution service (TRUD): <https://isd.digital.nhs.uk/trud/>
- OPCS-4 overview: <https://en.wikipedia.org/wiki/OPCS-4>
- Related skills: [[loinc-clinical-coding]], [[digital-health-guide]], [[data-quality]]
