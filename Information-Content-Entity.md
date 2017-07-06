**Definition:** An `Information Content Entity (ICE)` is an entity that is about something. ICEs are abstract (non-physical) entities that represent the _information encoded in_ physical artifacts such as photographs, books, or digital storage medium (as opposed to the physical pattern or medium itself).
  
**Supertypes:** `Entity` > `Generically Dependent Continuant` 
  
**Subtypes:**  `Assertion`, `Assertion Method`,  `Evidence Line`, `Evidence Item`, `Data Item`,  `Study Finding`, `Journal Article`, `Book`, `Protocol`, `Figure`, `Data Set`, ...
     
**Description**: ICEs are abstract entities that convey information about things in the world. A particular ICE can be encoded simultaneously in many physical or digital mediums and formats. For example, only one instance of the first edition of "War and Peace" exists at the ICE level, representing abstract information this work conveys. But many instances of "War and Peace" exist at the level of their concretization and materialization in specific formats and mediums - e.g. encodings in different languages, that get materialized in manifold printed books or digital devices. More about ICEs as treated by the Basic Formal Ontology (BFO) and Information Artifact Ontology (IAO) can be found [here](http://ontology.buffalo.edu/smith/ppt/IAO/IAO-and-BFO-Oct-2013.pptx).
 
**Examples:** 
- A _**'548.5 mg/dl' data item**_ measuring blood glucose in mutant mice.  
- A _**glucose measurement protocol**_ that describes how the measurement was taken. 
- A _**1.3951e-24 p-value statistic**_ indicating a significant increase relative to wild-type mice.  
- An _**assertion**_ that _"Lpr1 leptin receptor mutations can lead to diabetes"_. 
- A _**journal article**_ that publishes this assertion.
- A _**figure**_ or _**table**_ from this article that present data supporting it.  
- A _**text-mining algorithm**_ that mines the literature to identify and extract the assertion.
- The _**MGI database**_ (Mouse Genome Informatics) that stores the assertion as a structured gene-disease annotation.
  
## Scope and Usage
Most of the core SEPIO concepts are subtypes of Information Content Entity, including Assertions, Evidence Lines, Evidence Items. It is therefore important to understand how ICE instances are identified and distinguished in the act of generating SEPIO-compliant data. More detailed discussion of key ICE subtypes, including their identify criteria and function in SEPIO models, can be found elsewhere in this Wiki.

## ICEs in the SEPIO Model 
Core terms and relationships in the SEPIO model, with ICE subtypes outlined in blue.
![sepio core](https://user-images.githubusercontent.com/5184212/27908727-21cbd07c-6202-11e7-8411-3e2901937e1b.jpg)

## Attributes
Listed below are attributes that apply generally to any type of ICE. These are inherited by all ICE subtypes defined in SEPIO, including the core concepts of an `Assertion`, `Evidence Line`, and `Evidence Item`.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _description_  | xsd:string | 0..m  | <sub> A free-text description of an entity.</sub> | 
| _date_ | xsd:dateTime | 1..1 | <sub> A date associated with an event in the life-cycle of an entity (from Dublin Core)</sub>|
| _is_about_ | Entity | 1..m  |<sub> An entity that the ICE is about (describes, denotes, mentions, specifies, etc). </sub> |
| _has_contributor_ | Agent | 1..m |<sub> An Agent that contributes to the creation, modification, or evaluation of an entity. SEPIO defines sub-properties for these and other specific forms of contribution.</sub> |
| _is_output_of_ | Planned Process | 1..1  |<sub> An activity that generated an entity. </sub>|
| _is_specified_by_  |  Directive Information Entity |  0..m |<sub> A method (e.g. protocol, recipe, guideline) that specifies how an ICE such as an Assertion or Data Item is generated.</sub> |
| _source_  | Information Content Entity | 0..m  |<sub> An information resource from which an entity is derived, in whole or in part (from Dublin Core).</sub> | 
| _qualified_contribution_ | Contribution | 0..m  | <sub> This property reifies the _has_contributor_ relation as a `Contribution` object to allow recording of additional information and context (e.g. a role played by the Agent, or organization on behalf of which the contribution was made). It is analogous to the concept of a [qualifiedAttribution](https://www.w3.org/TR/prov-o/#qualifiedAttribution) in the PROV model.</sub>|
   
<sub> **Jump to:** [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements)</sub>