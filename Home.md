## Using the Wiki

To gain a deeper understanding of the features and utility of SEPIO Modeling Framework, begin with the high-level overview and orientation provided by text and figures below. We then recommend exploring the data examples provided in the Wiki, starting with the GO Annotation example [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example). Users are also encouraged to review pages that present deeper dives into specific topics and components of the framework. All Wiki pages are linked in the Table of Contents to the right, and a list of important pages to begin with is provided at the bottom of this document.

DEVELOPER NOTE: The Wiki pages are currently being refactored and replaced by updated content. New pages under development are  in the 'Updated Pages' section of the Table of Contents. Older pages are under 'Obsolete Pages', and may contain outdated information.

## Background

**Scientific assertions** are statements made by a particular agent on a particular occasion, based on the evaluation of evidence for and against the proposition it puts forth as true. Across scientific domains, assertions are generated in a variety of ways and called by a variety of names, including "**annotations**" (e.g. Gene Ontology annotations [[1]](http://amigo.geneontology.org/amigo/search/annotation?q=vegfa) asserting that a gene has a particular function), "**associations**" (e.g. genotype-to-phenotype (G2P) associations [[2]](http://www.phenoscanner.medschl.cam.ac.uk/phenoscanner) asserting that a genotype causes a particular phenotype), and "**interpretations**" (e.g. clinical variant interpretations [[3]](https://civicdb.org/home) asserting that a genetic variant predicts a particular clinical outcome). What these all have in common as scientific assertions is that they *draw conclusions* about the world that are based on the *interpretation of information as evidence*.  

**Scientific assertions** are statements made by a particular agent on a particular occasion, based on the evaluation of evidence for and against the proposition it puts forth as true. Across scientific domains, assertions are generated in a variety of ways and called by a variety of names, including:
- **annotations** (e.g. Gene Ontology annotations [[1]](http://amigo.geneontology.org/amigo/search/annotation?q=vegfa) asserting that a gene has a particular function)
- **associations** (e.g. genotype-to-phenotype (G2P) associations [[2]](http://www.phenoscanner.medschl.cam.ac.uk/phenoscanner) asserting that a genotype causes a particular phenotype), and 
- **interpretations** (e.g. clinical variant interpretations [[3]](https://civicdb.org/home) asserting that a genetic variant predicts a particular clinical outcome).  
  
What these all have in common as scientific assertions is that they *draw conclusions* about the world that are based on the *interpretation of information as evidence*.  

A given assertion is only as strong as the evidence and provenance that supports it. **Evidence** for an assertion includes any information that is used to evaluate the validity of the proposition it puts forth. **Provenance** information describes the process history behind the assertion, including how and by whom it was made, and how the information used as evidence was generated. An ability to evaluate the accumulated evidence and provenance behind an assertion is critical to the evolution and application of scientific knowledge - as it is on this foundation that an assertion may be accepted as fact and acted upon in research and clinical settings.

## The SEPIO Framework
The **Scientific Evidence and Provenance Information Ontology** (**SEPIO**) was developed to support rich, computable representations of the evidence and provenance behind scientific assertions. The core ontology defines a generic model that can be applied in any domain and extended with domain-specific features. The ontological model is the foundation of a larger framework that provides mechanisms for creating custom ontology-based schema for specific applications that leverage modern semantic web standards. This framework is comprised of four main components:

1. **[SEPIO Core Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology)**: a computable, 'open-world' model encoded in the OWL description logic language.
2. **[SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model)**: provides an informal specification for how terms and design patterns defined in the ontology can be applied as a 'closed-world' model for structuring data.
3. **[SEPIO Profiles](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles)**: customizations of the core ontology and information model that can be extended with domain-specific content to support a particular use case, and implemented in a formal schema language (e.g. JSON schema, ShEx).
4. **[SEPIO Value Sets](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Value-Sets)**: re-usable collections of terms that can be bound to attributes in a particular Profile to constrain data entry.

Rooting of SEPIO data models in ontologies enables generation of ‘semantically-enhanced’ data, where knowledge encoded in supporting ontologies can add value by making the data better interpretable by humans and machines. Practical benefits include enhanced search and data exploration, improved integration with external data, and the capacity for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches.

## The SEPIO Core Ontology 
The SEPIO model describes how information is interpreted as evidence in support of an assertion, and how this information is initially generated, accessed, and curated for use as evidence. It is built around a central, repeatable axis that defines the relationship between an **Assertion**, **Evidence Lines**, and **Evidence Items** - which are decorated by additional elements that capture their provenance. (**Figure 1**).

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/OntologyCore.png)
_**Figure 1: Core high-level concepts and relationships in the SEPIO model.** Three informational entities comprise the central axis (blue). The **"Evidence Item"** term in guillemots (<<>>) indicates that any Information Content Entity contributing to an Evidence Line is **inferred** to be an instance of a SEPIO 'Evidence Item'._

* **Assertions** are evidence-based statements of purported truth, as made by a particular agent on particular occasion _(e.g. Counsyl Genetics' 2015 assertion that the BRCA2:c.8023A>G variant is pathogenic for Breast Cancer)_.
* **Evidence Lines** are independent, meaningful arguments relevant to the validity of a target assertion _(e.g. the argument made for the BRCA2:c.8023A>G variant's pathogenicity by its absence in healthy populations)_. Representing this 'argument' separately from the individual pieces of information that contribute to it is an important feature of the SEPIO model, and discussed in detail [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Lines).
* **Evidence Items** are the individual information artifacts that are interpreted to build the arguments represented by Evidence Lines _(e.g. the raw count and calculated population frequency data items about the BRCA2:c.8023A>G variant)_.  Evidence Items can be primary data, statistical calculations derived from primary data, tables or figures depicting these data, statements summarizing the results of a particular study, or prior assertions describing other evidence-based conclusions.  

These central **Assertion**, **Evidence Line,** and **Evidence Item** entities are further described by elements that capture their provenance - who contributed to them, when, and how. 

* **Agents** are the persons, organizations, or intelligent software that conceive of and create Assertions, Evidence Lines, and information used as Evidence Items.
* **Methods** are directive specifications that can guide Agents in the creation of such artifacts.
* **Activities** include the research and curation processes that generate data, and the interpretation and reasoning tasks that apply this information as evidence to make Assertions.
* **Documents** are physical or digital artifacts created to capture and share information, including narrative publications and reports, or structured records in a database.

It is important to note the inherent capacity of this simple core axis for **expansion** to support rich evidence structures. The cardinalities of relationships along the central axis allow for the model to expand '**horizontally**' to capture multiple lines of evidence for a given assertion and multiple evidence items supporting each line. Furthermore, the model can expand **'vertically'** in cases where the Evidence Item for one assertion is itself a prior assertion that has its own trail of evidence and provenance - creating the potential to expand downward to arbitrary depths to trace evidence and provenance through multiple levels of assertions and their supporting evidence. Examples of these types of expansions can be seen in the [GO Annotation](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example) and [ClinGen-ACMG](https://github.com/monarch-initiative/SEPIO-ontology/wiki/ClinGen-ACMG-Variant-Interpretation-Example) data examples, and a deeper dive into their utility and implementation can be found [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Core-Ontology).

## The SEPIO Information Model and Profiles
Each concept defined in the core SEPIO model above can be richly characterized by the relationships and design patterns defined in the ontology. The [SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model) provides a 'data model oriented' view of ontology content that highlights all attributes *possible to capture* for each core entity (**Figure 2**). This view can help adopters create [SEPIO Profiles](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles) for a particular domain of application, by selecting a relevant subset of the types and attributes from this 'maximal' model', and defining domain-specific extensions to represent specific concepts required to model data in a particular application. The [GO Annotation](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Profile) and [ClinGen-ACMG](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile) profiles provide examples of relatively simple and complex examples of SEPIO profiles created in this way.  

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/InfoModel.png)
_**Figure 2: UML diagram of the maximal SEPIO Information model**. Boxes represent data model types and hold attributes SEPIO can describe for each. Edges in the diagram represent attributes connecting to other core data types in the model. [See here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model) more detailed view and discussion of the Information model._

Collectively, the concepts and relationships defined in the SEPIO model can be applied to represent the reasoning tasks performed by agents evaluating evidence to make an assertion, the curation tasks involved in accessing and preparing data for use as evidence, and the experimental processes that generated the data in the first place. The features of the SEPIO Model and Framework outlined above support **incremental expressivity**, where simple or complex data structures can be built to capture the level of detail desired for a particular dataset or application. This flexibility is supported both by inherent features of the core SEPIO Model, and extension mechanisms used to create SEPIO Profiles, and is critical to facilitate utility and adoption of the model across diverse domains and communities of practice.  

As noted above, the best way to appreciate these features in action is to explore the data examples provided in this Wiki, starting with the [GO Annotation example](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example), and moving on to examples in other domains. 

## Links:
The text and figures above provide an orientation and high-level introduction to the SEPIO Modeling Framework. Deeper dives into the following topics can be found on Wiki pages dedicated to each:
- [SEPIO Framework](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework)
- [SEPIO Core Ontology](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Core-Ontology)
- [SEPIO Information Model](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Information-Model)
- [SEPIO Core Concept Pages](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Core-Concepts)
- [SEPIO Evidence Lines](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Lines)
- [SEPIO Profiles](https://github.com/monarch-initiative/SEPIO-ontology/wiki/SEPIO-Profiles)
- [ClinGen-ACMG SEPIO Profile](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile)
- [SEPIO Use Cases](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Use-Cases)
- [SEPIO GO Annotation Example](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example)
- [SEPIO ClinGen-ACMG Variant Interpretation Example](https://github.com/monarch-initiative/SEPIO-ontology/wiki/ClinGen-ACMG-Variant-Interpretation-Example)
- [SEPIO CIViC Somatic Variant Interpretation Example](https://github.com/monarch-initiative/SEPIO-ontology/wiki/CIViC-Variant-Interpretation-Example)









