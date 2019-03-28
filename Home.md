Welcome to the ci-fhir-stu3 wiki! This page provides a description of the principles and conventions our artefacts. 

This page is a work in progress.

# StructureDefinitions
## Version convention
All StructureDefinitions incl ImplementationGuide will be consistently versioned in accordance with the [Semantic Versioning Specification](https://semver.org/).

Version number shall be a three digit number in the format X.Y.Z, where X, Y and Z are non-negative integers and MUST NOT contain leading zeroes. 

X is the major version number, Y is the minor version number, and Z is the patch number. 
Each element must increment by an integer, i.e. add by one from their pre-increment state.

Example showing two sequential increments of the minor version number element: 1.9.0, 1.10.0, 1.11.0.

When a version content is released as Approved, it cannot be modified without incrementing the version number. Any modification must be released as a new version.

### Major version increment
Major version increments every time an incompatible, breaking change is made. Every time the major version changes, minor and patch version must reset to 0. A breaking change is one where some possible instances that conform to the old specification do not conform to the new specification. Examples of major version changes are: 

* tightening a constraint on a data component, 
* adding a new constraint on a data component, 
* adding a mandatory data component,
* removing values from a value set.
Note that a new use case for a profile will require a new identity (new canonical URL).

### Minor version increment
Minor version increments every time a backwards compatible, non-breaking change is made. Minor version resets to 0 every time the major version changes. A non-breaking change is one where every possible instance that conforms to the old specification also conforms to the new specification. Examples of minor version changes are: 

* relaxing a constraint on a data component,
* adding an optional data component,
* clarifying a definition.

### Patch version increment
Patch version increments every time a backwards compatible, non-computable change is made. Patch number resets to 0 every time the minor or major version changes. An example of a patch version change is fixing typos. 

All new StructureDefinitions in development shall have the major version one (1.y.z). New artefacts will start with the version number 1.0.0. This initial version number will remain the version until publication when the status is changed to 'active' and experimental is changed 'false'.

# Example resources
## Principles
* An example SHALL conform to the profile it is an example of... the below conventions are in addition to profile requirements
* An example SHALL be valid FHIR
* Examples SHOULD be semantically internally consistent as much as is possible
* A profile / implementation guide SHOULD have greater than five examples
* A set of examples for a profile / implementation guide SHOULD demonstrate multiple scenarios e.g. a composition with some empty sections and a composition without empty sections (assuming thats clinically reasonable) 
* A profile / implementation guide SHOULD have a mix of referencing (as long as it does not conflict with the profiles) e.g. bundle (mix of contained vs fullUrls), standalone, contained, use of logical ids as references, references on the 'server' i.e. the implementation guide
* A profile / implementation guide SHOULD demonstrate a range of supplied data e.g. detailed structure, little structure, coded vs text etc.

## Conventions for example files
The hyperlink for a document or list type should be in the convention <profile title> example <no.> (<type of referencing>), the no. only changes if the clinical content is different so there could be multiple instances of a no. 3 if there are different types of referencing displayed such as contained or bundle or reference by absolute uri. The numbers in <no.> will be used to match examples between the FHIR IG and CDA-IG so they have some significance.

Examples of hyperlink text:
* Shared Health Summary example 1 (Bundle)
* Shared Health Summary example 1 (Contained)
* Shared Health Summary example 1 (References using logical ids)
* Shared Health Summary example 1 (References using fullURLs)
* Medicines List example 1 (Bundle)


|Element | Include | Conventions|
|--------|--------|----------|
|[id](http://hl7.org/fhir/STU3/resource-definitions.html#Resource.id)|**Y**|Should be a real world id for a FHIR resource instance (NOT an id with the word 'example' in it). Mix up the conventions a bit, e.g. uuids, oids, meaningful unique phrases such as in the NCTS value set ids or our profiles. The id should meet FHIR guidelines on resource ids.|
|[meta](http://hl7.org/fhir/STU3/resource-definitions.html#Resource.meta)|**Y**|Always include unless there is a strong usage scenario reason to not include, or the resource is contained and there is no profile requirement to include.|
|[meta.versionId](http://hl7.org/fhir/STU3/resource-definitions.html#Meta.versionId)|**S**|Sometimes include, mix it up a bit from: a datetime, an integer, a uuid, an oid.|
|[meta.lastUpdated](http://hl7.org/fhir/STU3/resource-definitions.html#Meta.lastUpdated)|**S**|Sometimes include, has to be an instant and there are no other conventions.|
|[meta.profile](http://hl7.org/fhir/STU3/resource-definitions.html#Meta.profile)|**S**|Sometimes include if the resource doesn't have a profile it is required to conform to that governs this element - always conform to the profile.|
|[meta.security](http://hl7.org/fhir/STU3/resource-definitions.html#Meta.security)|**N**|Do not include.|
|[meta.tag](http://hl7.org/fhir/STU3/resource-definitions.html#Meta.tag)|**N**|Do not include.|
|[implicitRules](http://hl7.org/fhir/STU3/resource-definitions.html#Resource.implicitRules)|**N**|Do not include.|
|[language](http://hl7.org/fhir/STU3/resource-definitions.html#Resource.language)|**S**|Sometimes include if the resource doesn't have a profile it is required to conform to that governs this element - always conform to the profile.|
|[text](http://hl7.org/fhir/STU3/domainresource-definitions.html#DomainResource.text)|**S**|Almost always include, unless the resource is contained (contained resources aren't allowed to include text). This should most often be handcrafted but occasionally be generated.|
|identifier|**S**|here a resource, e.g. Observation or Composition, has an identifier element this should often, but not always, be populated. Mix up the conventions a bit including national or local identifiers and uuids vs oids vs meaningful unique phrases etc.|
status|**Y**|Where a resource, e.g. MedicationStatement, has a status element this should always be populated even if the profile or resource do not mandate it.|

legend for Include column:

**Y** - always include

**F** - include in final form of the artefact when published for use

**N** - never include