<img src="https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/SEPIO_Contributions.png" width="624">

**Definition:** The actions taken by a particular Agent in the creation, modification, assessment, or deprecation of an artifact.
  
**Supertypes:** `Activity`

**Description:** 
The 'Qualified Contribution' model uses separate Contribution instances to organize information about the specific contributions a given Agent made to an artifact, including when, where, how, and on whose behalf they were performed. The scope of a given 'contribution' instance includes only the actions of a single agent in contributing to a particular artifact - which may be performed in one continuous effort, or multiple discrete sessions of work.  This agent can be a single individual, or an organization of multiple individuals acting together to make the contribution. 

## Information Model

| Attribute | Value | Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..1 | The Agent making the Contribution. |
| _activity_date_ | xsd:dateTime | 1..1 | The date the Contribution was made. |
| _activity_location_ | string | 1..m | A description of the location or locations where the contribution was made |
| _realizes_  | Agent Role | 1..m | A role indicating a specific type of contribution made by the agent (e.g. Creator, Validator, Curator). | 
| _is_specified_by_ | Method | 0..m | A Method that describes how all or part of the contribution was performed |
| _agent_for_ | Agent | 0..m | A separate Agent, typically an organization, on whose behalf an Agent makes a Contribution. |


## Implementation Guidance 
- Qualified Contributions can be used instead of direct 'has contributor' links between an artifact and an Agent, in cases where additional context about the Contribution made by the Agent needs to be captured - e.g. to when, where, how, and on whose behalf. 
- In cases where multiple roles played by an Agent need to be recorded, these can be listed together in the same Contribution instance, or split into separate Contribution instances if it is important to capture the separate time or location where each role was realized. 
--------------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>
