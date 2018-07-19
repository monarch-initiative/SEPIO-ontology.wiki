### Overview
Scientific assertions are statements made by a particular agent on a particular occasion, based on the evaluation of evidence. In different settings, assertions are generated in a variety of ways and called by a variety of names, including  "**annotations**" (e.g. Gene Ontology Annotations [[1]](http://amigo.geneontology.org/amigo/search/annotation?q=vegfa), "**associations**" (e.g. genotype-to-phenotype (G2P) associations [[2]](http://www.phenoscanner.medschl.cam.ac.uk/phenoscanner), or "**interpretations**" (e.g. clinical variant interpretations [[3]](https://civicdb.org/home). What these all have in common as scientific assertions is that they draw *conclusions* about the world that are based on the *interpretation of information as evidence*.

Assertions are only as strong as the evidence and provenance that support them. **Evidence** for an assertion includes any information that is used to evaluate the validity of the proposition it puts forth. **Provenance** information describes the process history behind the assertion, including how and by whom it was made, and how the information used as evidence was generated. An ability to evaluate the accumulated evidence and provenance behind an assertion is critical to the evolution and application of scientific knowledge - as it is on this foundation that an assertion may be accepted as fact and acted upon in research and clinical settings.

The **Scientific Evidence and Provenance Information Ontology** (**SEPIO**) was developed to support rich, computable representations of the evidence and provenance information behind scientific assertions. It defines a flexible and generic model that can be applied in any domain, and extended with domain-specific features. The ontology is the foundation of a larger **SEPIO Framework** that provides mechanisms to create custom schema for specific applications that leverage modern semantic web standards. The framework is comprised of four main components:

1. **[SEPIO Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology)**: a computable, open-world domain model encoded in the OWL description logic language.
2. **[SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model)**: provides an informal specification for how the terms and design patterns defined in the SEPIO ontology can be applied as a closed-world model for structuring data.
3. **[SEPIO Profiles](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles)**: subsets of the maximal information model that can be customized and extended to support a particular use case, and implemented in a formal schema language (e.g. JSON schema, ShEx).
4. **[SEPIO Value Sets](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Value-Sets)**: collections of terms bound to a particular attribute that can constrain values it can take, defined for a given Profile.

Rooting of SEPIO data models in an ontology generates ‘semantically-enhanced’ data, where knowledge encoded in the ontology adds value by making the data better interpretable by humans and machines. Practical benefits include enhanced search and data exploration, improved integration with external datasets, and support for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches.

### The SEPIO Model
The SEPIO model can describe how information is interpreted as evidence in support of an assertion, and how this information is initially generated, accessed, and curated for use as evidence. It is build around a central, repeatable axis that describes the relationship between an **Assertion**, **Evidence Lines**, and **Evidence Items** - which are decorated by elements that capture their provenance. (**Figure 1**).

* **Assertions** are evidence-based statements of purported truth, as made by a particular agent on particular occasion.
* **Evidence Lines** are independent, meaningful arguments relevant to the validity of a target assertion.
* **Evidence Items** are the informational artifacts that are  interpreted to build an argument captured by an Evidence Line. These can be raw data items, statistical calculations derived from raw data, tables or figures depicting these data, statements summarizing the results of a particular study, or assertions describing a broader evidence-based conclusion.

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/OntologyCore.png)
_**Figure 1: The core high-level concepts and relationships in the SEPIO model.** Three core informational entities comprise the main axis of the model (blue), which are decorated by entities that capture their provenance (grey). The "Evidence Item" term shown in guillemots (<< >>) within the Information Content Entity class, indicates any information contributing to an Evidence Line at this position  in the model is ***_inferred_*** to be an instance of the Evidence Item 'defined class' in SEPIO._

These central **Assertion**, **Evidence Line,** and **Evidence Item** entities are further described by elements that capture who contributed to them, when, and how. 

* **Activities** include the reasoning and evaluation tasks involved in making an assertion, or the research  processes involved in performing experiments or analyzing, curating, and managing data.
* **Agents** are the persons, organizations, or computational tools that conceive of and perform these Activities.
* **Methods** are specifications that guide Agents in the execution of such Activities.
* **Documents** are the physical or digital artifacts made to capture and share information, including free-text publications and reports, or structured records in a database.

Detailed descriptions of each  core entity defined above can be found in the **Core Concepts pages** (LINK), and an overview of the attributes and relationships defined for each can be found in this view of the **SEPIO Information Model**.

Collectively these entities and relationships can be used to build models that describe the reasoning tasks performed by agents evaluating evidence to make an assertion, the curation tasks involved in accessing and preparing data for use as evidence, and the experimental processes that generated the data in the first place.

### Building Flexible Evidence Structures using SEPIO
Both the **SEPIO Model** and larger **SEPIO Framework** are designed to support incremental expressivity, where simple or complex data structures can be built from the core SEPIO types and relationships to capture the level of detail desired for a particular dataset or application.  
The **SEPIO Model** itself, while simple at its core, lends itself to creating rich evidence structures through the potential for both 'horizontal' and 'vertical' expansion (when the data is rich enough to push it in these directions).

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/SEPIO-Expansion.png)
**_Figure 2: Expansion of the Core SEPIO Structure._** The simple core axis (dark blue) can be expanded 'horizontally' given the potential for an Assertion to have multiple Evidence Lines, and Evidence Lines to have multiple Evidence Items, and 'vertically' given the potential for an Evidence Item to be a prior Assertion with its own evidence and provenance.*

