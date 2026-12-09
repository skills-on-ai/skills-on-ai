---
name: fhir
description: Use when asked to design, read, write, validate, profile, or debug HL7 FHIR (Fast Healthcare Interoperability Resources) resources and APIs, such as a Patient, Condition, or Observation payload, a REST search, a Bundle, a profile or implementation guide, a terminology-server call, or a SMART on FHIR app. Covers resources, data types, RESTful interactions, search, profiles, terminology operations, and versions. Distinct from [[snomed-clinical-coding]], [[loinc-clinical-coding]], and [[unified-code-for-units-of-measure]], which supply the codes and units that FHIR carries, and from [[digital-health-guide]], which covers delivering digital health services in general.
---

# FHIR

FHIR (Fast Healthcare Interoperability Resources) is the HL7 International standard for exchanging healthcare information electronically. It is built on web technology: resources represented in JSON or XML and exchanged over a RESTful HTTP API. FHIR can be used on its own or alongside older standards such as HL7 v2 messages and CDA documents.

A useful split: terminologies such as SNOMED CT, LOINC, and UCUM say what the data means; FHIR says how it is structured and moved. See [[snomed-clinical-coding]], [[loinc-clinical-coding]], and [[unified-code-for-units-of-measure]].

## Input required

- The use case: what data, between which systems, for what purpose.
- The FHIR version in use (R4, R4B, or R5), because element names and some resources differ.
- Any required profiles or implementation guides, such as a national core profile.
- The terminologies and their editions: SNOMED CT, LOINC, UCUM, and any local code systems.
- Whether the work is a payload, a query, a profile, a server, or an app, and the authorization model.

## Questions to ask first

1. Which FHIR version, and which implementation guides or profiles must the data conform to?
2. Which resources and data are in scope, and who produces and consumes them?
3. Which code systems are required for each coded element?
4. Is this a read or search API, a write API, bulk export, or a document or message exchange?
5. How is access authorized, and who reviews clinical safety and privacy?

## Concepts

### Resources

- Every exchangeable thing is a **resource**, such as Patient, Practitioner, Encounter, Condition, Observation, DiagnosticReport, Procedure, MedicationRequest, AllergyIntolerance, or DocumentReference. Resources share a common structure: an `id`, metadata in `meta`, an optional human-readable narrative, and their own elements.
- Resources are built from reusable **data types**: primitives, `Identifier`, `HumanName`, `Quantity`, `Period`, `Reference`, `Coding`, and `CodeableConcept`.
- FHIR models by composition: use cases are met by combining resources through `Reference`s, not by one large record. The built-in **extension** mechanism covers content that base resources do not.
- Each resource and element has a **maturity** and standards status. Check the status in the spec for the version in use before depending on it.

### Coded data

- A **Coding** is a `system` (the code system URI), a `code`, and an optional `display`. A **CodeableConcept** is one or more codings plus optional text, so one concept can carry the same meaning in several code systems, and the original text can be kept.
- Well-known system URIs: `http://snomed.info/sct` for SNOMED CT, `http://loinc.org` for LOINC, and `http://unitsofmeasure.org` for UCUM units.
- A **binding** ties an element to a value set, with a strength: required, extensible, preferred, or example. A required binding means only codes from the set are allowed.

### RESTful API

- Resources live at `[base]/[type]/[id]`. Interactions: `read`, `vread` (a specific version), `create` (POST), `update` (PUT), `patch`, `delete`, `search`, and `history`. Responses use HTTP status codes, and errors return an `OperationOutcome` resource.
- **Search** uses query parameters, for example `GET [base]/Observation?patient=123&code=http://loinc.org|2345-7`. Modifiers, prefixes for dates and numbers, chained parameters, and `_include` and `_revinclude` bring related resources into one result. A search returns a `Bundle` of type `searchset`, with paging links.
- **Bundles** group resources. Types include `searchset`, `transaction` (all-or-nothing), `batch` (independent entries), `history`, `document`, and `collection`.
- The **capabilities** interaction (`GET [base]/metadata`) returns a CapabilityStatement that declares what a server supports. Check it before assuming an interaction or search parameter works.
- **Operations** are named `$operation` endpoints, such as `$validate`, `$everything`, and the bulk `$export`.
- Content types are `application/fhir+json` and `application/fhir+xml`.

### Profiles and implementation guides

- A **profile** is a `StructureDefinition` that constrains a base resource: narrower cardinality, fixed or bound codes, required extensions, and slicing of repeating elements.
- An **implementation guide** (IG) packages profiles, value sets, examples, and rules for a purpose or region. Examples include national core profiles such as US Core and the international patient summary. Federal rules in the US require support for US Core profiles; other countries publish their own. Check which guide your jurisdiction or program names, and which version of it.
- A resource can claim conformance to profiles in `meta.profile`. Claiming is not the same as passing validation, so validate.

### Terminology services

FHIR defines `CodeSystem`, `ValueSet`, and `ConceptMap` resources and operations on a terminology server:

- `$lookup`: get the details of a code.
- `$validate-code`: check that a code is valid in a code system or value set.
- `$expand`: list the codes in a value set. For SNOMED CT, value sets can be defined with filters or Expression Constraint Language.
- `$translate`: map a code through a `ConceptMap`, for example from SNOMED CT to ICD-10.
- `$subsumes`: test whether one code is a subtype of another.

