## Overview

SEPIO is an ontology-based modeling framework  for representing scientific assertions and the evidence and provenance supporting them. It is comprised of four main components:

1. The **SEPIO Ontology** is a computable, open-world domain model encoded in the OWL description logic language.
  
2. The **SEPIO Information Model** provides an informal specification for how the terms and design patterns defined in the SEPIO ontology can be applied as a closed-world model for structuring data.
  
3. **SEPIO Profiles** are subsets of the full information model that can be customized and extended to support a particular use case, and implemented in a formal schema language.
  
4. **Schema Implementations** are concrete specifications of SEPIO Profiles that are encoded in a formal modeling language (e.g. [JSON schema](http://json-schema.org/), [ShEx](https://www.w3.org/2001/sw/wiki/ShEx)), to support data collection and validation in a working application.

Rooting a data model in a foundational ontology generates ‘semantically-enhanced’ data, where knowledge encoded in the ontology makes the data better interpretable by humans and machines. Value added includes enhanced search and data exploration, improved integration with external datasets, and support for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches. For additional information on the benefits of semantic data, see here (LINK).

## Framework Components 

### 1. The SEPIO Ontology

The SEPIO Ontology provides core concepts and relationships to describe how information is interpreted as evidence in the act of making scientific assertion, and how this evidence information was initially generated, retrieved, and curated. While the core model is domain-agnostic, and generally applicable to representing evidence and provenance for any type of assertion, the framework enables extensions to support domain-specific concepts and use cases (LINK). Figure 1 shows a high-level view of the conceptual model implemented in the SEPIO Ontology. A more detailed description of these classes and relationships can be found here (LINK). 

<sup> **Figure 1: The core high-level concepts and relationships in SEPIO.** Boxes are **ontology classes**, and edges are **ontology properties**. Three core informational entities comprise the main axis of the model (blue), which are decorated by entities that capture their provenance (grey). The "Evidence Item" term in stereotypes (<< >>) inside the Information content Entity class indicates that any information contributing to an Evidence Line at this position is inferred to be an instance of the logically defined Evidence Item type in SEPIO. </sup>
  
As an 'open-world' model defined using the OWL description logic language, the SEPIO ontology is not sufficiently constrained to specify a schema for collecting data. Rather, it provides terms and design patterns to support the creation of an ontology-based **information model** and **formal schema**, as described below. But the underlying ontological formalism it provides can be leveraged for semantic search, inference, and reasoning applications (LINK).  

### 2. The SEPIO Information Model

The SEPIO Information Model provides an informal description for how the terms and design patterns defined in the ontology can be applied as a model for structuring data. This is an abstract model that is independent of any schema language.  It is encoded as a UML diagram that provides a 'maximal' specification of what is possible to express using SEPIO (Figure 2).  Each *type* in the information model maps to a SEPIO ontology *class*, and *attributes* of each type map to ontology *properties*. Cardinality constraints in this model are minimally restrictive and consistent with the logic defined in the ontology.  

The SEPIO model is designed to support incremental expressivity, where different profiles can create simple or complex models depending on application and data requirements. The provision of 'shortcut' relations, which can be used to directly link objects that are connected by more than one relationship in a fully normalized model, is one of several mechanisms that supports this flexibility. For more on this topic see here (LINK), and explore the GO Annotation Profiles documented here (LINK).

<sup> **Figure 2:** UML diagram of the maximal SEPIO Information model, presenting data modeling patterns that are possible using the SEPIO Framework. Boxes represent data model **types**, which describe the **attributes** that can be modeled using SEPIO.  Edges represent attributes connecting to other data types in the model. Attributes in orange are ‘shortcut’ relations that can be used to directly link data that are connected by more than one relationship in a fully normalized model. Attributes with asterisks (*) are those that have sub-properties in the underlying SEPIO ontology, which can be used to refine the parent attribute in the diagram when a more precise relationship is desired.  </sup>

In practice, the SEPIO Information Model provides a guide for implementers to understand the overall model, and help them identify which elements and patterns they should included in defining a ‘SEPIO Profile’ for their particular application (see below). In this way it helps to bridge the gap between the conceptual model implemented in the ontology, and formal schema specifications that will support data representation and validation. 


### 3. SEPIO Profiles

SEPIO Profiles are subsets of the maximal information model that are customized to support a particular application or use case. Creation of SEPIO Profiles is described in detail here (LINK), and exemplified by the ClinGen ACMG Profile  described [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile). Briefly, it involves selecting the relevant types, attributes, and modeling patterns from the maximal model, defining cardinality constraints, creating value sets using the SEPIO value set model (LINK), and extending the model with domain specific specializations of core types and attributes. 

A simple SEPIO Profile that we generated for representing Gene Ontology (GO) Annotation data is shown in Figure 3. It uses only the types and attributes required for representing the evidence and provenance information provided in this well-known dataset, which holds assertions about gene function. It defines specific cardinality constraints on each attribute, and proposes value sets to control data values for certain attributes. Note the use of the isEvidenceWithSupportFrom ‘shortcut relation' (orange) to directly link evidence lines to any type of entity 'supporting’ the evidence. This shortcut is required because the GO dataset does not describe objects needed to populate the fully normalized model.  A more detailed characterization of this exemplar SEPIO Profile, along with examples of GO data, can be found here (LINK).

<sup> **Figure 3: A UML diagram for a SEPIO Profile to represent GO Annotation data.** The "code" data type indicates use of the value set indicated between stereotype symbols (<< >>) to standardize data entry.  </sup> 
  
SEPIO Profiles created and documented in this way can be refined and re-used by different communities or applications that wish to represent the same type of data. For example, ClinGen has defined [this SEPIO profile](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-ClinGen-ACMG-Variant-Interpretation-Profile) for representing Variant Pathogenicity Interpretations generated using the AGMG Guidelines, that can be used in any application to represent this type of data. Informal guidelines for defining a SEPIO Profile can be found here (LINK), and a more technical Standard Operating Procedure will be provided in the future.

### 4. Formal Schema Implementations

A given SEPIO Profile can take multiple concrete forms. Application of the profile will require implementation in a formal schema language such as JSON schema or ShEx, that can support data creation and validation. A reference schema implementation created by SEPIO developers is forthcoming. In the meantime, the ClinGen SEPIO Profile for ACMG Variant Interpretations provides an example of a JSON-LD schema (LINK) that implements the profile described informally here (LINK), and is being used in several ClinGen information systems. For such profiles that are formalized using JSON-LD, mappings between schema elements and SEPIO ontology terms can be captured in LD-context files, allowing SEPIO-compliant RDF representations to be automatically derived from JSON data.


------------------------------------

## Exemplar Representations of the ‘Evidence Line’ Type

Implementing a data model using the SEPIO framework will require representations of domain concepts using different formalisms across different levels of the modeling framework.  Figure 4 below illustrates the differences in expressivity and scope of representations of the Evidence Line type at the level of the SEPIO Ontology, the SEPIO Information Model, a particular SEPIO Profile, and a formal schema implementation.
 

**Figure 4: Representations of ‘Evidence Line’ across the SEPIO Framework.** 
TO DO

