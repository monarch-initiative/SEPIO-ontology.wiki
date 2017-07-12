![sepio-wiki_020](https://user-images.githubusercontent.com/5184212/28142213-b82236da-6714-11e7-8034-42b1163df4ae.jpg)

**Definition:** An Agent is something that bears some form of responsibility for an activity taking place, for the existence of an entity, or for another agent's activity (from PROV).
   
**Supertypes:** `Entity`

**Subtypes:** `Person`, `Organization', `Software Agent`
  
**Description**:  
Agents typically persons, organization, or software agents who perform tasks, including making Assertions, and generating information used as evidence. SEPIO uses the prov:Agent class to represent this concept.
  
## Scope and Usage
Agents can be directly linked to all material or information entities to which they contribute described in a SEPIO model using properties in the `has_contributor` hierarchy, or Activities in which they participate using the `has_agent` property. Examples of how these properties can be used can be seen in the diagram above. In addition, SEPIO defines a Contribution class that reifies the has_contributor relationship to allow recording of additional context about an Agent's contribution (e.g. the roles played by different Agents in creating an artifact, or an Organization on whose behalf an Agent's contribution was made). For more see here [[1](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution)].


## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _contributed_to_ | Entity | 0..m | An entity whose creation, modification, or assessment an Agent has contributed. |
| _member_of_ | Organization  | 0..m  | An Organization in which the Agent is a member. |

## References
1. https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution

--------------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>
