## Overview

Ontologies are computable representations of a domain of interest, modeled using logic-based languages that can be understood by reasoning algorithms to derive novel inferences. The Scientific Evidence and Provenance Information Ontology (SEPIO) is an OWL2 ontology that models the domain of scientific assertions and the evidence and provenance supporting them.  Its primary focus is representing how information is evaluated and interpreted as evidence in the act of making a scientific assertion. It also supports representation of how this information was initially generated, shared, and discovered. 
  
SEPIO is developed according to Open Biomedical Ontology (OBO) Principles, and uses the Basic Formal Ontology (BFO) to define its highest-level structure. Where possible, it re-uses terms from orthogonal ontologies including the Evidence and Conclusion Ontology (ECO), the Ontology of Biomedical Investigations (OBI), the Information Artifact Ontology (IAO), and the Provenance Ontology (PROV-O).

The SEPIO Ontology is the the foundation of the broader [SEPIO Framework](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework). The terms and logical axioms it defines are used by the SEPIO Information Model and Profiles derived from it to create schema for data representation. The central axis of the SEPIO model defines the relationship between **Assertions**, **Evidence Lines**, and **Evidence Items** (i.e. the individual pieces of information that serve as evidence). Around the concept in this core axis, SEPIO builds the core model diagrammed in Figure 1. Brief descriptions and examples of each are given below, and additional info is available on Wiki 'Core Concept' pages dedicated to each entity (e.g. [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) for Assertion), as well as in the [ontology file](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/src/ontology/sepio.owl) itself.

![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/OntologyCoreLevels.png)
_**Figure 1: Core concepts and relationships in the SEPIO model.** **(A)** Central axis (blue) and decorating provenance elements (grey). The "Evidence Item" term shown in guillemots (<< >>) within the Information content Entity class, indicates any information contributing to an Evidence Line at this position is inferred to be an instance of the logically defined Evidence Item class in SEPIO. **(B)** The repeated central axis in a two-level evidence graph, where the Evidence Item for the root assertion is a prior assertion with its own evidence._

## Core Axis 

### Assertion
* **Description:** an evidence-based statement of purported truth, as made by a particular agent on particular occasion. Assertions are the result of some logical inference made based on the interpretation of evidence. They put forth a proposition that may or may not be true - the validity of which ultimately rests on the quantity, quality, diversity, and concordance of evidence supporting it.
* **Example:** The ENIGMA consortium’s assertion that "The DSC2:c.631-2A>G variant is pathogenic_for arrhythmogenic ventricular cardiomyopathy." (This particular type of assertion is known as a "variant interpretation")

### Evidence Line
* **Description:** an independent, meaningful argument relevant to the validity of a target assertion. Evidence lines are comprised of one or more individual pieces of information that collectively contribute to a single argument, and in this capacity serve as 'evidence items'. These items can be varies pieces of data from a single study, or information from several lines of investigation that collectively support a single argument. To qualify as an evidence line, this argument must 'move the needle', but not necessarily 'tip the scales' - as often multiple lines of evidence are needed to confidently put forth a proposition as true. For more information on the role of Evidence Lines, and how to create them, see [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Lines).
* **Example:** The argument made for the assertion above by an experimental finding that the c.631-2A>G variant impairs DSC2 gene function, or the argument made by a dataset showing the variant is absent in healthy control populations as found in the ExAC database (these two arguments represent distinct evidence lines, each of which is supported by one or more evidence items) 

### Evidence Item
* **Description:** any information artifact that is used as evidence (i.e. interpreted to evaluate the validity of a target assertion). This is an 'inferred' type in the SEPIO, automatically  assigned to any information entity that contributes to an evidence line in a dataset. Typically these are prior assertions, experimental data values, or figures/tables/images presenting such research data. Such information artifacts exist independently of their interpretation as evidence - and are classified as ‘evidence items’ only upon their use in this capacity.
* **Example:** Specific measurement data and statistical confidence scores from a study showing that recombinant DSC2 protein with this mutation showed impaired binding of Ca2+ ions in a HeLa cell based assay, that are used to support an Assertion that the c.631-2A>G variant impairs DSC2 gene function
  

