Will be replaced by [Core Entities and Attributes](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes) page

----------

The **Scientific Evidence and Provenance Information Ontology (SEPIO)** is based on a relatively simple domain model comprised of eight high-level concepts, which are defined below. The relationships SEPIO defines between these concepts, as diagrammed in Figure 1, provide a generic, efficient, and extensible framework that can support rich descriptions of the evidence and provenance behind scientific claims. These eight core concepts are defined below - appreciating the distinctions and relationships between these concepts is critical for understanding and applying of the SEPIO model.

###Core Concepts

**Informational Artifacts**
 
1. **_Propositions_** are generic, sharable statements of purported truth that are supported by evidence. As truth bearers they are either true or false. They are taken to represent the semantic content of the **_assertions_** that express them in some natural or artificial language. Note that SEPIO defines Associations as a specific form of proposition (see Figure 2), encoded as tuple linking two (or more) entities through defined relationships to make a statement of purported truth.

2. _**Assertions**_ are particular claims that a particular proposition is true, made by a particular agents on a particular occasions. Assertions *express* a proposition or association, typically as an act of speech or text.

3. _**Evidence Lines**_ represent evidence for a proposition that is derived from a single line of inquiry. In the SEPIO model, evidence is treated as an entity separate from the particular data artifacts that support it.  A line of evidence is generated through the act of interpretation and evaluation of such data as they pertain to the validity of a particular proposition. The total evidence for a given proposition may be comprised of many evidence lines, and a given line of evidence may be supported by one or more pieces of data.

4. _**Supporting Data**_ are particular information artifacts that are interpreted in evaluating the validity of a proposition. It is through these interpretation and evaluation processes that evidence is created, and this evidence distinct from the supporting data it is based on. Supporting data typically takes the forms of primary experimental or observational data, derived statistical calculations that describe such data (e.g. p-values or z-scores), or artifacts that summarize and draw conclusions based on such data (e.g. publications, figures, or evidence codes).


**Processes** 

5. _**Assertion Processes**_ are acts that produce assertions. They are effected by a particular agent on a particular occasion, wherein evidence is evaluated and a conclusion is made concerning the validity of a particular proposition.  The assertion process generates both an assertion and evidence - as it is through the act of interpretation and evaluation of data as it pertains to a particular proposition that evidence is created. Rules for assertion processes are often formalized into heuristic-based guidelines (e.g. the [ACMG variant classification guidelines](https://www.acmg.net/docs/Standards_Guidelines_for_the_Interpretation_of_Sequence_Variants.pdf)) or quantitative statistical methods (e.g. [multifactorial likelihood analyses](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3242438/)).
	
6. _**Data Generating Processes**_ are activities that generate 'supporting data' (the information used to evaluate the validity of a proposition.  These activities can include scientific investigation, calculation, inference, or synthesis, and can produce informational artifacts such as primary data values, derived statistical calculations and confidence measures, or artifacts that summarize such data including publications, reports, figures, and evidence codes.  
	
**Process Participants**

7. **Agents** are persons, groups, organizations, or software that are responsible for assertion or data generation processes (i.e. evaluating evidence to make an assertion, or generating the information that is itself used as evidence).
	
8. _**Resources/Tools**_ are the entities used by agents to facilitate assertion or data generation processes.  Examples include experimental instruments, reagents, model systems, software, and protocols. 

### Semantic Framework

Adding a set of relationships that links these core concepts results in a generic and extensible model that is capable of supporting rich but efficient descriptions of the evidence and provenance behind scientific claims. Figure 1 illustrates the conceptual model implemented by SEPIO, and includes examples of each concept in the graph. Figure 2 illustrates the structure of an 'Association' - a specific form of proposition framed as a tuple linking two (or more) entities.  Propositions are often formally encoded as associations in languages such as RDF or OWL, to support computation and exchanges as linked open data.
 

**Figure 1**
![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/SEPIO%20Wiki%201.jpg)

_**Figure 1: Nodes represent core SEPIO types and give examples of each are shown in italics. Information artifacts are outlined in green, processes in orange, and process participants in blue. Cardinalities are indicated for each relationship in the model. A given **proposition** can be expressed in one or more **assertions**. **Assertions** generated by **assertion processes** performed by particular **agents** at particular locations and times, often as specified in formal **assertion protocols**. The **assertion process** also generates one or more **lines of evidence**, as a result of the agent's interpretation of **supporting data** as evidence for or against a **proposition**. **Supporting data** is generated through **data generating processes**, performed by particular **agents** at particular locations and times, using various types of **resources**, and applying various types of **techniques**._

Note that the explicit distinctions and relationships made between **propositions**, **assertions**, **evidence lines**, and **supporting data** in this framework have been carefully modeled to support the core use cases outlined [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Use-Cases-and-Requirements). These use cases require an ability to group information at each of these levels - i.e. grouping all assertions that express a particular proposition, all lines of evidence that are used in making a particular assertion, and all supporting data that supports a particular line of evidence.

.
.

**Figure 2**
![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/SEPIO%20Wiki%202.jpg)

_**Figure 2: Associations** are a form of proposition framed as a tuple linking two (or more) entities, often through a defined predicate. Propositions are often formally encoded as associations in languages such as RDF or OWL, to support computation and exchanges as linked open data. The diagram illustrates an RDF representation of an association connecting a 'subject' and 'object' according to the [OBAN model](https://github.com/EBISPOT/OBAN). Examples of associations include things like annotations of genes (subjects) with terms from the gene ontology (objects), or RDF triples linking subject and object resources through a defined property._

