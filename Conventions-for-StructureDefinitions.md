This page describes conventions and principles for example resources in this repository.

# Version convention
All StructureDefinitions incl ImplementationGuide will be consistently versioned in accordance with the [Semantic Versioning Specification](https://semver.org/).

Version number shall be a three digit number in the format X.Y.Z, where X, Y and Z are non-negative integers and MUST NOT contain leading zeroes. 

X is the major version number, Y is the minor version number, and Z is the patch number. 
Each element must increment by an integer, i.e. add by one from their pre-increment state.

Example showing two sequential increments of the minor version number element: 1.9.0, 1.10.0, 1.11.0.

When a version content is released as Approved, it cannot be modified without incrementing the version number. Any modification must be released as a new version.

## Major version increment
Major version increments every time an incompatible, breaking change is made. Every time the major version changes, minor and patch version must reset to 0. A breaking change is one where some possible instances that conform to the old specification do not conform to the new specification. Examples of major version changes are: 

* tightening a constraint on a data component, 
* adding a new constraint on a data component, 
* adding a mandatory data component,
* removing values from a value set.
Note that a new use case for a profile will require a new identity (new canonical URL).

## Minor version increment
Minor version increments every time a backwards compatible, non-breaking change is made. Minor version resets to 0 every time the major version changes. A non-breaking change is one where every possible instance that conforms to the old specification also conforms to the new specification. Examples of minor version changes are: 

* relaxing a constraint on a data component,
* adding an optional data component,
* clarifying a definition.

## Patch version increment
Patch version increments every time a backwards compatible, non-computable change is made. Patch number resets to 0 every time the minor or major version changes. An example of a patch version change is fixing typos. 

All new StructureDefinitions in development shall have the major version one (1.y.z). New artefacts will start with the version number 1.0.0. This initial version number will remain the version until publication when the status is changed to 'active' and experimental is changed 'false'.

## Version numbers - where to include?
1. version number SHALL be included in .version; for example, StructureDefinition.version. Only the major version integer will be part of the canonical URL for a profile via the id.
2. version number SHALL NOT be included in .meta.versionId. This would be used if, for example, storing a StructureDefinition on a server, with a meta element version and a version specific URL to reference a particular version. 

# id convention
In the format: ```<resourcename>-<usecase>-<major version>```, or ```<resourcename>-<usecase>-<usecase>-<major version>```.

The id is all lower case with no white spaces and ends on the major version integer.

The id does not include a prefix or a publisher abbreviation "-dh" with the exception of base profiles which shall have "-dh-base", ```<usecase>``` will be decided on a case by case base, it does not have to be a full word and can include meaningful abbreviations.

Some examples of canonical URLS for profiles in this repository:
```
http://ns.electronichealth.net.au/ci/fhir/3.0/StructureDefinition/patient-ihi-1
http://ns.electronichealth.net.au/ci/fhir/3.0/StructureDefinition/device-dh-base-1
http://ns.electronichealth.net.au/ci/fhir/StructureDefinition/composition-air-1
http://ns.electronichealth.net.au/ci/fhir/4.0/StructureDefinition/composition-referral-p2p-4
http://ns.electronichealth.net.au/ci/fhir/StructureDefinition/composition-referral-vichealth-1
http://ns.electronichealth.net.au/ci/fhir/3.0/StructureDefinition/implementationguide-referral-1
http://ns.electronichealth.net.au/ci/fhir/3.0/StructureDefinition/implementationguide-shs-1
http://ns.electronichealth.net.au/ci/fhir/3.0/StructureDefinition/implementationguide-personalhealthrecords-1
```

_Note the id convention for extensions also follows the above pattern and is further refined to clearly identify an extension and it's context._

id is in the following format: ```extension-<context (resource/datatype)>-<purpose>```, or  ```extension-<something meaningful>```

Some examples of canonical URLS for extensions in this repository:
```
http://ns.electronichealth.net.au/ci/fhir/StructureDefinition/extension-immunization-cancellationperiod
http://ns.electronichealth.net.au/ci/fhir/StructureDefinition/extension-dateinitialregistration
```