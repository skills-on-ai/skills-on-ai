---
name: loinc-clinical-coding
description: Use when asked to find, choose, validate, map, or explain LOINC (Logical Observation Identifiers Names and Codes) codes for laboratory tests, clinical observations, survey instruments, or clinical document types, so that health records exchange results with the same meaning. Covers the six-axis name, code format and check digit, panels, answer lists, units, FHIR and HL7 v2 usage, and local-code mapping. Distinct from [[digital-health-guide]], which covers delivering digital health services in general, and from [[data-quality]], which covers data fitness generally.
---

# LOINC health coding

LOINC is an international code standard for identifying laboratory tests, clinical observations, and clinical document types. It is developed and maintained by the Regenstrief Institute and is free to use under the LOINC license. Its purpose is semantic interoperability: when two systems both say `2345-7`, they mean the same test, so results can be exchanged, pooled, trended, and compared without reading free text.

LOINC names the question that was asked (the test or observation), not the answer. The result value (a number, a coded finding, or text) travels beside the code and, where coded, uses another terminology such as SNOMED CT.

## Input required

- The thing to be coded: a test name, a local code and description, an observation, a form or survey, or a document type.
- For a lab test: the specimen or system, the analyte, the units reported, the method if it matters, and whether the result is numeric, ordinal, or nominal.
- The exchange context: FHIR, HL7 v2, CDA, a registry, or a reporting rule that names required codes.
- The country or program, because some programs publish their own LOINC subsets or value sets.
- The LOINC release in use, because codes can be deprecated or added between releases.

## Questions to ask first

1. What is being coded: a lab test, a clinical observation, a survey or panel, or a document type?
2. For a lab test, what is the specimen, the analyte, the unit, and the scale (quantitative, ordinal, nominal)?
3. Where will the code be used (FHIR, HL7 v2, CDA, registry) and does a program require a specific code list?
4. Do you have the LOINC table or access to a LOINC search tool, and which release?
5. Is the goal to pick one code, to map a whole local catalog, or to validate codes already in use?

## Concepts

### Code format

- A LOINC code is a number, a hyphen, and a single check digit, for example `2345-7`. The part before the hyphen has no fixed length and carries no meaning. Never parse a code to learn about the test.
- The check digit uses the Mod 10 algorithm. For `2345-7`: take the digits from the right (5, 4, 3, 2); form a number from the odd positions (5 and 3, so 53); double it (106); append the even-position digits (4 and 2, so 10642); sum the digits (1+0+6+4+2 = 13); the check digit is the amount needed to reach the next multiple of 10 (20 − 13 = 7).
- Part codes start `LP`, answer codes start `LA`, and group (class) codes start `LG`. In FHIR, these share the same code system as ordinary LOINC codes.

### The six-axis name

Each laboratory and clinical term is defined by up to six parts, written as `Component:Property:Time:System:Scale:Method`:

| Axis | Meaning | Example |
| --- | --- | --- |
| Component (analyte) | What is measured or observed, with any challenge or divisor | Glucose |
| Property | The kind of quantity, such as mass concentration (`MCnc`), substance concentration (`SCnc`), number concentration (`NCnc`), or presence (`PrThr`) | `MCnc` |
| Time aspect | The interval over which it is measured; `Pt` is a point in time, `24H` is a 24-hour collection | `Pt` |
| System | The specimen or the body site or subject observed | Serum or Plasma |
| Scale | The type of result: `Qn` quantitative, `Ord` ordinal, `OrdQn` ordinal or quantitative, `Nom` nominal, `Nar` narrative, `Multi`, `Doc`, `Set` | `Qn` |
| Method | How it was measured; usually left blank, used only where the method changes the clinical meaning | (none) |

Two tests that differ on any axis get different codes. This is why "glucose" alone is not enough: glucose in serum or plasma, in blood, in urine, after an oral glucose challenge, and as a point-of-care capillary result are distinct codes.

### Names and metadata

- Every code has a **Long Common Name** meant for people, for example `Glucose [Mass/volume] in Serum or Plasma`. Also available are a short name, a display name, and related names (synonyms). Use the long common name in screens and the code in messages.
- **Class** groups codes (chemistry, hematology, microbiology, clinical, survey, document, and so on). **Order or observation** (`ORDER_OBS`) says whether a code is for ordering, for reporting results, or for both.
- **Example units** are given as UCUM strings. UCUM is the units standard used with LOINC; send units as UCUM in exchange formats.
- **Status** values are active, trial, discouraged, and deprecated. Do not choose a deprecated or discouraged code for new work, and follow a deprecated code's replacement.

### Panels, answer lists, and documents

- A **panel** is a code that groups other codes, such as a basic metabolic panel or a blood pressure panel. Panel codes name the order or the form; the child codes carry the individual results.
- An **answer list** (`LA` codes) gives the permitted coded answers for a nominal or ordinal question, such as a survey item. Answers can be bound to a question as a value set.
- **Document ontology.** Clinical document codes describe what a document is along axes such as kind of document, type of service, setting, subject matter domain, and author role. They name document types for CDA, FHIR `DocumentReference`, and similar uses, for example discharge summary and progress note types.
- **Surveys and assessments.** Many standardized questionnaires and assessment instruments have LOINC panel and item codes. Some carry third-party copyright terms, so check the license on the specific instrument before redistributing its text.

### Examples

These are well-known codes. Confirm any code against the current LOINC table before use.

