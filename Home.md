Welcome to the ci-fhir-stu3 wiki! This page provides an overview of current work, and provides links to pages on the principles and conventions for artefacts in this repository.

# Notice - R4 is coming
We are in the process of transitioning to R4 as our primary version of FHIR - see the [roadmap] (https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Roadmap-STU3-to-R4). A very early [ci-fhir-r4](https://github.com/AuDigitalHealth/ci-fhir-r4) repository is now available with the beginnings of Event Summary.

Work will continue in ci-fhir-stu3 to wrap-up current implementation guides into a cleaner baseline and then frozen. All new work, such as the forthcoming Discharge Summary work, will be in R4.

# Current and ongoing work
## Shared Medicines List FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Shared Medicine List (SML). 

An SML is a practitioner authored list of current and pertinent medicines for a patient, to the best of the author's knowledge. 

The specification is in development to support the Pharmacist Shared Medicines List (PSML) work.

Working on:
* assurance and testing of the specification for the PSML work
* mappings into HL7 CDA R2 to support a FHIR-driven CDA implementation guide for a Shared Medicines List

## Shared Health Summary FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Shared Health Summary (SHS). 

A SHS is a health summary authored by a nominated provider, that contains key pieces of information about an individual’s health status and is useful to a wide range of providers in assessing individuals and delivering care.

Working on:
* usage scenarios and implementation guidance to support implementation
* example resources
* FHIRPath for invariants
* mappings into HL7 CDA R2 to support a FHIR-driven CDA implementation guide

## Event Summary FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent an Event Summary (ES). 

An ES is an event summary authored by a nominated provider, that contains key pieces of information about an individual’s health status and is useful to a wide range of providers in assessing individuals and delivering care.

Working on:
* usage scenarios and implementation guidance to support implementation
* FHIRPath for invariants
* mappings into HL7 CDA R2 to support a FHIR-driven CDA implementation guide

## Personal Health Records FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent a Person Health Summary (PHS) and a Personal Health Note (PHN).

A PHS is a healthcare summary about the individual's allergies and medications which is recorded by the patient or their authorised representative within the system.

A PHN is narratives about the patient's healthcare information recorded by the patient or their authorised representative within the system. This helps the patient or their authorised representative to keep track of patient health information within the system.

Working on:
* usage scenarios and implementation guidance to support implementation
* FHIRPath for invariants
* mappings into HL7 CDA R2 to support a FHIR-driven CDA implementation guide


## Advance Care Records FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to represent an Advance Care Planning (ACP) document or an Advance Care Custodian Record (ACDCR).

An ACP document is a copy of a statement of an individual's decisions about their future care, should they become incapable of participating in medical treatment decisions.

An ACDCR is a record of the custodians of an individual's advance care directive.

Working on:
* usage scenarios and implementation guidance to support implementation
* example resources
* FHIRPath for invariants

## Prescription and Dispense Record Lists FHIR IG
Australian realm implementation guide of the HL7TM FHIR® specification to support exchange of prescription / dispense lists as a supported medicines list:
* exchange of a list of prescriptions
* exchange of a list of dispense records
* exchange of a list of prescriptions and dispense records 

Working on:
* profile for provenance, composition wrappers (if desired)
* usage scenarios and implementation guidance to support implementation
* FHIRPath for invariants
* mappings into HL7 CDA R2 to support a FHIR-driven CDA implementation guide

# Future work (to be R4)
* Support exchange of diagnostic imaging reports in FHIR
* Support exchange of pathology reports in FHIR
* Support exchange of discharge summaries in FHIR
* Supporting a co-authored, shared, living medicines list
* Supporting a co-authored, shared, living allergies lists 

# Principles and Conventions
The pages below outline principles and conventions underpinning the artefacts in this repository:
* [Conventions for repository structures](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-for-repository-structures)
* [Principles and assumptions when modelling](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Principles-and-assumptions-when-modelling)
* [Conventions for StructureDefinitions](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-for-StructureDefinitions)
* [Conventions and principles for example resources](https://github.com/AuDigitalHealth/ci-fhir-stu3/wiki/Conventions-and-principles-for-example-resources)



