# SDMX 3.2.0 Public Review

## Overview

A draft version of the SDMX 3.2.0 specifications has been prepared by the TWG. Comments are invited on the changes and improvements proposed.

Please raise all issues and comments in the issues section of this repository

[https://github.com/sdmx-twg/sdmx-3_2_0/issues](https://github.com/sdmx-twg/sdmx-3_2_0/issues)

General questions and requests for help should be e-mailed to the TWG twg@sdmx.org.

**The public review will close on 01 March 2027**


## Location

The Word documents are no longer maintained. All of the specification content, including the technical specifications, is now maintained as Markdown in the respective Git repositories. The draft for review is in the `draft_v3.2` branch of each repository, except the REST API, which is in the `develop` branch.

### Versions

The Information Model and SDMX-ML are versioned 3.2. The other formats and the REST API have their own version numbers, and the versions listed below are aligned with SDMX 3.2.

| Specification | Version | Branch |
| --- | --- | --- |
| Information Model (Sections 1, 2, 5 and 6) | 3.2.0 | `draft_v3.2` |
| SDMX-ML | 3.2.0 | `draft_v3.2` |
| SDMX-JSON | 2.2.0 | `draft_v3.2` |
| SDMX-CSV | 2.2.0 | `draft_v3.2` |
| SDMX-Parquet (**new**) | 1.0.0 | `draft_v3.2` |
| SDMX REST API | 2.3.0 | `develop` |

### Technical Specifications

[Section 1](https://github.com/sdmx-twg/sdmx-im/tree/draft_v3.2/docs/framework) FRAMEWORK FOR SDMX TECHNICAL STANDARDS

[Section 2](https://github.com/sdmx-twg/sdmx-im/tree/draft_v3.2/docs/information_model) INFORMATION MODEL: UML CONCEPTUAL DESIGN

[Section 5](https://github.com/sdmx-twg/sdmx-im/tree/draft_v3.2/docs/logical_interfaces) SDMX REGISTRY SPECIFICATION: LOGICAL FUNCTIONALITY AND LOGICAL INTERFACES

[Section 6](https://github.com/sdmx-twg/sdmx-im/tree/draft_v3.2/docs/technical_notes) TECHNICAL NOTES

The full list of Information Model changes is in the [Change History](https://github.com/sdmx-twg/sdmx-im/blob/draft_v3.2/docs/information_model/0_change_history.md#version-32---release-december-2026).

### Git Repositories - SDMX 3.2.0

[Information Model](https://github.com/sdmx-twg/sdmx-im/tree/draft_v3.2)

[XML Schema (SDMX-ML)](https://github.com/sdmx-twg/sdmx-ml/tree/draft_v3.2)

[JSON Schema (SDMX-JSON)](https://github.com/sdmx-twg/sdmx-json/tree/draft_v3.2)

[SDMX-CSV](https://github.com/sdmx-twg/sdmx-csv/tree/draft_v3.2)

[SDMX-Parquet](https://github.com/sdmx-twg/sdmx-parquet/tree/draft_v3.2)

[REST API](https://github.com/sdmx-twg/sdmx-rest/tree/develop)

The following REST API pull requests are not merged yet, and are included in the review:

- [sdmx-rest#292](https://github.com/sdmx-twg/sdmx-rest/pull/292) Custom Structure Definitions
- [sdmx-rest#299](https://github.com/sdmx-twg/sdmx-rest/pull/299) Clarify the meaning of stubs and completestubs

## SDMX 3.2.0 Major Changes

SDMX 3.2.0 introduces Custom Structures, which let an agency define structure types that do not exist in the SDMX Information Model. It also simplifies the interconnection between VTL and SDMX, and replaces data and metadata registrations with a single model that can point to files or to SDMX REST APIs. A new data format, SDMX-Parquet, is added for data analytics use cases.

The changes to the Information Model apply to all formats. They are listed once below, not once per format. Changes that affect only one format or the REST API are listed separately under [Format Specific Changes](#format-specific-changes).

### Custom Structure Definition and Custom Structure Instance: New Structures

A Custom Structure Definition (CSD) allows an agency to define and maintain structures of a type that does not exist in the SDMX Information Model. The CSD extends the Information Model by naming a new class and declaring the properties that a structure of that class has. A Custom Structure Instance (CSI) provides the values for the properties that the CSD defines. A Custom Structure may also be an Item Scheme.

This lets organisations exchange and maintain structural metadata that is specific to their domain, without waiting for a change to the standard. See [Technical Notes: Custom Structures](https://github.com/sdmx-twg/sdmx-im/blob/draft_v3.2/docs/technical_notes/13_Custom_Structures.md).

### VTL: Interconnection with SDMX simplified and aligned with SDMX 3

- A new Maintainable, the **VTL Execution**, specifies how the data of the input VTL Data Sets of a Transformation Scheme are retrieved (Query Extraction or URL Extraction). It is maintained separately from the Transformation Scheme, so other organisations can execute the same Transformation Scheme on their own data.
- A new **VTL Dataset Mapping** maps a VTL Data Set to a DSD, Dataflow or Provision Agreement, and replaces the VTL Dataflow Mapping.
- All VTL mappings now have a VTL alias and the URN of the mapped SDMX artefact. The Basic mapping is the only mapping method. Referencing SDMX artefacts in VTL statements by URN, or by an abbreviated URN, is deprecated in favour of the mapping aliases.
- The `vtlVersion` is mandatory in the Transformation Scheme, Ruleset Scheme and User Defined Operator Scheme.
- A Ruleset can define a VTL 2.2 viral propagation (`rulesetType` "viral").
- The Transformation Scheme references all the other schemes used by the VTL program.
- **Deprecated:** Name Personalisation Scheme, Custom Type Scheme, VTL Dataflow Mapping, VTL Concept Mapping, the mapping methods and the subspace/superspace classes, and several associations between the VTL schemes.

Rationale: the previous VTL model predated SDMX 3 and was more complex than needed. Names assigned by VTL operators can be changed in the VTL program itself (e.g. with `rename`), and the default VTL/SDMX type conversions, the DSD representation and the VTL `cast` operator cover what the Custom Type Scheme was used for. The conversion of existing definitions is described in [Technical Notes: Conversion of definitions based on deprecated constructs](https://github.com/sdmx-twg/sdmx-im/blob/draft_v3.2/docs/technical_notes/11_Validation_and_Transformation_Language__VTL_.md#conversion-of-definitions-based-on-deprecated-constructs).

### Registrations: Data and Metadata Registration, and Data Sources redesigned

- A Registration groups a collection of Data Registrations and Metadata Registrations.
- A Data Registration references a Provision Agreement, Dataflow or DSD, together with a Data Source. A Metadata Registration references a Metadata Provision Agreement, Metadataflow or MSD, together with a Metadata Source.
- The abstract Data Source and its concrete classes Simple Datasource and Query Datasource are replaced by the concrete classes **Data Source** and **Metadata Source**. Each points to one or more Files, or to one or more SDMX APIs (SDMX REST web services). The `sdmxApiVersion` is expressed as `major.minor` (e.g. `2.1`).

Rationale: in SDMX 3.0 and 3.1 only data could be registered (see the 3.1 review), and Registrations could reference only a Provision Agreement. Metadata can now be registered too, and data or metadata can be registered against the flow or the structure directly.

### Links: replace Annotation URL and Identifiable URI

The Annotation's `url`(s) and the Identifiable Artefact's `uri` are replaced by `links`. This follows the HATEOAS principle and aligns the model with SDMX-JSON, which already supported links, and partially with SDMX-ML.

### Code: Validity Period added

Codes have new `validFrom` and `validTo` properties, so the business validity of a Code can be expressed.

### Versionable Artefact: Validity clarified

The Versionable Artefact properties `validFrom` and `validTo` apply only to artefacts that are not semantically versioned. The exception is `validFrom`, which may be used on any artefact to give the publication date-time.

### Maintainable Artefact: Service URL deprecated

The Maintainable Artefact property `serviceURL` is deprecated.

### Codelist Extension: restricted to the same Codelist type

A Codelist may extend only Codelists of the same type. Extension is not supported for Geo Grid Codelists. Each Codelist type has its own URN class.

### Data Structure Definition: Partial DSD

A new `isPartial` property is added to the Data Structure Definition.

### Data Structure Definition: Multiple Metadata Structure Definitions

A DSD may reference more than one Metadata Structure Definition.

### Organisation Scheme: Semantic Versioning

Organisation Schemes and Provider Schemes can now be semantically versioned. The Agency Scheme is still not versioned and stays fixed to version 1.0.

## Format Specific Changes

### SDMX-Parquet: New format

SDMX-Parquet 1.0 is a new data format based on [Apache Parquet](https://parquet.apache.org/). It is a flat, strongly typed and columnar representation for data analytics. Files can be read directly by tools such as pandas, Polars, R, DuckDB or Apache Spark, without an SDMX library. Version 1.0 covers data messages only. It applies to data defined with SDMX 2.1 or SDMX 3.x structures, and complements SDMX-CSV, which remains the human-readable tabular format. See the [SDMX-Parquet field guide](https://github.com/sdmx-twg/sdmx-parquet/blob/draft_v3.2/data-message/sdmx-parquet-field-guide.md).

### SDMX-ML and SDMX-JSON: Message Sender optional

The message `Sender` is optional. An omitted Sender means the id `ZZZ`.

### SDMX-ML, SDMX-JSON and SDMX-CSV: Delete action wording aligned

The description of the Delete action is aligned across the formats.

### SDMX-ML: Hierarchy with no Codes

A Hierarchy can have zero Hierarchical Codes, so it can be exchanged as a stub.

### SDMX-JSON: New Registry message

A new SDMX-JSON registry message supports data registrations (media type `application/vnd.sdmx.registry+json`). Before this change, registrations could only be exchanged in SDMX-ML.

### SDMX-JSON: Other changes

- The metadata message accepts legacy versions (e.g. `1.0`) as well as semantic versions, as the structure message and SDMX-ML already did.
- The field guides are clarified on these points: main language references and language conversion, multi-valued components (always arrays), annotation value versus text, and `keyPosition` with the order of dimension indexes.

### SDMX-CSV: Dataset validity columns

New `VALID_FROM` and `VALID_TO` columns give the validity time span of a row's dataset. They are required when data is retrieved with `includeHistory`, as without them the result cannot be fully interpreted.

### REST API

- Custom Structure Definitions and Custom Structure Instances can be queried.
- The meaning of `stubs` and `completestubs` is clarified.
- SDMX-Parquet is added as a data format for SDMX 3.x.
- The SDMX-JSON media type is added for registration queries.
- Schema queries support business validity.
- The use of status codes is clarified, mainly when something is not available (`204`, `404` or `501`).
- The documentation is clarified on two points: the status of keyset constraints in schema queries, and `references` in availability queries.