**'Horizontal' expansion** within a level of the central axis is enabled by the cardinalities of entities comprising the central axis, where a given Assertion can have one or more Evidence Lines, and a given Evidence Line may be supported by one or more Evidence Items that contribute to the argument it puts forth. Each of these artifacts has its own provenance that can be richly described using the SEPIO model. Such features can lead to horizontal expansion of a SEPIO model outward, shown in **Figure 2**. This is exemplified by this Gene Ontology example (LINK), where the target assertion is supported by four Evidence Lines, and many of these Evidence Lines are supported by more than one Evidence Item.

**'Vertical' expansion** downward is enabled by the fact that Evidence Items can in some cases be prior assertions with their own trails of evidence and provenance.  In such cases, an additional instantiation of the central axis can be created below the first to capture this information. This creates the potential for  vertical expansion of the model to arbitrary depths that trace evidence and provenance 'downward' through multiple levels of prior assertions and their supporting evidence (**Figure 2**). This is also exemplified in the Gene Ontology Example, where an Evidence Item supporting EvidenceLine004 is a prior assertion about the function of an orthologous gene with its own Evidence  Lines and Items that extend the model downward. 

In addition to this inherent capacity for *expansion*, the SEPIO Model defines **'shortcut relations'** that enable *contraction* of the model - to support simpler structures in cases there minimal evidence and provenance metadata is provided. Shortcut relations are used to directly link objects that are connected by more than one relationship in a fully normalized model. This allows for more concise modeling that captures only the information pertinent for a given application or use case. For example, 'shortcut' modeling patterns provided by SEPIO are used to support a simpler representation of the GO Annotation example described above, to succinctly represent the much more limited information provided in native GO annotation records . . . TO DO

Finally, the **SEPIO Framework** provides mechanisms for developers to create application-specific data model "Profiles" that include a subset of all possible modeling patterns in the SEPIO Information model required to represent target data, and extend modeling where required to represent domain-specific  concepts and relationships . . . TO DO

### Evidence Lines
In SEPIO-based models, evidence lines are organizing links between an Assertion and Evidence Items, wherein evidence items that contribute to the same independent argument for some target assertion are grouped under a single evidence line.  SEPIO's organization around evidence lines is critical, as its allows us to capture exactly how information is used/interpreted as evidence:

1. They organize evidence items according to arguments to which they contribute - i.e. what individual pieces of info collectively interpreted to make one argument for a target assertion.
2. They allow us to capture the direction and strength of evidence provided for a particular assertion (which are attributes of the evidentiary relationship between the evidence items and the assertion, not attributes of the evidence items themselves).
3. They allow us to capture provenance of the evidence interpretation process - who, when, and how an agent used information as evidence (e.g. if a particular set of rules such as the ACMG Guidelines was followed in this process).

The ability to represent these details enables the assessment of the overall **quantity**, **quality**, **diversity**, and **concordance** of evidence for a particular assertion - key features that support computational approaches for their evidence and provenance-based evaluation [6].
 

### Ontological Foundations

In accordance with OBO Principles, the SEPIO model has a basis in objective reality in that its core structure shadows the cognitive workflow of making an evidence-based assertion. This workflow includes the following tasks:

1. The identification and evaluation of information that may be relevant to the validity of a particular hypothesis or proposition
2. The organization of this information into separate, meaningful arguments, and the evaluation of these arguments individually to determine the direction and strength of support they provide
3. The combined assessment of all relevant arguments to reach a final conclusion.

The outputs of these tasks map onto the entities comprising the core axis of the SEPIO model: the first task identifies candidate **Evidence Items**; the second task groups and evaluates these items as independent **Evidence Lines**; and the final task draws a conclusion that is stated as the final **Assertion**.


### Use Cases and Competency Questions
TO DO...
 

### Summary
TO DO...
 

### Links

1. [SEPIO Framework](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework): Detailed descriptions of the components of the SEPIO Framework and interactions between them.

2. [SEPIO Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology): A deeper dive into core concepts in the SEPIO model.

3. [ClinGen-ACMG Profile](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile): A detailed example of a SEPIO Profile that extends the model to support Variant Pathogenicity Interpretation data.

4. SEPIO Use Cases: Additional information about SEPIO use cases and applications, including the benefits of semantic data.


SEPIO is an open source ontology, implemented in OWL2 under a[ Creative Commons 3.0 BY-SA license](https://creativecommons.org/licenses/by-sa/2.0/).






