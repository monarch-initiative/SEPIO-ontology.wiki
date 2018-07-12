The Scientific Evidence and Provenance Information Ontology (SEPIO) was developed to represent evidence and provenance information about scientific assertions.  It is part of a larger framework that defines a generic ontology-based data model, and provides extension mechanisms for creating custom schema for domain-specific applications that leverage modern semantic web standards. 

### The SEPIO Framework
The SEPIO Framework is comprised of four main components:
  
1. **SEPIO Ontology**: a computable, open-world domain model encoded in the OWL description logic language.
2. **SEPIO Information Model**: provides an informal specification for how the terms and design patterns defined in the SEPIO ontology can be applied as a closed-world model for structuring data.
3. **SEPIO Profiles**: subsets of the maximal information model that can be customized and extended to support a particular use case, and implemented in a formal schema language.
4. **Schema Implementations**: specifications of a SEPIO Profile encoded in a formal modeling language (e.g.[ JSON schema](http://json-schema.org/),[ ShEx](https://www.w3.org/2001/sw/wiki/ShEx)), to support data collection and validation in a working application.
  
Rooting of SEPIO data models in an ontology generates ‘semantically-enhanced’ data, where knowledge encoded in the ontology adds value by making the data better interpretable by humans and machines. Practical benefits include enhanced search and data exploration, improved integration with external datasets, and support for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches. 

### The SEPIO Model
The SEPIO model describes how information is interpreted as evidence in support of an assertion, and how this information is initially generated, accessed, and curated for use as evidence. It provides a flexible and generic model that is suited to application in any domain, and can easily be extended with domain-specific constructs to support focused applications or use cases. 
  
The central axis of the model describes the relationship between an **Assertion**, **Evidence Lines**, and **Evidence Items** - which are decorated by elements that capture their provenance including who contributed to them, how, and when (**Figure 1**). 
* **Assertions** are statements of purported truth, as made by a particular agent on particular occasion. 
* **Evidence Lines** are independent, meaningful arguments relevant to the validity of some target assertion. 
* **Evidence Items** are any information that contribute to an Evidence Line (i.e. play the role of evidence in the context of making an evidence-based assertion). 
  
![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/OntologyCore.png)
_**Figure 1: The core high-level concepts and relationships in the SEPIO model.** Three core informational entities comprise the main axis of the model (blue), which are decorated by entities that capture their provenance (grey). The "Evidence Item" term shown in guillemots (<< >>) within the Information content Entity class, indicates any information contributing to an Evidence Line at this position is inferred to be an instance of the logically defined Evidence Item class in SEPIO._

In the SEPIO Model, a given Assertion can have one or more Evidence Lines, and a given Evidence Line may be supported by one or more Evidence Item that contribute to the argument it puts forth. Each of these artifacts has its own provenance that can be richly described using the SEPIO model. This core structure was designed specifically to enable computational evaluation based on the quantity, quality, diversity, and concordance of relevant evidence, and the provenance behind this evidence and assertions they support.  

### Links:
1. [**SEPIO Ontology**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Ontology): A deeper dive into core concepts in the SEPIO model.  
2. [**SEPIO Framework**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework): Detailed descriptions of the components of the SEPIO Framework and interactions between them.  
3. [**ClinGen-ACMG Profile**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile): A detailed example of a SEPIO Profile that extends the model to support Variant Pathogenicity Interpretation data. 
4. **SEPIO Use Cases**: Additional information about SEPIO use cases and applications, including the benefits of semantic data.








