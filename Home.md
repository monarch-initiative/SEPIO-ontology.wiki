`DEVELOPER NOTE: Wiki pages are currently being refactored and replaced by updated content. New pages can be found in the 'Updated Pages' section of the Table of Contents to the right. Older pages can be found under 'Obsolete Pages', but may contain outdated information.`

-------

Scientific assertions are statements made by a particular agent on a particular occasion, based on the evaluation of evidence. Across scientific domains, assertions are generated in a variety of ways and called by a variety of names, including "[annotations](http://amigo.geneontology.org/amigo/search/annotation?q=vegfa)" (e.g. Gene Ontology annotations asserting that a gene has a particular function), "[associations](http://www.phenoscanner.medschl.cam.ac.uk/phenoscanner)" (e.g. genotype-to-phenotype (G2P) associations asserting that a genotype causes a particular phenotype), and "[interpretations](https://civicdb.org/home)" (e.g. clinical variant interpretations asserting that a particular variant predicts a particular clinical outcome). What these all have in common as scientific assertions is that they *draw conclusions* about the world that are based on the *interpretation of information as evidence*.

A given assertion is only as strong as the evidence and provenance that supports it. **Evidence** for an assertion includes any information that is used to evaluate the validity of the proposition it puts forth. **Provenance** information describes the process history behind the assertion, including how and by whom it was made, and how the information used as evidence was generated. An ability to evaluate the accumulated evidence and provenance behind an assertion is critical to the evolution and application of scientific knowledge - as it is on this foundation that an assertion may be accepted as fact and acted upon in research and clinical settings.

## The SEPIO Framework
The **Scientific Evidence and Provenance Information Ontology** (**SEPIO**) was developed to support rich, computable representations of the evidence and provenance behind scientific assertions. The core ontology defines a generic model that can be applied in any domain and extended with domain-specific features. The ontological model is the foundation of a larger framework that provides mechanisms for creating custom ontology-based schema for specific applications that leverage modern semantic web standards. This framework is comprised of four main components:

1. **[SEPIO Core Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology)**: a computable, 'open-world' model encoded in the OWL description logic language.
2. **[SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model)**: provides an informal specification for how terms and design patterns defined in the ontology can be applied as a 'closed-world' model for structuring data.
3. **[SEPIO Profiles](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles)**: customizations of the core ontology and information model that can be extended with domain-specific content to support a particular use case, and implemented in a formal schema language (e.g. JSON schema, ShEx).
4. **[SEPIO Value Sets](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Value-Sets)**: re-usable collections of terms that can be bound to attributes in a particular Profile to constrain data entry.

Rooting of SEPIO data models in ontologies enables generation of ‘semantically-enhanced’ data, where knowledge encoded in supporting ontologies can add value by making the data better interpretable by humans and machines. Practical benefits include enhanced search and data exploration, improved integration with external datasets, and support for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches.
  
More information on the components of the SEPIO Framework can be found [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework).

## The SEPIO Model
The SEPIO model describes how information is interpreted as evidence in support of an assertion, and how this information is initially generated, accessed, and curated for use as evidence. It is built around a central, repeatable axis that defines the relationship between an **Assertion**, **Evidence Lines**, and **Evidence Items** - which are decorated by additional elements that capture their provenance. (**Figure 1**).

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/OntologyCore.png)
_**Figure 1: Core high-level concepts and relationships in the SEPIO model.** Three informational entities comprise the central axis (blue). The **"Evidence Item"** term in guillemots (<<>>) indicates that any Information Content Entity contributing to an Evidence Line is **inferred** to be an instance of a SEPIO 'Evidence Item'._