| Code | Long Common Name |
| --- | --- |
| `2345-7` | Glucose [Mass/volume] in Serum or Plasma |
| `718-7` | Hemoglobin [Mass/volume] in Blood |
| `8480-6` | Systolic blood pressure |
| `8462-4` | Diastolic blood pressure |
| `85354-9` | Blood pressure panel with all children optional |
| `8867-4` | Heart rate |
| `29463-7` | Body weight |
| `8302-2` | Body height |
| `18842-5` | Discharge summary |

## How LOINC is used in exchange formats

- **FHIR.** The code system URI is `http://loinc.org`. A LOINC code goes in the `coding` of `Observation.code`, `DiagnosticReport.code`, `ServiceRequest.code`, `DocumentReference.type`, and similar elements. Quantity results carry a `value` and a UCUM `unit` and `code` with system `http://unitsofmeasure.org`. Answer lists are value sets identified as `http://loinc.org/vs/<id>`. Part codes are uppercase. HL7 and Regenstrief also publish a LOINC terminology service for FHIR at <https://loinc.org/fhir/>.
- **HL7 v2.** The observation identifier (`OBX-3`) and the ordered test (`OBR-4`) carry a coded element whose coding system is `LN`; local codes sit in the alternate triplet.
- **CDA and national programs.** Many national and regional programs require LOINC for lab results, document types, and quality measures. Check the program's own required list; it may restrict LOINC to a subset.

## Method

1. **Define the concept precisely.** Write down the six axes for the thing you are coding: analyte, property, time, system, scale, and method if it matters. Resolve ambiguity with the lab or clinician, not by guessing.
2. **Search the LOINC table.** Use the official LOINC search tool or the downloadable table. Search by analyte and specimen, then filter by class, property, and scale. Prefer a code whose Long Common Name matches every axis you identified.
3. **Check scale and units.** A quantitative result needs a quantitative code and a UCUM unit; an ordinal or nominal result needs a matching code and, ideally, an answer list. A reported unit that cannot be converted to the code's property (mass versus molar concentration, for example) means a different code.
4. **Check status and order or observation.** Select an active code. Use an order code for orders and an observation code for results where the table distinguishes them.
5. **Decide the method axis.** Choose a method-specific code only when the method changes how results are interpreted or compared. Otherwise pick the code without a method, which is usually the more interoperable choice.
6. **Validate the code.** Check the format and Mod 10 check digit, confirm the code exists in the release in use, and confirm it is not deprecated.
7. **Map local catalogs deliberately.** Keep the local code and the LOINC code together. Record the mapping's confidence (exact, broader, narrower, or unmapped), who reviewed it, the LOINC release, and the review date. Re-run the mapping when a new release deprecates codes.
8. **Carry the display and units.** Send the LOINC code and the sender's original local code and text, because receivers can use the original to catch mapping errors.
9. **Hand off for review.** A clinical or laboratory professional should confirm mappings that affect interpretation of results.

## Output format

1. The concept as the six axes, and any axis that was assumed.
2. The recommended LOINC code, its Long Common Name, its status, and the release checked.
3. Alternatives considered and why they were rejected.
4. Units (UCUM) and scale, with the answer list if one applies.
5. A usage snippet for the exchange format requested, for example a FHIR `Observation.code` coding.
6. Open questions for the laboratory or clinical reviewer.

## Ground rules

- Never invent a LOINC code, name, or axis value. If you cannot confirm a code against the LOINC table, say that it is unverified and show how to look it up.
- Do not recall a code from memory for a production mapping. Use the examples above only as examples and verify against the current release.
- Do not parse meaning from the number in a code.
- Match every axis; do not pick the closest-sounding name.
- Use UCUM for units and keep the original local code alongside the LOINC code.
- LOINC identifies the question. Do not use it to code result values; use an answer list or another terminology such as SNOMED CT for coded answers.
- Respect the LOINC license and any third-party copyright on specific instruments.
- A mapping that changes how results are read is a clinical-safety matter and needs qualified review.

## Self-check before answering

- Did I identify all six axes, and did the chosen code match each one?
- Did I check the scale, the property, and the unit together?
- Is the code active in the release in use, and did I say which release?
- Did I verify the check digit and avoid presenting an unverified code as confirmed?
- Did I keep the local code and note the mapping confidence?

## Common pitfalls

- Mapping by name similarity and ignoring the specimen, so a serum test is mapped to a whole-blood code.
- Confusing mass concentration with substance (molar) concentration, which changes the units and the code.
- Choosing a method-specific code when a method-free code would let results from different labs be compared.
- Using an order code where a result code is needed, or the reverse.
- Mapping one local code to several LOINC codes, or several unrelated local codes to one, without recording why.
- Continuing to use codes that a later release deprecated.
- Putting LOINC codes on result values, or coding a free-text finding with a test code.
- Treating a LOINC code as a diagnosis; it names a test or observation, not a condition (see ICD-10 and SNOMED CT for conditions).
- Dropping the original local code and text, which hides mapping errors from receivers.
- Redistributing a copyrighted survey instrument's text because its codes are freely available.

## Example prompt

> Our lab system reports "GLU FASTING" in mg/dL on serum. Find the right LOINC code, check it for scale and units, and show the FHIR Observation coding. List anything the lab must confirm, and tell me how to verify the code against the current LOINC release.

## Learn more

- LOINC: <https://loinc.org/>
- LOINC license: <https://loinc.org/license/>
- LOINC terminology service using HL7 FHIR: <https://loinc.org/fhir/>
- HL7 Terminology page for LOINC: <https://terminology.hl7.org/LOINC.html>
- Regenstrief Institute: <https://www.regenstrief.org/>
- UCUM, the Unified Code for Units of Measure: <https://ucum.org/>
- Related skills: [[digital-health-guide]], [[data-quality]], [[data-governance]], [[medical-discharge-summary]]
