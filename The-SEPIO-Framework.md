## Overview

SEPIO is an ontology-based modeling framework  for representing scientific assertions and the evidence and provenance supporting them. It is comprised of three main components that are further described below.

1. The **SEPIO Ontology** represents a computable, open-world domain model encoded in the OWL description logic language.

2. The **SEPIO Informal Information Model** provides an informal specification for how the terms and design patterns defined in the ontology can be applied as a closed-world model for structuring data

3. **SEPIO Profiles** are subsets of the full information model that are customized to support a particular application or use case, and implemented as formal schema using a specific schema language 

4. **Schema Implementations** representing formal specifications of SEPIO profiles that are encoded in a computable modeling language (e.g. JSON schema, ShEx), and scoped to support specific application requirements.

In terms of established modeling paradigms, the Ontology is similar to a **Conceptual Model**, the Information Model corresponds to a **Logical Model,** and Schema Implementations represent **Physical Models** that are defined in a formal schema language to support a particular application.  

The value of rooting a data model in an ontology is the of ‘semantically-enhanced’ data that results, where knowledge encoded in the underlying ontology can be leveraged to add value to the data by making it better interpretable by humans and machines. This can enable enhanced search and data exploration capabilities, improved integration with external datasets, and support for algorithmic derivation of new knowledge through automated reasoning and semantic analysis approaches.  For additional information on the benefits of semantic data, see here (LINK).

## Framework Components 

### 1. The SEPIO Ontology

The SEPIO Ontology represents core concepts and relationships to describe how information is  interpreted as evidence in the act of making scientific assertion, and how this information was initially generated, retrieved, and curated for use as evidence. The SEPIO model is domain agnostic, and generally applicable to representing evidence and provenance for any type of assertion.  Figure 1 shows a high-level view of the model implemented in the SEPIO Ontology, and a more detailed description of these classes and relationships can be found here (LINK). 

<sup> **Figure 1: The core high-level concepts and relationships in SEPIO.** Boxes are **ontology classes**, and edges are **ontology properties**. Three categories of informational entities comprise the core axis of the model (blue), and are decorated by entities that capture the provenance of these artifacts (grey). Note that as a class-level diagram where each class is shown once, so the multiple arrows from the core axis objects to a single Agent object does not mean that the same agent must contribute to each. The "Evidence Item" term in stereotypes (<< >>) inside the Information content Entity class indicates that any information contributing to an Evidence Line at this position is inferred to be an instance of the logically defined Evidence Item type in SEPIO. </sup>

  

As an 'open-world' model defined using the OWL description logic language, the ontology is not sufficiently constrained to specify a schema for collecting data. Rather, it provides terms and design patterns to support the creation of ontology-based schema definitions, and the underlying ontological formalism it provides can be leveraged for advanced semantic inference and reasoning applications.  

### 2. The SEPIO Information Model

The SEPIO Information Model provides an informal description for how the terms and design patterns defined in the ontology can be applied as a model for structuring data.  This is an abstract model that is independent of any schema language.  It is encoded as a UML diagram that provides a 'maximal' specification of what is possible to express using SEPIO (Figure 2).  Each *type *in the information model maps to a SEPIO ontology *class*, and *attributes *of each type map to *properties* in the ontology. Cardinality constraints in this model are minimally restrictive and consistent with the logic defined in the ontology.  

<sup> **Figure 2:** UML diagram of the maximal SEPIO Information model, presenting data modeling patterns that are possible using the SEPIO Framework. Boxes represent data model **types**, which contain the **attributes** that can be modeled using SEPIO.  For select attributes, edges are shown that connect to other types. Attributes in orange are ‘shortcut’ relations that can be used to directly link data that are connected by more than one relationship in a fully normalized model. Attributes with asterisks (*) are those that have sub-properties in the underlying SEPIO ontology, which can be used as specializations of their indicated parent when a more precise relationship is desired.  </sup>