### Security and apps

**SMART on FHIR** is an authorization layer built on OAuth 2.0 that lets third-party apps launch from, or connect to, an electronic health record and read or write data within granted scopes. Treat scopes and consent as part of the design, not an add-on.

### Versions

- FHIR is released in numbered versions: R4 (4.0.1) is widely deployed and is the version named in many national and federal requirements; R4B is an R4-compatible update; R5 (5.0.0) is a later release. Parts of the specification are normative, and others are still trial use.
- Element names, resource definitions, and profiles differ between versions. Never mix a profile built for one version with a payload for another.
- Check <https://hl7.org/fhir/versions.html> for the current published versions, and your jurisdiction's rules for the required one.

## Example

A coded diagnosis, with the SNOMED CT concept for myocardial infarction (R4 shape; confirm the code in your release):

```json
{
  "resourceType": "Condition",
  "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
  "code": { "coding": [{ "system": "http://snomed.info/sct", "code": "22298006", "display": "Myocardial infarction" }] },
  "subject": { "reference": "Patient/123" }
}
```

A quantitative lab result, with a LOINC code and a UCUM unit:

```json
{
  "resourceType": "Observation",
  "status": "final",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "2345-7", "display": "Glucose [Mass/volume] in Serum or Plasma" }] },
  "subject": { "reference": "Patient/123" },
  "valueQuantity": { "value": 95, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" }
}
```

## Method

1. **Fix the version and the profiles.** Name the FHIR version and any implementation guides, with their versions.
2. **Choose resources.** Map each piece of data to the resource whose definition fits, and read its elements in the spec for your version.
3. **Choose codes.** For each coded element, check the binding, select the code system, and use the right terminology: SNOMED CT for clinical concepts, LOINC for tests and observations, UCUM for units.
4. **Reference, do not duplicate.** Link related resources with references and use Bundles to move them together.
5. **Use extensions sparingly.** Search for an existing standard extension or profile first, and define your own only when none fits.
6. **Design the interactions.** Pick the interactions and search parameters, confirm them in the CapabilityStatement, and handle paging, errors, and versioning.
7. **Validate.** Run the official validator against the profiles, and check codes with a terminology server.
8. **Secure it.** Define scopes, authentication, audit, and consent handling, and involve information governance and the clinical safety officer.
9. **Test with real examples and edge cases.** Use missing data, unknown codes, inactive codes, and large result sets.

## Output format

1. The FHIR version and the profiles or guides applied.
2. The resources and their relationships, or the API design.
3. A sample payload or request, with the code systems stated.
4. Validation results, or how to validate.
5. Assumptions, gaps, and open questions.

## Ground rules

- Do not invent resource names, elements, search parameters, or operations. Check them in the spec for the version in use.
- Never mix FHIR versions or profile versions.
- Do not invent codes. Verify every code against the terminology release in use.
- Keep the original local code and text alongside mapped codes.
- Validate before claiming conformance to a profile.
- Do not put identifiable patient data in examples, logs, or public issue trackers.
- Healthcare data is sensitive. Authorization, audit, and consent are requirements, and clinical safety review is needed where data affects care.

## Self-check before answering

- Did I state the FHIR version and the profiles?
- Does every element I used exist in that version?
- Are code systems, codes, and units correct, and verified?
- Did I check bindings and cardinality?
- Did I cover security and error handling?

## Common pitfalls

- Using R5 element names in an R4 system, or the reverse.
- Treating `display` as the identity of a concept, rather than `system` and `code`.
- Omitting `system` from a Coding, which makes the code ambiguous.
- Putting UCUM units in the wrong element, or writing a unit string that is not valid UCUM.
- Putting test identifiers and clinical concepts in the wrong terminology.
- Copying a profile's claims into `meta.profile` without validating.
- Using a `transaction` Bundle where independent `batch` entries were meant, or the reverse.
- Assuming a server supports a search parameter without reading its CapabilityStatement.
- Inventing extensions where a standard one exists.
- Ignoring paging, so only the first page of a search is read.
- Treating FHIR as a terminology: it carries codes but does not define them.

## Example prompt

> Design a FHIR R4 payload for a patient's active diagnosis of type 2 diabetes and a recent HbA1c result. Use the right code systems and units, state which profiles you assumed, show the search to retrieve both for a patient, and list what must be checked against a terminology server.

## Learn more

- FHIR specification: <https://hl7.org/fhir/>
- FHIR overview: <https://www.hl7.org/fhir/overview.html>
- FHIR versions: <https://hl7.org/fhir/versions.html>
- RESTful API: <https://hl7.org/fhir/http.html>
- FHIR and SNOMED CT usage guide: <https://hl7.org/fhir/snomedct-usage.html>
- SMART App Launch: <https://hl7.org/fhir/smart-app-launch/>
- HL7 International: <https://www.hl7.org/>
- Related skills: [[snomed-clinical-coding]], [[loinc-clinical-coding]], [[unified-code-for-units-of-measure]], [[opcs-clinical-coding]], [[digital-health-guide]], [[data-quality]]
