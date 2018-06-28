In collaboration with SEPIO developers, the ClinGen Data Model Working Group created a SEPIO Profile to support creation and exchange of  "Variant Pathogenicity Interpretations", as produced by using the 2015 American College of Medical Genetics (ACMG) Guidelines ([LINK](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf)). Technical documentation about this model can be found on the ClinGen site here ([LINK](http://dataexchange.clinicalgenome.org/interpretation/)).  Below we briefly review the SEPIO Framework, describe the scope and domain of the ClinGen-ACMG Variant Interpretation Profile, and detail how this profile extends and applies the core SEPIO Ontology and Information Model.  
  
 

 ------------------

# I. Background

## The SEPIO Framework

SEPIO is an ontology-based modeling framework for representing scientific assertions and the evidence and provenance supporting them. It is comprised of three main components that are further described below.

1. The **SEPIO Ontology** represents a computable, open-world domain model encoded in the OWL description logic language.

2. The **SEPIO Informal Information Model** provides an informal specification for how the terms and design patterns defined in the ontology can be applied as a closed-world model for structuring data.

3. **SEPIO Profiles** are subsets of the full information model that are customized to support a particular application or use case, through implementation in a formal schema language.

4. **Schema Implementations**  are formal specifications of a SEPIO profile that are encoded in a computable modeling language (e.g. JSON schema, ShEx), and defined to support specific application requirements.

Additional Information about these components of the framework can be found here (LINK).

 

## Variant Pathogenicity Interpretations

Variant Pathogenicity Interpretations are assertions about the causal relationship (or lack thereof) between a sequence variant and a genetic condition. For example, an assertion that the GLA  gene variant "NM_000169.2(GLA):c.639+919G>A" is pathogenic for Fabry Disease ([LINK](https://www.ncbi.nlm.nih.gov/clinvar/RCV000154318/)), or the BRCA1 gene variant  "NM_007294.3(BRCA1):c.5572A>C" is benign for Familial Breast-Ovarian Cancer ([LINK](https://www.ncbi.nlm.nih.gov/clinvar/RCV000191157/)).   Due to the inherent complexity of the variant-disease relationship, these assertions rely on nuanced interpretation of diverse types of  evidence to arrive at a final interpretation, and it is not uncommon for experts to reach conflicting conclusions about a variant's pathogenicity (REF CSER).  This is problematic, given direct applications of this knowledge in research and patient care, where it is increasingly used to inform diagnosis and management of disease. 

To facilitate rigor and consistency in performing these interpretations, the **2015 ACMG Guidelines** ([LINK](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf)) provide a structured reasoning framework for identifying and weighting individual lines of evidence, and combining them to reach a final conclusion. The guidelines define **28 criteria** representing different lines of evidence relevant to the pathogenicity of a variant.  Each criteria has default **direction** (i.e. whether it supports pathogenic vs benign interpretation) and **strength** (e.g. stand alone, very strong, strong, moderate, supporting). The criteria are evaluated using diverse types of data as evidence, including population frequency data, computationally and predictive data, functional data, segregation data,  de novo allele data, and allele context data. For example, the **PM2 criteria** is based on population data, which offers moderate (M) support for pathogenicity (P), and is 'met' if a variant is absent in databases cataloging variants found in control populations. The **BS3** criteria is based on functional data, and offers strong (S) support for a benign (B) interpretation if well established studies show no deleterious effect on protein function. 

 

The outcomes of one or more of these **Criterion Assessments** are combined according to an ACMG rule set to arrive at one of five possible classifications for a variant: pathogenic (P), likely pathogenic (LP), benign (B), likely benign (LB), or variant of  uncertain significance (VUS). For example, one way a **benign** classification is reaches is if **one benign stand alone** criteria is met, and another is if **two or more benign strong criteria** are met. A complete picture of the ACMG framework of criteria, evidence types, and interpretation rules for  can be found in Figures X and Y of the publication (LINK).

 

## The ClinGen Use Case

ClinGen ([LINK](https://www.clinicalgenome.org/)) is an international consortium that develops resources for defining the clinical relevance of genes and variants for use in precision medicine and research.  Central to these efforts is support for the creation and exchange of variant interpretations between clinical and research systems. ClinGen has developed a suite of tools for  creating, evaluating, and sharing variant pathogenicity interpretations generated using the ACMG Guidelines, including detailed evidence and provenance information described in terms of ACMG concepts. The SEPIO profile they have developed is formally implemented as a JSON-LD schema (LINK), and used to support exchange of this rich variant pathogenicity interpretation data between various systems in the ClinGen ecosystem. It applies extends the core SEPIO model to support the central data types defined in the ACMG framework.

-----------------

# II. The ClinGen ACMG Variant Interpretation' Profile

The ACMG Variant Interpretation Profile was created by first aligning ClinGen's data with concepts and structures in the core SEPIO information model, and then defining extensions to this core model to accommodate domain-specific data types required for modeling the ACMG interpretation workflow. This process can be broken down into **six high-level tasks** - described as a linear workflow below, but which in practice proceed iteratively where each task can inform requirements for others.

  

### 1. Conceptual Alignment with the SEPIO Information Model 

Data types and relationships represented in the ClinGen data were mapped to elements of the SEPIO Model, to identify a subset needed to represent this source data. This includes an assessment of what SEPIO types and attributes would be needed to express the native ClinGen data, and where possible extensions would be required to accommodate domain or application specific concepts. The maximal SEPIO Information Model (LINK) is particularly useful in this regard, as it describes everything that can be described using the SEPIO Framework. For ClinGen, many native concepts in their data mapped cleanly onto SEPIO types and attributes, while other mappings required recasting of ClinGen data structures in terms of the SEPIO model. **Figure 1** highlights the high-level SEPIO concepts that were ultimately deemed necessary for representing ClinGen Variant Interpretation data. a more granular view of the attributes and structure of the ClinGen profile will be presented in Figure 3 below).

 

<sup> **Figure 1:** High-level concepts and relationships in the SEPIO model, with those required for modeling ClinGen data highlighted in orange. </sup>

 

Note  that the ClinGen model chose to implement the 'reified contribution' approach that SEPIO defines to allow more detailed descriptions of how an agent contributes to a particular artifact - in contrast to the primary 'direct contribution' approach shown in other parts of the documentation. Here a 'Contribution' object is created that represents the part played by a particular agent in the creation or modification of an artifact, and used to capture the time, place, and specific roles an agent played in making a contribution. As described here (LINK ) this is one of a few areas where SEPIO supports alternative modeling patterns to provide flexibility for  different use cases.

 

 

### 2. Defining Domain-Specific Ontology Specializations

Domain-specific concepts required for the ClinGen use case were next added to the SEPIO ontology as specializations of its core terms. Implementing such specializations in the ontology is an important pre-requisite for their use in defining a data model, as a core tenet of the SEPIO framework is that *types* and *attributes* in a profile are based on corresponding *classes* and *properties* in a SEPIO ontology. 

 

**Figure 2A** shows specializations that define more specific subtypes of core SEPIO classes that are relevant for the domain of discourse. For example, two specific subclasses of 'Assertions' and three specific subclasses of 'Methods' described in the ClinGen ACMG model. **Figure 2B** shows extensions that represent 'domain entities' - entities in the domain of discourse that variant interpretations and their evidence are about. These are depicted as specializations of the root 'Entity' class in SEPIO, but in practice may be implemented as subclasses of more specific SEPIO terms (e.g. 'Person' as a subclass of  'Material Entity', or 'Genotype' as a subclass of 'Information Content Entity'). Once these are defined in the ontology, they can be used to build a SPEIO Profile data model.

 

 

<sup> **Figure 2:** ClinGen-ACMG Specializations. Core SEPIO Classes are in light orange, and specializations in dark orange boxes. *Note also that the 'Statement' class is extended with specific types that will serve as evidence in the ClinGen Model - so these Statement subclasses can be seen as specializing the 'Evidence Item' class as well. </sup> 

 

### 3. Define Structure of the SEPIO Profile

Following conceptual alignment and implementation of extensions in the SEPIO ontology, the shape of the SEPIO Profile is ready to be defined. This involves connecting the selected types and attributes from the maximal SEPIO Information Model into a structure that will ultimately be implemented as a formal schema to guide data collection and validation for a given application. 

 

**Figure 3** shows this basic structure for the ClinGen-ACMG Profile.  To capture the multi-level framework of assertions and evidence implemented in the ACMG Framework (LINK back to ClinGen page about this), the model exploits the flexibility of SEPIO to represent 'evidence trees' of arbitrary depth that traverse paths of prior assertions used as evidence. For example, the Criterion Assessment in the middle of the structure shown here serves as  a 'prior assertion' in the first level of the model, where it represents an Evidence Item for the root Variant Interpretation. And the same Criterion Assessment serves as the 'target assertion'  in a second level, where it is supported by a second tier of evidence lines. There are even cases in the ClinGen data where

additional levels of evidence are created, as the Statement serving as evidence in in the second level is a prior assertion that has its own trail of evidence information. For example, prior Variant Interpretations are a key type of Evidence Item used to support Criterion Assessments based on the PM3 criterion  (the variant is detected in trans with another pathogenic variant for a recessive condition). These prior interpretations bring along their trail of evidence when plugged into this slot in level two of model, creating a third and fourth level of evidence supported in the target variant interpretation rooting this ClinGen record.

 

 

<sup> **Figure 3: High-level structure of the ClinGen-ACMG Profile.** As before, types representing specializations of core  SEPIO classes are in darker orange. Note that in the ClinGen model, Evidence Items in the second level are represented as 'Statements'. Any more foundational data items supporting them are captured within the Statement object - e.g. specific population frequency counts and calculations that support an Allele Frequency Statement - but these are not shown in the diagram here. </sup> 

 

  

### 4. Define Details of the SEPIO Profile

Once the basic structure of the model is defined, the finer details of  implementation can be specified. These include cardinality and data type constraints on attributes, and what value sets will be used for attributes that take a 'code' as a data type. These design decisions are based on specific requirements of the driving use case or application. The result of this is a SEPIO-based information model scoped for the profile, that can then be implemented as a formal schema in a particular schema language.

 

**Figure 4** shows the information model defined for the ClinGen-ACMG Profile, which they formally implement as a JSON-LD schema in their system. Cardinalities defined here reflect requirements of the ClinGen curation tools that use  the model, but remain consistent with the cardinalities of  the underlying ontological model.  Value Sets supplying codes for certain attributes are indicated, and the task of implementing these value sets within the SEPIO Framework is described in the next section below. The model uses a subset of the types and patterns defined in the maximal SEPIO Information Model here (LINK), and the structure matches that defined in Figure 3 above.

 

<sup> **Figure 4:  The ClinGen-ACMG Profile Information Model.**  Basic UML notation is used to present data types and their attributes. Attributes taking 'code' as their data type are populated by a value from the Value Set indicated in stereotypes (<< >>). For space efficiency, not every attribute linking to another data object is presented as an edge linking to the relevant data type in this figure (e.g. the data type for the isAboutAllele and isAboutCondition attributes in the Criterion Assessment object is shown in the object itself, but not materialized as an edge in the diagram). </sup> 

 

Note that the attribute names shown here match the labels of the SEPIO properties on which they are based, but the names of some may differ slightly in the formal ClinGen schema to reflect application specific preferences. What matters is that the underlying identifiers for these attributes is the same, and a JSON-LD context file will capture mappings from the ClinGen-preferred labels in their JSON schema, to the corresponding SEPIO ontology terms.

 

 

### 5. Define Value Sets

For attributes that take a 'code' as a data type in the Information Model, a Profile should define value sets it will use here. SEPIO provides a Value Set Model based on the SKOS framework (LINK), that supports creation of value sets using existing terminologies, and implementation of these value sets within the ontology extension supporting a particular profile.  Briefly, a SEPIO:Value Set class is defined as a subtype of SKOS:ConceptScheme, and particular value sets (e.g. the ClinGen 'Allelic Phase Value Set') are implemented as individual instances of this SEPIO:Value Set class. The individual terms comprising these value sets (e.g. GENO:0000131 'in cis') are implemented as instances of SKOS:Concept, and linked to their container value set using the SKOS:isInScheme property. Value set attributes defined in the SEPIO model include the notion of 'extensibility' (whether the set is closed or can be extended), and a link to one or more 'identifier systems' from which terms in the value set are allowed. Go here (LINK) for more details on the SEPIO Value Set Model.

 

 The ClinGen-ACMG Profile required the creation of 34 value sets (LINK), which are implemented using the SEPIO Model. **Figure 5A** shows the basic schema for defining value sets in the SEPIO model. **Figure 5B** lists the value sets created for the ClinGen-ACMG Profile, as instances of the SEPIO Value Set class.  **Figure 5C** shows an example of a particular value set implemented in SEPIO for the ClinGen-ACMG Profile (the 'Allelic Phase Value Set'). This is a fixed value set (not extensible) that is comprised of just two values taken from the Genotype Ontology (GENO).  Note that the valueSetExtensibility attribute itself takes a code for a value, that is drawn from the'Value Set Extensibility Value Set'.

 

 

<sup> **Figure 5:** The SEPIO Value Set Model schema, and an example of the ClinGen 'Allelic Phase Value Set'. Boxes in grey are individual values from a value set. </sup> 

 

 

### 6. Implement Formal Schema

Chose a schema language to formalize the profile as a computable model that will support data creation and validation in your application.

 

TO DO

---------------

_Prerequisites:_  
<sup> 1. The SEPIO Framework (required), 2. The SEPIO Ontology (recommended), 3. Creating SEPIO Profiles (recommended), 4. The SEPIO Value Set Model (recommended) </sup>
