![sepio core_proposition_003](https://user-images.githubusercontent.com/5184212/27935202-6b97978e-625e-11e7-98e3-76d5e209b3b1.jpg)

![sepio core_proposition_002](https://user-images.githubusercontent.com/5184212/27935087-bfa37dee-625d-11e7-9ef9-6996d9e2abda.jpg)

**Definition:** An abstract entity representing the sharable meaning expressed in a particular Assertion.
  
**Supertype(s):** `Entity`

**Subtypes:** `Association` 

**Description**: Propositions are sharable statements of purported truth. They are abstract entities that, like numbers, are independent of space and time.  They represent the core fact or meaning that is put forth as true in an Assertion.  They are 'sharable' in that the same Proposition can be expressed in separate Assertions made by different Agents, on different occasions. As truth bearers, Propositions are either true or false. 

**Example:** The single Proposition that _"Lepr leptin receptor inactivation contributes to diabetes"_  
(which can be put forth in separate Assertions made by different Agents)
  
## Scope and Usage
Typically,  primary data collection occurs at the level of Assertions - i.e. separately collect metadata about the evidence for individual Assertions, even where there may be many Assertions that put forth the same Proposition. The SEPIO Framework will offer automated support for post-processing Assertion-level data to aggregate evidence information at the Propositions level - providing views that coalesce all evidence relevant to particular Proposition, across all Assertions that accept or reject its validity. For more, see [here].

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _asserted_in_ | Assertion | 1..m | An Assertion that puts forth the Proposition as true. |
| _has_evidence_line_ | Evidence Line | 1..m | An Evidence Line that is used to evaluate the validity of the Proposition. |

------------------

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements)</sub>

