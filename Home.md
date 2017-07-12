
## SEPIO Ontology
The **Scientific Evidence and Provenance Information Ontology (SEPIO)** was developed to represent evidence and provenance information about scientific assertions (aka 'claims'), in a way that supports critical evaluation of their validity. **Evidence** is defined as information as used to evaluate the validity of a proposition put forth in an assertion. **Provenance** information describes the complete process history behind an assertion. This includes the history of the assertion itself (e.g. who made it how, and when), but also the history of all information used as evidence to support it (e.g. the agents, activities, and resources were used in generating the evidence).
  
SEPIO provides a flexible and generic model that defines a core set of concepts and relationships that capture how evidence is evaluated in the act of making a scientific assertion. The core model is suited to application in any domain, and can support the integration of data across different data models and systems [1]. SEPIO can easily be extended with domain-specific constructs to support focused applications or use cases. For example, we are developing a extensions to support representation of the detailed evidence and provenance information collected in variant interpretation workflows, implemented in tools being developed by the ClinGen consortium [2, 3, 4]. 

SEPIO is an OWL2 ontology developed according to OBO Foundry Principles, and uses the Basic Formal Ontology (BFO) to provide high-level structure. Where possible, it re-uses terms from orthogonal ontologies including the Evidence and Conclusion Ontology (ECO), the Ontology of Biomedical Investigations (OBI), the Information Artifact Ontology (IAO), and the Provenance Ontology (PROV-O).

-----------

## Core Concepts and Relationships
The central axis of SEPIO defines the relationship between **Assertions**, **Evidence Lines**, and **Evidence Items** (i.e. the individual pieces of information that serve as evidence). Around these concepts, SEPIO builds the core model diagrammed below.  