## TO DO - describe potential for horizontal and vertical expansion

- It is important to note the inherent capacity of this simple core axis to create rich evidence structures that expand the model **'horizontally'** to capture multiple lines of evidence for a given assertion and multiple evidence items supporting each line, and **'vertically'** to represent chains of assertions where the evidence for one is a prior assertion that has its own trail of evidence and provenance (**Figure 2**). Instances of each type of expansion can be found in the documented [GO Annotation](https://github.com/monarch-initiative/SEPIO-ontology/wiki/GO-Annotation-Example) and [ClinGen Variant Interpretation](https://github.com/monarch-initiative/SEPIO-ontology/wiki/ClinGen-ACMG-Variant-Interpretation-Example) data examples.

- The **SEPIO Model** itself, while simple at its core, lends itself to creating rich evidence structures through the potential for both **'horizontal'** and **'vertical'** expansion when the data is rich enough to push it in these directions (Figure 2). **Horizontal expansion** is enabled by the one-to-many cardinalities of entities comprising the central axis, and ability to separately describe the provenance of each of these entities. Such features allow for expansion of the SEPIO model 'outward' to capture arbitrarily many distinct Evidence Lines for a given Assertion, and Evidence Items supporting each Evidence Line. **Vertical expansion** is enabled by the fact that Evidence Items can in some cases be prior Assertions with their own trails of evidence and provenance.  In such cases, an additional instantiation of the central axis can be created below the first to capture this information. This creates the potential for arbitrarily deep expansion of the model that can trace evidence and provenance through multiple levels of prior Assertions and their supporting evidence. 

- Notably, because an Evidence Item can be a prior Assertion with its own lines of evidence, the central axis can be repeated to create ‘evidence graphs’ of arbitrary depth - to create rich trails of evidence supporting the root assertion (Figure 1B).  See the [ClinGen-ACMG Profile](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile) for an example.


![](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/New%20Wiki%20Images/SEPIO-Core-Expansion.png)
_**Figure 2: Building expanded evidence structures using the core SEPIO model.** The core model can be expanded 'horizontally', given cardinalities on relationships along the central axis, and 'vertically', given the potential for Evidence Items to be a prior Assertions with their own evidence and provenance._


## Provenance Concepts
Decorating the central axis in the SEPIO model are additional classes that support modeling the provenance of evidence-based Assertions. Provenance information describes the complete process history behind an assertion. This includes the history of the Assertion itself (e.g. who made it how, and when), but also the history of the Evidence Lines and Evidence Items supporting or  disputing it (e.g. the agents, activities, and resources used in generating and interpret the information used evidence). SEPIO defines several high-level concepts to support provenance representations, which can be specialized as needed to support domain-specific  extensions:

### Agent
* TO DO - Description and Example.

### Method 
* TO DO - Description and Example. This concept includes experimental methods (e.g. study protocols), curation guidelines, and assertion methods (e.g. ACMG Guidelines that define reasoning framework for making variant interpretations)

### Document
* TO DO - Description and Example.

### Activity 
* TO DO - Description and Example. And include diagram of Activity (Study) model

### Contribution
* TO DO - describe this "Reified Contribution" object as an alternative modeling pattern to  the default ‘Direct Contribution’ model. Include diagram of contribution model - discuss alternate patterns for describing contribution

-------------------

### To Do
- add high level hierarchical diagram to show more granular / mid-level types, and illustrate hierarchical structure of the ontology to show class 

--------------------
## Ontological Foundations
In accordance with OBO Principles, the SEPIO model has a basis in objective reality in that its core structure shadows the cognitive workflow of making an evidence-based assertion. This workflow  includes the following tasks:
1. The identification and evaluation of information that may be relevant to the validity of a particular hypothesis or proposition
2. The organization of this information into separate, meaningful arguments, and the evaluation of these arguments individually to determine the direction and strength of support they provide
3. The combined assessment of all relevant arguments to reach a final conclusion.
  
The outputs of these tasks map onto the entities comprising the core axis  of the SEPIO model: the first task identifies candidate **Evidence Items**; the second task groups and evaluates these items as independent **Evidence Lines**; and the final task draws a conclusion that is stated as the final **Assertion**.