The information model provides a guide for implementers to understand the overall model, and identify which elements and patterns will be included in defining a ‘SEPIO Profile’ for their particular application. In this way it helps to bridge the gap between the conceptual model implemented in the ontology, and formal schema specifications that will support data representation and validation. Note that the SEPIO framework is built to support incremental expressivity, where different profiles can create simple or complex models depending on application and data requirements. The provision of shortcut relations,* *which can be used to directly link data that are connected by more than one relationship in a fully normalized model is one of several mechanisms that supports this flexibility. For more on this topic see  here (LINK), and explore the GO Annotation Profiles of varying complexity documented here (LINK).

### 3. SEPIO Profiles

SEPIO Profiles are subsets of the maximal information model that are customized to support a particular application or use case. Creation of a SEPIO Profile typically involves selecting the relevant types, attributes, and modeling patterns from the maximal model, defining desired cardinality constraints, creating value sets for certain attributes using the SEPIO value set model (LINK), and in many cases extending the model with domain specific specializations of core types or attributes.  Such specializations to the data model should be paralleled by ‘upstream’ extensions to the ontology to define OWL representations of corresponding classes or properties.  SEPIO provides a specific framework for implementing and managing such core ontology extensions (LINK).

A relatively simple SEPIO Profile that we generated for representing Gene Ontology (GO) Annotation data is shown in Figure 3. It uses only the types and attributes required for representing evidence and provenance information provided in this well-known dataset, which holds assertions of gene function. It defines specific cardinality constraints on each attribute, and proposes value sets to control data values for certain attributes.  A more detailed characterization of this exemplar SEPIO Profile, along with examples of GO data, can be found here (LINK).

<sup> **Figure 3: A UML diagram for a SEPIO Profile to represent GO Annotation data.** Note the refined cardinality constraints, and the "code" data type indicates values taken from a specific value set that is indicated between stereotype symbols (<< >>).  Note the use of the isEvidenceWithSupportFrom ‘shortcut’ relation (orange) to directly link evidence lines to ‘supporting entities’ in this profile - required because the GO dataset does not describe objects needed to populate the fully normalized model. </sup>

	

SEPIO Profiles created and documented in this way can be shared and re-used by different communities or applications that wish to represent the same type of data. For example, ClinGen has defined a SEPIO profile for representing ACMG-Guideline based Variant Pathogenicity Interpretations (LINK), that can be used in any application to represent this type of data.  Informal guidelines for defining a SEPIO Profile can be found here (LINK), and a more formal Standard Operating Procedure and set of supporting standards and tools will be provided in the future.

### 4. Formal Schema Implementations

A given SEPIO Profile can take multiple concrete forms. Application of a Profile in practice will  require implementation of the profile in a formal schema language such as JSON schema or ShEx, that can support automated data creation and validation.  Formal schema will define cardinality constraints to meet specific application requirements, and can choose to reuse, extend, or define new value sets for attributes with a "code" data type in the Information Model.  As part of its value set framework, SEPIO will soon provide a mechanism for documenting and sharing value sets in a central catalog to facilitate reuse across applications. 

The ClinGen SEPIO Profile for ACMG Variant Interpretations provides an example of a JSON-LD schema (LINK)  that implements the profile described informally here (LINK), and is being used in several ClinGen information systems. For such profiles that are formalized using JSON-LD, mappings between schema elements and SEPIO ontology terms can be captured in LD-context files, allowing SEPIO-compliant RDF representations to be automatically derived from JSON data.

A formal reference implementation created by SEPIO developers is forthcoming.

------------------------------------

## Exemplar Representations of the ‘Evidence Line’ Type

Implementing a data model using the SEPIO framework will require representations of domain concepts using different formalisms across different levels of the modeling framework.  Figure 4 below illustrates the differences in expressivity and scope of representations of the Evidence Line type at the level of the SEPIO Ontology, the SEPIO Information Model, a particular SEPIO Profile, and a formal schema implementation.
 

**Figure 4: Representations of ‘Evidence Line’ across the SEPIO Framework.** 
TO DO

