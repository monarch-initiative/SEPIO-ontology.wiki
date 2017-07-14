This page defines SEPIO core concepts and presents key attributes used to describe them in SEPIO data models. More in depth description of each concept and their scope and use in SEPIO models can be found in the individual **Core Concept Pages** to the right.

_**To Do: Add concept diagram of full model.**_

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

--------------

## Information Content Entity (ICE)
An Information Content Entity (ICE) is an entity that is about something. ICEs are abstract (non-physical) entities that represent the information encoded in physical artifacts such as photographs, books, or digital storage medium (as opposed to the physical medium itself).

### Attributes 
The attributes below apply generally to any type of ICE, and are inherited by all ICE subtypes defined in SEPIO, including the core concepts of an Assertion, Evidence Line, and Evidence Item.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _description_  | xsd:string | 0..m  | A free-text description of an entity. | 
| _date_ | xsd:dateTime | 1..1 | A date associated with an event in the life-cycle of an entity (from Dublin Core). SEPIO defines sub-properties for specific evnets, e.g. _creation date_, _modification date_.  |
| _is_about_ | Entity | 1..m  | An entity that the ICE is about (describes, denotes, mentions, specifies, etc). |
| _has_contributor_ | Agent | 1..m | An Agent that contributes to the creation, modification, or evaluation of an entity. SEPIO defines sub-properties for these and other specific forms of contribution. |
| _is_output_of_ | Activity | 1..1  | An activity that generated an entity. |
| _is_specified_by_  |  Directive Information Entity |  0..m |  A method (e.g. protocol, recipe, guideline) that specifies how an ICE such as an Assertion or Data Item is generated. |
| _source_  | Information Content Entity | 0..m  | An information resource from which an entity is derived, in whole or in part (from Dublin Core). | 
| _qualified_contribution_ | Contribution | 0..m  | This property reifies the _has_contributor_ relation to allow recording of additional context (e.g. a role played by the Agent making the contribution). It is analogous to a [qualifiedAttribution](https://www.w3.org/TR/prov-o/#qualifiedAttribution) in PROV-O. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Assertion
A statement of purported truth, as made by a particular agent on a particular occasion. Also known as a 'Claim'. Assertions put forth a proposition that the Agent purports to be true. SEPIO describes 'scientific' Assertions in particular, which are the result of some inference or conclusion drawn from a critical evaluation of evidence.

### Attributes
Assertion inherits from Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|_asserted_by_| Agent | 1..1  | The Agent who made the Assertion. If more than one Agent is involved, consider them collectively as a group or organization. |
| _date_asserted_   | xsd:dateTime  | 1..1  |  The date and time on which the Assertion was originally made. |
| _is_specified_by_  |  Assertion Method |  0..m |  The method (e.g. a protocol, guideline, rule set) that specifies how the Assertion was generated by some Agent (e.g. what types of data may be used as evidence, how to weight and combine Evidence Lines to make a final Assertion. |
| _has_evidence_line_  | Evidence Line  | 1..m  | An Evidence Line that is used to evaluate the validity of the Proposition put forth by the Assertion. IAll scientific claims have at least one Evidence Line supporting them. |  
| _assertion_validated_by_   | Agent  | 0..m  | An Agent who validates the quality of an Assertion.  Validation is common practice in many assertion pipelines, e.g. clinical variant interpretation performed by ClinGen or CIViC. |   
| _date_validated_  | xsd:dateTime   | 0..m  | The date and time at which the Assertion is validated as meeting a defined standard of quality or rigor. |   
| _assertion_confidence_level_  | Value Set  |  0..1 | A **qualitative** value assigned to an Assertion that indicates the degree of confidence that the Proposition it puts forth is true. e.g. CIViC 'trust ratings' [[4](https://civic.genome.wustl.edu/help/evidence/trust-ratings)] assign confidence levels based on a 5-star scale. |   
| _assertion_confidence_score_  |  integer or float |  0..1 | A **quantitative** value that is calculated as an indicator of the degree of confidence that the Proposition put forth by an Assertion is true.|   
| _has_evidence_from_source_ | Publication | 0..m  | A shortcut relation used to directly link an Assertion to a resource (e.g. a Publication) that describes evidence used to evaluate its validity. |
|  _asserts_  | Proposition  | 1..1  | The Proposition that is put forth as true by the Assertion. |   

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Evidence Item
An Evidence Item is any Information that is used to evaluate the validity of a Proposition put forth by an Assertion. Evidence Item is a 'defined class' in SEPIO, representing any piece of Information that plays an evidence role.

### Attributes
Evidence Item inherits all attributes of Information Content Entity, and additionally holds an 'Evidence Role'.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Evidence Line
An Evidence Line represents an independent and meaningful argument for or against a particular proposition. 

## Attributes
Evidence Line inherits from Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|_has_evidence_item_ | Evidence Item | 1..m | The individual information entities (Evidence Items) that support the argument the Evidence Line represents. |
|_has_supporting_activity_ | Activity | 0..m  |  Activities (studies, assays, computation, curation) that generated Evidence Items that comprise the Evidence Line |
|_has_supporting_reference_ | Document| 0..m | Citable documents or reports (e.g. journal articles) that describe Evidence Items that comprise the Evidence Line. |
| _evidence_strength_ | Value Set | 0..1  | An quality reflecting how strongly an Evidence Line supports or refutes a Proposition. Different resources often create their own value sets to capture this attribute. e.g. the [2015 ACMG guidelines](http://www.nature.com.liboff.ohsu.edu/gim/journal/v17/n5/abs/gim201530a.html) use the terms 'Very Strong', 'Strong', 'Moderate', and 'Supporting'. 
| _evidence_strength_assessed_by_ | Agent |  0..1  | An Agent who determines the asserted strength of the Evidence Line. |
| _date_evidence_strength_assessed_ | xsd:dateTime |  0..1  | The data and time on which the asserted strength of the Evidence Line was assessed. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Activity
An Activity is a process occurring over time that acts upon or with entities. Activities can generate, modify, evaluate, or destroy entities, including Assertions, Evidence Lines, and Evidence Items.

### Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..m | An Agent or Agents that perform the Activity. |
| _date_of_activity_ | xsd:dateTime | 1..1 | The date the activity was performed. If Activity spanned multiple days, it is common to record the end date, or use date_ended and date_started properties. |
| _has_input_ |  Material Entity or Information Content Entity | 1..m | An entity that is present as input at the beginning of an Activity. |
| _has_output_ | Material Entity or Information Content Entity | 1..m | An entity output from the activity - given scope of SEPIO this will always be an ICE. |
| _has_part_ | Activity | 0..m | A smaller task or process that is part of some larger Activity, e.g. a particular technique, assay or data processing task performed in a Research Study. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Agent
An Agent is something that bears some form of responsibility for an activity taking place, for the existence of an entity, or for another agent's activity. Agents typically persons, organization, or software agents who perform tasks, including making Assertions, and generating information used as evidence.

### Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _contributed_to_ | Entity | 0..m | An entity whose creation, modification, or assessment an Agent has contributed. |
| _member_of_ | Organization  | 0..m  | An Organization in which the Agent is a member. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Contribution
The part played by a particular Agent in the creation, modification, assessment, or destruction of an artifact. The scope of a particular Contribution is constrained to include only the actions of a particular Agent toward the creation, modification, or evaluation of an entity. This may span a single period of time, or multiple sessions of work. 

### Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..1 | The Agent making the Contribution. |
| _date_of_contribution_ | xsd:dateTime | 1..1 | The date the Contribution was made. |
| _realizes_  | Agent Role | 1..m | A role realized in the act of contributing, indicating a specific type of contribution made (e.g. Creator, Validator, Curator). | 
| _performed_on_behalf_of_ | Agent | 0..m | A separate Agent, typically an organization, on whose behalf an Agent makes a Contribution. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

----------------

## Proposition
**Definition:** Propositions are abstract entities representing the sharable meaning expressed in a particular Assertion. 
Propositions express the core fact or meaning that is put forth as true in an Assertion.  They are 'sharable' in that the same Proposition can be expressed in separate Assertions made by different Agents, on different occasions.

### Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _asserted_in_ | Assertion | 1..m | An Assertion that puts forth the Proposition as true. |
| _has_evidence_line_ | Evidence Line | 1..m | An Evidence Line that is used to evaluate the validity of the Proposition. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#information-content-entity-ice) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Concept-Attribute-Tables#proposition) </sub>

-----------------