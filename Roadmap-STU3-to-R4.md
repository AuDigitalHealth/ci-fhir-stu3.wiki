# Roadmap
We are in the process of transitioning to R4 as our primary version of FHIR:
* Baseline and freeze ci-fhir-stu3 
* Transition to R4
* BAU in ci-fhir-r4

## Baseline and freeze ci-fhir-stu3 
Primarily the baseline work in ci-fhir-stu3 is to wrap-up current profiles and implementation guides into a cleaner baseline and then frreze. All new work, such as the forthcoming Discharge Summary work, will be in R4.

Planned scope:
* Alignment of standard draft informative material (Guidance, Conformance, Downloads, etc.) in the following FHIR implementation guides - Shared Health Summary, Event Summary, Personal Health Records, Advance Care Records, and Prescription and Dispense Record Lists.
* Correction of known defects in STU3 profiles:
* Addition of known issues to 

## Transition to R4



## BAU in ci-fhir-r4
We are in the process of transitioning to R4 as our primary version of FHIR. A very early [ci-fhir-r4](https://github.com/AuDigitalHealth/ci-fhir-r4) repository is now available with the beginnings of Event Summary.

## Future work (to be R4)
* Transition the STU3 practitioner authored SML FHIR Implementation Guide into R4
* Broaden the SML FHIR Implementation Guide to support additional usage scenarios including non-practitioner authoring entities
* Support exchange of diagnostic imaging reports in FHIR
* Support exchange of pathology reports in FHIR
* Support exchange of discharge summaries in FHIR
* Supporting a co-authored, shared, living medicines list
* Supporting a co-authored, shared, living allergies lists 