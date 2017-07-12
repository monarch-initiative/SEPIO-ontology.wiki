![sepio-wiki_022](https://user-images.githubusercontent.com/5184212/28143022-57c8f2c0-6718-11e7-8b1b-fe98e94bd151.jpg)

**Definition:** The part played by a particular Agent in the creation, modification, assessment, or destruction of an artifact.
  
**Supertypes:** `Activity`

**Subtypes:** n/a

**Description**: The scope of a particular Contribution is constrained to include only the actions of a particular Agent toward the creation, modification, or evaluation of an entity. This may span a single period of time, or multiple sessions of work. 

## Scope and Usage
Contribution instances can be used instead of direct links to an Agent, in cases where additional context about the Contribution made by the Agent need to be captured - e.g. to describe when, where, how, and on whose behalf.  

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..1 | The Agent making the Contribution. |
| _date_of_contribution_ | xsd:dateTime | 1..1 | The date the Contribution was made. |
| _realizes_  | Agent Role | 1..m | A role realized in the act of contributing, indicating a specific type of contribution made (e.g. Creator, Validator, Curator). | 
| _performed_on_behalf_of_ | Agent | 0..m | A separate Agent, typically an organization, on whose behalf an Agent makes a Contribution. |

--------------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>
