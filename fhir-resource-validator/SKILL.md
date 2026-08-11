name: fhir-resource-validator description: Use this skill when working with FHIR (Fast Healthcare Interoperability Resources) API payloads — validating resource structure, generating test fixtures, or reviewing code that logs or handles FHIR data. Trigger on requests like "validate this FHIR resource", "generate a test Patient resource", "check this FHIR payload", "is this HIPAA-safe logging", or any mention of FHIR resource types (Patient, Observation, Encounter, MedicationRequest, etc.) in the context of API integration, testing, or code review.

# FHIR Resource Validator Skill

## Purpose

Help validate FHIR resource payloads against core structural requirements, generate safe synthetic test fixtures (never real patient data), and catch common HIPAA-relevant logging mistakes in code that touches FHIR resources.

## Core FHIR structural checks

For any FHIR resource JSON, verify:

1. `resourceType` field is present and matches a valid FHIR resource type (Patient, Observation, Encounter, Condition, MedicationRequest, Practitioner, etc.)
2. `id` field, if present, follows FHIR id format: `[A-Za-z0-9\-\.]{1,64}`
3. Required fields per resource type are present. Common ones to check:
   * `Patient`: should generally have `identifier` or `name`
   * `Observation`: requires `status` and `code`; should have `subject` reference if not a template
   * `Encounter`: requires `status` and `class`
4. References (`reference: "Patient/123"`) point to a syntactically valid `ResourceType/id` format.
5. Coding systems: check that `system` URIs in `Coding` elements are real, recognized systems (e.g. `http://loinc.org`, `http://snomed.info/sct`, `http://hl7.org/fhir/sid/icd-10`) rather than placeholder/made-up URIs.

## Generating synthetic test fixtures

When asked to generate test FHIR data:

* NEVER use real names, MRNs, SSNs, or any data resembling real patients.
* Use obviously fake but structurally valid values: names like "Test Patient", synthetic MRNs with an eyecatcher prefix like `TEST-`, birthdates that are clearly placeholder (e.g. 1990-01-01) unless a specific age/date is needed for the test scenario.
* Always include a comment or field noting the resource is synthetic test data, if the target format allows metadata/comments.

## HIPAA-safe logging review

When reviewing code that logs FHIR resources or related data, flag:

* Logging full resource bodies at INFO/DEBUG level in production code paths — patient identifiers, names, DOB, and clinical data should never hit application logs in plaintext.
* Logging request/response bodies of any endpoint that touches `Patient`, `Observation`, `Condition`, `MedicationRequest`, `AllergyIntolerance`, or similar clinical resource types without redaction.
* Missing redaction utilities — suggest logging only resourceType + id (not full payload) or a redacted summary for audit purposes.
* Error messages that include raw request bodies (common in exception handlers) — these can leak PHI into error tracking tools (Sentry, etc.) if not scrubbed.

## Output format

For validation: list each check as pass/fail with the specific field/path that failed.
For fixture generation: output the JSON fixture plus a one-line note on what test scenario it's meant to cover.
For logging review: use the same finding format as authz-review (Severity / Location / Issue / Risk / Fix) so reviews are consistent across skills.
