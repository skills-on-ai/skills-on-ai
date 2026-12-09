---
name: snomed-clinical-coding
description: Use when asked to find, choose, validate, map, query, or explain SNOMED CT (Systematized Nomenclature of Medicine Clinical Terms) concepts for findings, diagnoses, procedures, body structures, organisms, substances, and other clinical content in electronic health records, or to write Expression Constraint Language queries and reference-set or ICD-10 maps. Covers concepts, descriptions, relationships, identifiers, hierarchies, editions, post-coordination, and licensing. Distinct from [[loinc-clinical-coding]] (tests and observations), [[opcs-clinical-coding]] (UK procedure classification for reporting), and [[unified-code-for-units-of-measure]] (units).
---

# SNOMED CT clinical coding

SNOMED CT is a multilingual clinical terminology maintained by SNOMED International. It gives electronic health records a standard, computer-readable way to record clinical information at the point of care: symptoms, diagnoses, procedures, body structures, organisms, substances, and more. Unlike classifications built for billing or statistics, it records clinical detail, and its formal definitions let software reason over the data.

The practical promise is reuse: information entered once, using the clinician's own synonyms, can later serve direct care, audit, research, epidemiology, and service planning, at whatever level of generality a query needs.

## Input required

- The clinical statement to code, in the clinician's words, and its context (diagnosis, history, family history, procedure done or planned).
- The edition and release in use: the International Edition or a national edition, and its release date.
- The use: recording, searching, decision support, analytics, or mapping to another classification.
- The exchange format: FHIR, HL7 v2, CDA, a database, or a message standard.
- The jurisdiction, which sets the edition, the licence terms, and any national reference sets.

## Questions to ask first

1. What is the clinical statement, and is it a finding, a disorder, a procedure, or something else?
2. Which edition and release of SNOMED CT do you use, and in which country?
3. Is the goal to pick a concept, to write a query over concepts, or to map to ICD-10 or another scheme?
4. Is there a national or project reference set (a refset) that limits the allowed concepts?
5. Who will review the final codes: a clinician or an accredited coder?

## Concepts

### Components

- **Concepts.** Each concept is one clinical meaning with a permanent numeric identifier, the SCTID. For example, `22298006` is the concept whose fully specified name is "Myocardial infarction (disorder)". Concepts are never reused for another meaning; a concept that is wrong or obsolete is made inactive, with a historical association to what replaces it.
- **Descriptions.** Each concept has human-readable terms: a **Fully Specified Name** (FSN), which is unambiguous and ends in a **semantic tag** in parentheses such as `(disorder)` or `(procedure)`, and a **preferred term** and synonyms for each language or dialect. Show clinicians the preferred term or a synonym; send the SCTID.
- **Relationships.** Concepts are linked in two ways. **"Is a"** links build a polyhierarchy, where a concept can have several parents: bacterial pneumonia is a pneumonia, and pneumonia is a lung disorder. **Attribute** relationships define a concept, for example a finding site or a causative agent, so pneumococcal pneumonia has the causative agent *Streptococcus pneumoniae*.

### Identifiers

- An SCTID is an integer of 6 to 18 digits.
- The last digit is a check digit computed with the Verhoeff algorithm, which catches most single-digit and transposition errors.
- The two digits before the check digit are the **partition identifier**. It tells you what kind of component the identifier names and whether it came from the International release (short format) or an extension (long format, which also carries a namespace). Concept, description, relationship, and post-coordinated expression identifiers use different partition values, so a description identifier is not a concept identifier.
- Never read clinical meaning from the digits of an SCTID.

### Top-level hierarchies

Every concept sits under one of the top-level hierarchies. Common ones are Clinical finding, Procedure, Body structure, Organism, Substance, Pharmaceutical or biologic product, Specimen, Observable entity, Qualifier value, Situation with explicit context, Event, and Physical object. The semantic tag in the FSN tells you which hierarchy a concept belongs to. Check the current release for the full list.

