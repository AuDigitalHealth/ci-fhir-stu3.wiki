Welcome to the ci-fhir-stu3 wiki! This page provides an overview of current work, and provides links to pages on the principles and conventions for artefacts in this repository.

Also, see our [FAQ](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Frequently-Asked-Questions).

# R4 is coming
We are in the process of transitioning to R4 as our primary version of FHIR - see the [roadmap](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Roadmap-STU3-to-R4). A very early [ci-fhir-r4](https://github.com/AuDigitalHealth/ci-fhir-r4) repository is now available with the beginnings of Event Summary.

Work will continue in ci-fhir-stu3 to wrap-up current implementation guides into a cleaner baseline and then frozen. All new work will be in R4.

# Current and ongoing work
## Advance Care Records FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent an Advance Care Planning (ACP) document or an Advance Care Custodian Record (ACDCR).

An ACP document is a copy of a statement of an individual's decisions about their future care, should they become incapable of participating in medical treatment decisions.

An ACDCR is a record of the custodians of an individual's advance care directive.

Working on:
* usage scenarios and implementation guidance to support implementation
* example resources
* FHIRPath for invariants

## Shared Medicines List FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Shared Medicine List (SML). An SML is a practitioner authored list of current and pertinent medicines for a patient, to the best of the author's knowledge. 

The specification was frozen and released for trial use. A priority change has been identified to relax MedicationStatement > dosage cardinality to support requirements for ceased medicine items for PSML. This is in progress via [#76](https://github.com/AuDigitalHealth/ci-fhir-stu3/issues/76).

# Frozen work
## Event Summary FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent an Event Summary (ES). 

An ES is an event summary authored by a nominated provider, that contains key pieces of information about an individual’s health status and is useful to a wide range of providers in assessing individuals and delivering care.

A frozen STU3 draft baseline of Event Summary has been created as a pre-release, found here: [ES-1.0.0-2020FEB](https://github.com/AuDigitalHealth/ci-fhir-stu3/releases/tag/ES-1.0.0-2020FEB). 

## Shared Health Summary FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Shared Health Summary (SHS). 

A SHS is a health summary authored by a nominated provider, that contains key pieces of information about an individual’s health status and is useful to a wide range of providers in assessing individuals and delivering care.

A frozen STU3 draft baseline of Shared Health Summary has been created as a pre-release, found here: [SHS-1.0.0-2020MAR](https://github.com/AuDigitalHealth/ci-fhir-stu3/releases/tag/SHS-1.0.0-2020MAR). 

## Prescription and Dispense Record Lists FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to support exchange of prescription / dispense lists as a supported medicines list:
* exchange of a list of prescriptions
* exchange of a list of dispense records
* exchange of a list of prescriptions and dispense records 

A frozen STU3 draft baseline of Prescription and Dispense Record Lists has been created as a pre-release, found here: [PDL-1.0.0-2020MAR](https://github.com/AuDigitalHealth/ci-fhir-stu3/releases/tag/PDL-1.0.0-2020MAR).

## Personal Health Records FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Person Health Summary (PHS) and a Personal Health Note (PHN).

A PHS is a healthcare summary about the individual's allergies and medications which is recorded by the patient or their authorised representative within the system.

A PHN is narratives about the patient's healthcare information recorded by the patient or their authorised representative within the system. This helps the patient or their authorised representative to keep track of patient health information within the system.

A frozen STU3 draft baseline of Personal Health Records has been created as a pre-release, found here: [PHR-1.0.0-2020APR](https://github.com/AuDigitalHealth/ci-fhir-stu3/releases/tag/PHR-1.0.0-2020APR).

# Principles and Conventions
The pages below outline principles and conventions underpinning the artefacts in this repository:
* [Conventions for repository structures](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-for-repository-structures)
* [Principles and assumptions when modelling](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Principles-and-assumptions-when-modelling)
* [Conventions for StructureDefinitions](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-for-StructureDefinitions)
* [Conventions and principles for example resources](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-and-principles-for-example-resources)



