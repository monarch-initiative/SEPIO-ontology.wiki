![sepio core_proposition_004](https://user-images.githubusercontent.com/5184212/27938745-de74644c-6274-11e7-9f58-70b6d4be7e71.jpg)
  
**Definition:** An abstract entity representing the sharable meaning expressed in a particular Assertion. 
  
**Description**: Propositions are sharable statements of purported truth. They are abstract entities that, like numbers, are independent of space and time.  They represent the core fact or meaning that is put forth as true in an Assertion.  They are 'sharable' in that the same Proposition can be expressed in separate Assertions made by different Agents, on different occasions. As truth bearers, Propositions are either true or false. 

**Example:** The single Proposition that _"Lepr leptin receptor inactivation contributes to diabetes"_  
(which can be put forth in separate Assertions made by different Agents)
  
**Supertype(s):** `Entity`

**Subtypes:** `Association`
  
## Scope and Usage
SEPIO supports description of evidence and provenance information at the level of Assertions or Propositions.  Assertion-level models separately describe the provenance of individual Assertions, including the lines of evidence used by each. Many SEPIO implementations are at this level, where there is no need to explicitly represent Propositions. Proposition-level models describe the total evidence that exists across all Assertions that Propositions level - providing views that coalesce all evidence relevant to particular Proposition, across all Assertions that accept or reject its validity. The SEPIO Framework will offer automated support for post-processing Assertion-level data to aggregate evidence information at the Propositions level - so Assertion-level data can be automatically transformed into Proposition level view that presents all relevant supporting or disputing evidence. For more on this topic, see [here].

**TO DO:**
- Describe RDF triples as proposition level entities in linked data graphs - a single triple expresses a relationship that may have been stated separately in many assertions.  
- Describe the OBAN reification vocabulary that is included in the core SEPIO model as a way to reify Proposition-level statements implicit in RDF triples, to allow description of their provenance and evidence.
- Describe OBAN Associations that reify the relationship expressed in an RDF-triple as a Proposition-level entity, which can have one or more distinct provenances)

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _asserted_in_ | Assertion | 1..m | An Assertion that puts forth the Proposition as true. |
| _has_evidence_line_ | Evidence Line | 1..m | An Evidence Line that is used to evaluate the validity of the Proposition. |

------------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements)</sub>