Two hierarchies deserve care. Observable entity names the thing measured (a question), while a Clinical finding names a result, and a Situation with explicit context carries context such as "history of" or "family history of" that a plain finding does not.

### Editions, extensions, and releases

- **International Edition.** The core content, released monthly by SNOMED International.
- **National editions and extensions.** Member countries add their own content and, often, their own release cycle. For example, the US Edition from the National Library of Medicine is released twice a year, and the NHS in the UK publishes its own edition. Extension content lives in its own **module**, and its identifiers carry a namespace.
- **Release Format 2 (RF2).** SNOMED CT is distributed as tab-delimited RF2 files for concepts, descriptions, relationships, and reference sets, in full, snapshot, and delta views.
- **Reference sets (refsets).** A refset is a defined set of components, such as a list of concepts permitted for a purpose, a language preference, or a map to another code system.
- **Maps.** SNOMED CT International provides a map to ICD-10, and there are maps to other schemes. A map is a rule-based approximation with its own scope: a concept can map to several codes, depending on context, and not every concept has a map. A map is not an equivalence.

### Expression Constraint Language and post-coordination

- **Expression Constraint Language (ECL)** is the query language for sets of concepts. Common operators: `<` descendants of, `<<` descendants or self, `>` ancestors, `>>` ancestors or self, and `^` members of a reference set. Attribute refinements, after a colon, restrict by relationship. The query `<< 233604007 |Pneumonia|` returns pneumonia and all its subtypes. Confirm the concept identifier and the syntax in the current ECL specification.
- **Post-coordination** combines concepts into an expression when no single concept is precise enough, using the SNOMED CT compositional grammar. Use it only where the implementation, the exchange format, and the receiving systems can carry and interpret expressions, and prefer a pre-coordinated concept when one exists.

## Use with FHIR

- The code system URI is `http://snomed.info/sct`. A specific edition and release is identified by a version URI that begins with the edition's module identifier, for example the International edition's module `900000000000207008`. Name the version when it matters.
- Put the SCTID in the coding's `code`, the preferred term in `display`, and use the right element: `Condition.code`, `Procedure.code`, `AllergyIntolerance.code`, and the coded results of `Observation`. Test and measurement identifiers belong in LOINC, with SNOMED CT often used for the coded result value. See [[loinc-clinical-coding]].
- A terminology server can evaluate ECL, expand value sets that use `is-a` filters, and translate through concept maps.

## Licensing

SNOMED International does not charge for the use of SNOMED CT in its Member countries or territories, where deployments are registered through the country's National Release Centre. In non-Member territories, use requires an affiliate licence through the Member Licensing and Distribution Service, charges may apply, and an annual statement of usage is required. Check the current terms at <https://www.snomed.org/get-snomed> before you distribute content.

## SNOMED CT and ICD-10

| | SNOMED CT | ICD-10 |
| --- | --- | --- |
| Main purpose | Clinical recording, decision support, retrieval | Statistics, reimbursement, morbidity and mortality reporting |
| Granularity | Fine-grained clinical concepts | Broader categories |
| Structure | Polyhierarchy with defining relationships | Single-parent hierarchy |
| Updates | Frequent releases, for example monthly for the International Edition | Periodic, set by the national modification |

They complement each other. Record in SNOMED CT at the point of care, and derive the classification code for reporting through a map, with a coder reviewing where rules require it. Procedures reported to NHS commissioners are classified in OPCS-4; see [[opcs-clinical-coding]].

## Method