![sepio-wiki_008](https://user-images.githubusercontent.com/5184212/28051762-3a9f353c-65bb-11e7-93fe-c564e4772756.jpg)

In this model:  
**(1)** **Assertions** are made by particular **Agents** on particular occasions, often following rules specified in some **Assertion Method**.  
**(2)** **Assertions** can be supported or disputed by one or more **Evidence Line**, representing an independent argument relevant to the validity of the proposition it puts forth.  
**(3)** Each **Evidence Line** is comprised of one or more individual pieces of **Information** (which in this role serve as **Evidence Items**).  
**(4)** The provenance of **Evidence Items** is captured through a structured description of the **Activity** that generated it - most typically a **Research Study**. The basic study model shown here is quite simplistic, but more complex models can be used as desired.  
**(5)** **Publications** that describe the evidence are treated differently than actual **Evidence Items** themselves, as they merely point users to where evidence and provenance information can be found.  
**(6)** **Evidence Lines** can be directly linked to a supporting **Activity** or **Publication** by 'shortcut relations' (dashed lines) - bypassing the need to represent specific **Evidence Items**. These relationships can inferred via property chains defined in the SEPIO ontology to enable interoperability of graphs asserting these different patterns (see [5]).  

The semantics and structure of the core SEPIO model directly reflect the implicit cognitive tasks that are performed in the process of making evidence-based assertions: (1) the organization of evidence into separate, meaningful arguments; (2) the evaluation of these arguments individually to determine the direction and strength of support they provide for a particular proposition; and (3) the combined assessment of all relevant arguments to make a final assertion expressing belief (or not) in this proposition. SEPIO's organization of metadata around Evidence Lines is critical to representing these perspectives. This enables assessment of the overall **quantity**, **quality**, **diversity**, and **concordance** of evidence for a particular claim - key features that support computational approaches for evidence and provenance-based evaluation [6].

-----

## Concept Descriptions
**Term:** `Assertion` (aka Claim)  
**Definition:** A statement of purported truth, as made by a particular agent on a particular occasion.  
**Example:** The ENIGMA consortium’s assertion that BRCA1:2685T>A mutation is pathogenic for breast cancer.  
**Comments:** The identity of a particular assertion is dependent upon (1) what it claims to be true  (ie. the 'proposition' it puts forth as being true), (2) the agent asserting it, and (3) the occasion on which the assertion is made. Many agents can make assertions expressing belief in the same proposition  - e.g. ENIGMA’s assertion that that BRCA1:2685T>A is pathogenic for breast cancer is a separate instance from ClinGen's  assertion of the same underlying proposition.  Likewise, a single agent can make more than one assertion of belief in the same proposition on different occasions  - e.g. ENIGMA may make a separate assertion of the same proposition that BRCA1:2685T>A  is pathogenic for breast cancer at a later date, based on additional evidence.   
  
-----
 
**Term:** `Evidence Item` 
**Definition:** A piece of information that is used to establish the validity of an assertion (or more precisely, the truth of the  proposition put forth by the assertion)    
**Example:** Any information artifact can be used as an evidence item, including:    
- primary research data, such as measurement values of wild-type vs mutant protein activity, or values of mutation frequency values in a population.
- statistical calculations derived from primary data, such as a p-value measuring the statistical significance of an observed phenomenon	
- artifacts summarizing research findings such as a published figure or data table. 
- assertions of purported facts as made by experts, such as the claim that loss of BRCA gene function is a causative mechanism for breast cancer (which as a scientific assertion, will have its own trail of evidence)   

**Comments:** Evidence items can be any information interpreted as evidence in evaluating an asserted proposition. Evidence is a role that such information artifacts play, as realized in the act of their interpretation toward evaluating a target assertion.  Any piece of information has the potential to serve as evidence, but only become evidence information when it is used in this way.  
  
-----

**Term:** `Evidence Line`   
**Definition:** Information artifacts that group all evidence that constitutes a single, independent argument relevant to the validity of a target assertion.    
**Example:** All information derived from a single line of investigation is grouped into a single evidence line when they speak to a single argument relevant to other validity of the target assertion. For example, a single evidence line would group primary counts, derived p-values, summary figures,  and asserted conclusions from a study on the frequency of the BRCA1:2685T>A mutation in breast cancer patients vs healthy controls - as all of this information collectively makes a single argument relevant to the truth of a target assesrtion.  
**Comments:**  'Combinatorial evidence': Information derived from separate studies or lines of reasoning may be grouped under a single evidence line in cases where they are dependent on each other to qualify as evidence relevatn to the validity of a target assertion.  For example, a finding that the BRCA1:2685T>A  mutation causes loss of BRCA gene function is evidence for a causative relationship between this mutation and breast cancer only if it is also true that loss of BRCA gene function is an established mechanism for breast cancer. Information relevant to these independent facts would all be grouped under a single evidence line, because only their **combination** represents a meaningful argument for the proposition that BRCA1:2685T>A is pathogenic for breast cancer.  

Evidence lines are defined with respect to a particular target assertion (i.e. an instance of an evidence line is relevant only to one asserted proposition). In this respect, it can be helpful to think of evidence lines as representing the relationship between one or more pieces of evidence information and their target assertion.  
This relationship groups individual evidence information into discrete arguments as described above, and provides meaningful context in which to understand how individual pieces of evidence information was organized and interpreted as evidence by the asserting agent.

Read more about these core concepts and their attributes in the SEPIO model here [7].

-----

## SEPIO Framework
The core ontology described above is the first step toward  the development of a larger SEPIO Framework
of models, ontologies, and tools to support implementation of and computation over SEPIO-compliant data. The framework will have three components:

1. **Data Models:** A generic semantic data model complemented by 'profiles' that extend the core model to support domain and application- specific use cases.
2. **Supporting Ontologies:** A set of modules from orthogonal ontologies providing standardized terms for the consistent and interoperable collection of semantically enriched metadata.
3. **Supporting Tools:** A suite of tools supporting metadata curation, ontology creation, data integration, and evidence-based evaluation of scientific claims.

Plans for developing such a Framework are further described here [8].

## References

1. Real Data Examples pages
2. ClinGen data example page
3. Community Collaborations and Uses page (and/or ACMG paper)
4. ClinGen page
5. Levels/Shortcuts
6. Evidence Concept page
7. Concept-Attribute pages
8. SEPIO Framework page
