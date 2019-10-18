# Road map - DRAFT
Here is a rough road map of coming features and directions with the CI FHIR development.

## FHIR STU3 Implementation Guides
Work will continue in ci-fhir-stu3 to wrap-up current implementation guides into a cleaner baseline and then frozen. All new work, such as the forthcoming Discharge Summary work, will be in R4.

## FHIR R4
All of the FHIR Implementation Guides in this repository are based on [FHIR Release 3 (STU)](http://hl7.org/fhir/STU3/index.html), however, we are in the process of transitioning to R4 as our primary version of FHIR. A very early [ci-fhir-r4](https://github.com/AuDigitalHealth/ci-fhir-r4) repository is now available with the beginnings of Event Summary.

## Future work (to be R4)
* Transition the STU3 practitioner authored SML FHIR Implementation Guide into R4
* Broaden the SML FHIR Implementation Guide to support additional usage scenarios including non-practitioner authoring entities
* Support exchange of diagnostic imaging reports in FHIR
* Support exchange of pathology reports in FHIR
* Support exchange of discharge summaries in FHIR
* Supporting a co-authored, shared, living medicines list
* Supporting a co-authored, shared, living allergies lists 