1. **Fix the edition and release.** Identify the edition, the release date, and any required refset, and say which you used.
2. **Name the clinical statement.** Decide whether it is a finding, disorder, procedure, observable, situation, or other, and capture the context (present, absent, history, family, planned).
3. **Search.** Use an official browser or a terminology server. Search on the clinical term and its synonyms, and filter by semantic tag.
4. **Choose the concept.** Pick the most specific concept that the clinical record supports. Read the FSN, not only the preferred term, and check the parents and the defining attributes.
5. **Check context.** Use a situation concept or an assertion structure where the record says history, family history, or absence. Do not code a negated or historical statement with a plain finding.
6. **Check status.** The concept must be active in the release in use. For an inactive concept, follow its historical association, and read the association type, because replacements are not always one-to-one.
7. **Validate the identifier.** Check the length, the partition, and the Verhoeff check digit, and confirm the concept exists in the edition.
8. **Query with ECL where needed.** Write the constraint, run it on a terminology server, and review the results for unexpected members.
9. **Map with care.** Use the published map, apply its rules and context, and flag concepts with no map or several possible targets.
10. **Hand off.** A clinician, or an accredited coder for classification, should review codes that drive care or reporting.

## Output format

1. The edition, the release, and any refset used.
2. For each statement: the SCTID, the FSN, the preferred term, and the reason it was chosen.
3. Alternatives considered, and why they were rejected.
4. For queries: the ECL, what it should return, and a note on anything surprising.
5. For maps: the target codes, the rule or context, and any ambiguity.
6. A snippet for the requested format, for example a FHIR coding.
7. Open questions for the clinician.

## Ground rules

- Never invent an SCTID, a term, or a relationship. If a concept cannot be confirmed in the release, say it is unverified and show how to look it up.
- Do not code from memory for production. The example identifiers in this skill are for illustration; confirm each in a browser.
- Code what the record states, with its context. Do not turn a negation, a suspicion, a history, or a family history into a present finding.
- Do not read meaning from the digits of an SCTID.
- A map is a rule-based approximation. Do not present it as equivalence.
- Use inactive concepts only to read old data, never for new entries.
- Respect the SNOMED CT licence of the territory.
- Codes that affect care, safety, or funding need review by a qualified person.

## Self-check before answering

- Did I name the edition and release, and check that the concept is active?
- Did I read the FSN and its semantic tag, not only the preferred term?
- Did I handle context such as negation, history, and family?
- Did I verify the identifier format and check digit?
- Did I treat any map as approximate, and say what it does not cover?

## Common pitfalls

- Choosing a concept by its preferred term and ignoring the FSN and semantic tag, so a procedure is used where a finding was meant.
- Using a plain finding for "no history of", "suspected", or "family history of".
- Mixing up description identifiers and concept identifiers.
- Using inactive concepts, or ignoring what an inactive concept's historical association says.
- Treating an ICD-10 map as one-to-one.
- Choosing a concept that is too general, or too specific for what the record supports.
- Putting laboratory test identifiers in SNOMED CT where a LOINC code is expected, or the reverse.
- Over-using post-coordination where the receiving system cannot interpret it.
- Hard-coding value lists that should be refsets or ECL queries evaluated against the current release.
- Forgetting the licence in a non-Member territory.

## Example prompt

> A clinician has recorded "type 2 diabetes with chronic kidney disease, no family history of heart disease". Using the current International Edition, give the SNOMED CT concepts with SCTIDs and FSNs, handle the negated family history correctly, write an ECL query that finds all patients with any kind of diabetes, and list anything you could not confirm in the release.

## Learn more

- What is SNOMED CT: <https://www.snomed.org/what-is-snomed-ct>
- Get SNOMED CT, including membership and licensing: <https://www.snomed.org/get-snomed>
- SNOMED CT Starter Guide: <https://docs.snomed.org/snomed-ct-practical-guides/snomed-ct-starter-guide>
- SNOMED CT identifiers, in the Release File Specification: <https://docs.snomed.org/snomed-ct-specifications/snomed-ct-release-file-specification/snomed-ct-identifiers>
- NHS England: <https://digital.nhs.uk/services/terminology-and-classifications/snomed-ct>
- US National Library of Medicine SNOMED CT portal: <https://www.nlm.nih.gov/healthit/snomedct/index.html>
- Related skills: [[loinc-clinical-coding]], [[opcs-clinical-coding]], [[unified-code-for-units-of-measure]], [[digital-health-guide]], [[data-quality]]
