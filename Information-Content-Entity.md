**Definition:** An `Information Content Entity (ICE)` is an entity that is about something. ICEs are abstract (non-physical) entities that represent the _information encoded in_ physical artifacts such as photographs, books, or digital storage medium (as opposed to the physical pattern or medium itself).
  
**Supertypes:** `Entity` > `Generically Dependent Continuant` 
  
**Subtypes:**  examples include `Assertion`, `Assertion Method`,  `Evidence Line`, `Evidence Item`, `Data Item`,  `Study Finding`, `Journal Article`, `Book`, `Protocol`, `Figure`, `Data Set`
     
**Description**: ICEs are abstract entities that convey information about things in the real world. A single ICE instance can be encoded simultaneously in many physical or digital mediums and formats. For example, only one instance of the first edition of "War and Peace" exists at the ICE level, representing abstract information this work conveys.  But many instances of "War and Peace" exist at the level of their concretization and materialization in specific formats and mediums - e.g. encodings in different languages, that get materialized in manifold printed books or digital devices. A deeper account of ICEs as treated by the Basic Formal Ontology (BFO) and Information Artifact Ontology (IAO) can be found [here](http://ontology.buffalo.edu/smith/ppt/IAO/IAO-and-BFO-Oct-2013.pptx).
 
**Examples:** 
- A _**'548.5 mg/dl' data item**_ measuring blood glucose in mutant mice.  
- A _**glucose measurement protocol**_ that describes how the measurement was taken. 
- A _**1.3951e-24 p-value statistic**_ indicating a significant difference from wild-type mice.  
- An _**assertion**_ that _"Lpr1 leptin receptor mutations cause increased blood glucose levels"_. 
- A _**journal article**_ that publishes this Assertion.
- A _**figure**_ or _**table**_ from this publication that describe the relevant data.  
- A _**text-mining algorithm**_ that mines the literature to identify and extract this claim.
- The _**MGI database**_ (Mouse Genome Informatics) that stores the claim as a structured gene-phenotype annotation.
  
## Scope and Usage
Most of the core SEPIO concepts are subtypes of Information Content Entity (e.g. Assertions, Evidence Lines, Evidence Items). It is therefore important to understand how ICE instances are identified and distinguished in the practice of creating data. Notably, any type of ICE can serve as evidence that support or refute an Assertion. A more in depth treatment of key ICE subtypes in the SEPIO model can be found in this Wiki.

## ICEs in the SEPIO Model 
Core terms and relationships in the SEPIO model, with ICE subtypes outlined in blue.
![sepio core](https://user-images.githubusercontent.com/5184212/27908727-21cbd07c-6202-11e7-8411-3e2901937e1b.jpg)

## Attributes
Listed below are attributes that apply generally to any type of ICE. These are inherited by all ICE subtypes defined in SEPIO, including the core concepts of an `Assertion`, `Evidence Line`, and `Evidence Item`.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _description_  | xsd:string | 0..m  | A free-text description of an entity. | 
| _date_ | xsd:dateTime | 1..1 | A date associated with an event in the life-cycle of an entity (from Dublin Core)
| _is_about_ | Entity | 1..m  | An entity that the ICE is about (describes, denotes, mentions, specifies, etc). |
| _has_contributor_ | Agent | 1..m | An Agent that contributes to the creation, modification, or evaluation of an entity. SEPIO defines sub-properties for these and other specific forms of contribution.
| _is_output_of_ | Planned Process | 1..1  | An activity that generated an entity. |
| _is_specified_by_  |  Directive Information Entity |  0..m |  A method (e.g. protocol, recipe, guideline) that specifies how an ICE such as an 'Assertion' or 'Data Item' is generated. |
| _source_  | Information Content Entity | 0..m  | An information resource from which an entity is derived (from Dublin Core). |
| _qualified_contribution_ | Contribution | 0..m  |   This property reifies the _has_contributor_ relation as a `Contribution` object to allow additional information about the contribution made by a particular agent (e.g. a role played, or organization on behalf of which the contribution was made). It is analogous to the [prov:qualifiedAttribution] approach. |
   
<sub> **Jump to:** [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements)</sub>