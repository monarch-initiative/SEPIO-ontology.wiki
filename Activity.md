
![sepio-wiki_018](https://user-images.githubusercontent.com/5184212/28140626-eed8a936-670d-11e7-8fcc-41dae1e4fb44.jpg)

**Definition:** An Activity is a process occurring over time that acts upon or with entities. Activities can generate, modify, evaluate, or destroy entities, including Assertions, Evidence Lines, and Evidence Items.
  
**Supertypes:** `Occurrent` > `Process`

**Subtypes:**  `Research Study`, `Assay`, `Curation`, `Contribution`, . . . 

**Description**:
SEPIO uses the prov:Activity class to represent this concept, which it classifies as a subtype of the BFO:0000015 'process' class. At the position indicated in the diagram above, the Activity is typically a Research Study or some experiment or assay performed in the context of a study, which generates information used as evidence.

**Examples:** 
- A Research Study performed in the Smith lab to characterize glucose levels Lepr knockout vs wild-type mice. 
- A serum glucose Assay performed as part of this larger Research Study.
- The Curation of data from various variant frequency databases to procure Evidence Items relevant for evaluating the pathogenicity of a particular genetic variant. 

## Scope and Usage
In the interest of more concise modeling, SEPIO avoids representation of Activities as possible - focusing instead on the artifacts they generate, and describing their provenance directly (i.e. who generated them, how, and when). 
This approach is sufficient for describing Assertions and Evidence Lines - but an exception is made in the case of Activities that create Evidence Items. Here, the information artifacts that fundamentally underlie evidence-based Assertions have diverse and complex provenance that is best modeled around the research processes that create, transform, and curate them.  This provenance is critical for assessing the utility and credibility of the Assertions they support. 
  
The challenge here is that these activities can be described from various perspectives, at different levels of granularity, and numerous standards exist in this space (e.g. OBI, KEfED, EMM, WRO). At present SEPIO provides a lightweight model for describing key aspects of research studies and curation tasks, to provide key experimental provenance metadata for Evidence Items. While users are free to enhance this with other models to meet their specific needs, we do advocate use of a core set of vocabularies to describe domain concepts and value sets, drawn from existing community standards (e.g. OBI, IAO, STATO, and ECO), to meet minimal interoperability requirements.

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..m | An Agent or Agents that perform the Activity. |
| _date_of_activity_ | xsd:dateTime | 1..1 | The date the activity was performed. If Activity spanned multiple days, it is common to record the end date, or use date_ended and date_started properties. |
| _has_input_ |  Material Entity or Information Content Entity | 1..m | An entity that is present as input at the beginning of an Activity. |
| _has_output_ | Material Entity or Information Content Entity | 1..m | An entity output from the activity - given scope of SEPIO this will always be an ICE. |
| _has_part_ | Activity | 0..m | A smaller task or process that is part of some larger Activity, e.g. a particular technique, assay or data processing task performed in a Research Study. |

------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>