* **Assertions** are evidence-based statements of purported truth, as made by a particular agent on particular occasion _(e.g. Counsyl Genetics' 2015 assertion that the BRCA2:c.8023A>G variant is pathogenic for Breast Cancer)_.
* **Evidence Lines** are independent, meaningful arguments relevant to the validity of a target assertion _(e.g. the argument made for the BRCA2:c.8023A>G variant's pathogenicity by its absence in healthy populations)_. Representing this 'argument' separately from the individual pieces of evidence information that contribute to it is an important feature of the SEPIO model, and discussed in detail [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Lines).
* **Evidence Items** are the individual informational artifacts that are interpreted to build the arguments represented by Evidence Lines _(e.g. the raw count and calculated population frequency data items about the BRCA2:c.8023A>G variant)_.  Evidence Items can be primary data, statistical calculations derived from primary data, tables or figures depicting these data, statements summarizing the results of a particular study, or other assertions describing prior evidence-based conclusions.  

These central **Assertion**, **Evidence Line,** and **Evidence Item** entities are further described by elements that capture their provenance - who contributed to them, when, and how. 

* **Agents** are the persons, organizations, or computational tools that conceive of and create Assertions, Evidence Lines, and information used as Evidence Items.
* **Methods** are directive specifications that guide Agents in the creation of these artifacts.
* **Activities** include the research and curation processes that generate data, and the reasoning and evaluation tasks that apply it as evidence to make an Assertion.
* **Documents** are physical or digital artifacts made to capture and share information, including narrative publications and reports, or structured records in a database.

Collectively these entities and relationships can be used to build models that describe the reasoning tasks performed by agents evaluating evidence to make an assertion, the curation tasks involved in accessing and preparing data for use as evidence, and the experimental processes that generated the data in the first place. 

The best way to understand the SEPIO model is to explore the data examples provided in the Wiki - starting with the [GO Annotation example](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example). Detailed descriptions of each core entity type defined in the ontology can be found in the [SEPIO Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology) and [Core Concepts](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Core-Concepts) pages. Finally, this [SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model) diagram shows all attributes and relationships possible to capture for each entity types when implementing SEPIO-based data models.


## Building Complex Evidence Structures using SEPIO
The SEPIO Framework is designed to support incremental expressivity, where simple or complex data structures can be built from the core SEPIO types and relationships to capture the level of detail desired for a particular dataset or application. This flexibility is supported both by inherent features of the core SEPIO Model, and extension mechanisms used to create SEPIO Profiles. 

The **SEPIO Model** itself, while simple at its core, lends itself to creating rich evidence structures through the potential for both **'horizontal'** and **'vertical'** expansion when the data is rich enough to push it in these directions (Figure 2). **Horizontal expansion** is enabled by the one-to-many cardinalities of entities comprising the central axis, and ability to separately describe the provenance of each of these entities. Such features allow for expansion of the SEPIO model 'outward' to capture arbitrarily many distinct Evidence Lines for a given Assertion, and Evidence Items supporting each Evidence Line. **Vertical expansion** is enabled by the fact that Evidence Items can in some cases be prior Assertions with their own trails of evidence and provenance.  In such cases, an additional instantiation of the central axis can be created below the first to capture this information. This creates the potential for arbitrarily deep expansion of the model that can trace evidence and provenance through multiple levels of prior Assertions and their supporting evidence. 

In addition to this potential for *expansion*, 'shortcut relations' provided by SEPIO enable *contraction* of the model to support simpler structures in cases there minimal evidence and provenance metadata is provided. These relations can 'bybpass' intervening nodes to directly link objects that are connected by more than one relationship in a fully normalized model - allowing for more concise modeling that captures only the information pertinent for a given application. The [GO Annotation](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example) example referenced above applies several shortcut relations, and also exemplifies both horizontal expansion and vertical expansion - as its core Assertion is supported by multiple Evidence Lines, and `EvidenceLine004` is a prior assertion with its own Evidence Lines and Items.
  
![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/SEPIO-Core-Expansion.png)
_**Figure 2: Building complex structures using the core SEPIO model.** The simple core axis can be expanded 'horizontally', given the potential for an Assertion to have multiple Evidence Lines and Evidence Lines to have multiple Evidence Items. The model can also expand 'vertically', given the potential for an Evidence Item to be a prior Assertion with its own evidence and provenance._
  
**SEPIO Profiles** build on the inherent capacity of the core model to support flexible evidence structures, by providing mechanisms for domain-specific complexity to be built into the model. Here, developers can define a profile that includes only the elements of the maximal information model relevant for their application, extend these elements with domain-specific specializations of core SEPIO concepts, and define custom value sets to bind to 'codeable' attributes in the model. SEPIO provides standard mechanisms for implementing and documenting domain-specific customizations to encourage re-use of profiles with in a domain, and facilitate maximal interoperability between them. In this way, profile implementations can define simple or sophisticated models match the nuance and complexity in their data, and leverage existing standards used in their domain.

The ClinGen-ACMG Profile described [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile) provides an example that extends SEPIO to support modeling in the domain of ACMG-guided Variant Pathogenicity Interpretations. Further information about how to create SEPIO Profiles can be found [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles).
 
## Evidence Lines
In SEPIO-based models, Evidence Lines are organizing links between an Assertion and Evidence Items, wherein evidence items that contribute to the same independent argument for some target assertion are grouped under a single evidence line.  SEPIO's organization of evidence information into Evidence Lines is critical, as its allows us to capture exactly how this information is interpreted and applied in making an Assertion:

1. They organize evidence items according to arguments to which they contribute - grouping the individual pieces of information that are collectively interpreted to make one argument for a target assertion.
2. They allow us to capture the direction and strength of evidence provided for a particular assertion (which are attributes of the evidentiary relationship between the Evidence Items and the target Assertion, not attributes of the Evidence Items themselves).
3. They allow us to capture provenance of the evidence interpretation process - who, when, and how an agent used information as evidence (e.g. if a particular set of rules such as the ACMG Guidelines was followed in this process).

The level of organization Evidence Lines provide is critical, as it is at the level of the discrete 'arguments' they represent, not at the level of individual Evidence Items, that we want to evaluate various aspects of the evidence. It is at this level that we want to describe the direction of evidence (does it support or refute), and the relative strength of the argument it makes in that direction (does it provide weak or strong support). It is at this level that we want to quantify how many arguments exist and how diverse they are. And it is at this level that we can understand why existing evidence may be insufficient or in conflict. Ultimately it is the explicit organization of evidence around Evidence Lines that enables the assessment of the overall **quantity**, **quality**, **diversity**, and **concordance** of evidence for a particular assertion - key features that support computational approaches for their evidence and provenance-based evaluation.

More information about Evidence Lines and how they are applied can be found [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Lines).

## Ontological Foundations

In accordance with [OBO Foundry Principles](http://www.obofoundry.org/principles/fp-000-summary.html), the SEPIO model has a basis in objective reality in that its core structure shadows the cognitive tasks involved of making an evidence-based assertion, including:

1. The identification and evaluation of information that may be relevant to the validity of a particular hypothesis or proposition
2. The organization of this information into separate, meaningful arguments, and the evaluation of these arguments individually to determine the direction and strength of support they provide
3. The combined assessment of all relevant arguments to reach a final conclusion.

The outputs of these tasks map onto the entities comprising the core axis of the SEPIO model: the first task identifies candidate **Evidence Items**; the second task groups and evaluates these items as independent **Evidence Lines**; and the final task draws a conclusion that is stated as the final **Assertion**.


## Use Cases and Competency Questions
TO DO...
 

## Summary
TO DO...
 

## Links

1. [SEPIO Framework](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework): Detailed descriptions of the components of the SEPIO Framework and interactions between them.

2. [SEPIO Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology): A deeper dive into core concepts in the SEPIO model.

3. [ClinGen-ACMG Profile](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile): A detailed example of a SEPIO Profile that extends the model to support Variant Pathogenicity Interpretation data.

4. [SEPIO Use Cases](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Use-Cases): Additional information about SEPIO use cases, competency questions, and applications - including the benefits of semantic data.


SEPIO is an open source ontology, implemented in OWL2 under a [Creative Commons 3.0 BY-SA license](https://creativecommons.org/licenses/by-sa/2.0/).






