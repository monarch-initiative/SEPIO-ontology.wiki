In collaboration with SEPIO developers, the ClinGen Data Model Working Group created a SEPIO Profile to support creation and exchange of Variant Pathogenicity Interpretations, as produced using the American College of Medical Genetics (ACMG) [Guidelines](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf). Technical documentation about this model can be found on the ClinGen Variant Interpretation [website](http://dataexchange.clinicalgenome.org/interpretation/). Below we briefly review the SEPIO Framework, describe the scope and domain of the ClinGen ACMG Interpretation Profile, and detail how this profile extends the core SEPIO Ontology and Information Model.  
  
**Prerequisite reading** for this page includes: [The SEPIO Framework](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework) (required); The SEPIO Ontology (recommended); Creating SEPIO Profiles (recommended); and The SEPIO Value Set Model (recommended).

 ------------------

# I. Background

## The SEPIO Framework

SEPIO is an ontology-based modeling framework  for representing scientific assertions and the evidence and provenance supporting them. It is comprised of four main components:

1. The **SEPIO Ontology** is a computable, open-world domain model encoded in the OWL description logic language.
  
2. The **SEPIO Information Model** provides an informal specification for how the terms and design patterns defined in the SEPIO ontology can be applied as a closed-world model for structuring data.
  
3. **SEPIO Profiles** are subsets of the full information model that are customized to support a particular application or use case.
  
4. **Schema Implementations** are formal specifications of a SEPIO profile that are encoded in a computable modeling language (e.g. [JSON schema](http://json-schema.org/), [ShEx](https://www.w3.org/2001/sw/wiki/ShEx)), and defined to support specific application requirements.

Additional information about these components of the framework can be found [here](https://github.com/monarch-initiative/SEPIO-ontology/wiki/The-SEPIO-Framework).

 

## Variant Pathogenicity Interpretations

Variant Pathogenicity Interpretations are assertions about the causal relationship between a sequence variant and a genetic condition. For example, an assertion that the GLA gene variant [NM_000169.2(GLA):c.639+919G>A](https://www.ncbi.nlm.nih.gov/clinvar/RCV000154318/) is pathogenic for Fabry Disease, or that the BRCA1 gene variant [NM_007294.3(BRCA1):c.5572A>C](https://www.ncbi.nlm.nih.gov/clinvar/RCV000191157/) is benign for Familial Breast-Ovarian Cancer.  Due to the inherent complexity of establishing variant-disease relationships, these assertions rely on nuanced interpretation of diverse types of evidence, and it is not uncommon for experts to reach conflicting conclusions about a variant's pathogenicity ([ref](https://www.sciencedirect.com/science/article/pii/S0002929716300593)). This is problematic, given direct applications of this knowledge in patient care, where it is increasingly used to inform diagnosis and management of disease. 

The [ACMG Interpretation Guidelines](https://www.acmg.net/docs/standards_guidelines_for_the_interpretation_of_sequence_variants.pdf) were defined in 2015 to improve the rigor and consistency of variant pathogenicity interpretations. They provide a structured reasoning framework for identifying and weighting individual lines of evidence, and combining them to reach a final conclusion. The guidelines define 28 criteria representing different types of evidence relevant to the pathogenicity of a variant. The criteria are evaluated using diverse types of data, including population frequency data, computationally and predictive data, functional data, segregation data, de novo allele data, and allele context data. For example, the PM2 criteria describes lines of  evidence based on population data, which offer moderate (M) support for pathogenicity (P), and is 'met' if a variant is absent in databases cataloging variants found in control populations. The BS3 criteria is based on functional data, and offers strong (S) support for a benign (B) interpretation if well established studies show no deleterious effect on protein function. The outcomes of one or more of these 'criterion assessments' are combined according to an ACMG rule set to arrive at one of five possible classifications for a given variant: pathogenic (P), likely pathogenic (LP), benign (B), likely benign (LB), or variant of  uncertain significance (VUS). For example, a benign classification can be reached if one benign stand alone criteria is met, or if two or more benign strong criteria are met.
  
## The ClinGen Use Case

[ClinGen](https://www.clinicalgenome.org/) is an international consortium that develops resources for defining the clinical relevance of genes and variants for use in precision medicine and research.  Central to these efforts is support for the creation and exchange of variant interpretations between clinical and research systems. ClinGen has developed a suite of tools for  creating, evaluating, and sharing variant pathogenicity interpretations generated using the ACMG Guidelines, including detailed evidence and provenance information described in terms of ACMG concepts. The SEPIO profile they have developed is formally implemented as a JSON-LD schema (LINK), and used to support exchange of this rich variant pathogenicity interpretation data between various systems in the ClinGen ecosystem. 

-----------------

# II. The ClinGen ACMG Profile

The ClinGen ACMG Profile extends the core SEPIO model to support domain-specific data types and value sets required for modeling the ACMG interpretation workflow. Below we describe key components of this Profile and how they were created.

### 1. Conceptual Mapping 
Concepts in the ClinGen ACMG data were initially mapped to elements of the SEPIO Information Model. This alignment process helped to identify the subset of types and attributes in the information model required to represent ClinGen data, and where extensions would be required to accommodate domain or application specific concepts. Many native ClinGen concepts mapped cleanly onto concepts in the SEPIO model, while other mappings required recasting of ClinGen data structures in terms of SEPIO constructs. Figure 1 highlights only a high-level view of the SEPIO concepts that were required for representing ClinGen Variant Interpretation data. 
  
<sup> **Figure 1:** High-level concepts and relationships in the SEPIO model, with those required for modeling ClinGen data highlighted in orange. </sup>
 
Note that the ClinGen model implements a 'Reified Contribution' (LINK) approach that SEPIO defines as an alternative to the default "Direct Contribution' modeling pattern. This alternative pattern best supported ClinGen requirements for more detailed representation of how agents contribute to particular assertions of lines of evidence .  In this approach a 'Contribution' object captures the part played by a particular agent in the creation or modification of a particular artifact, including the timing and specific roles an agent played in making a contribution.  
  
### 2. Ontology Extension
SEPIO is a domain-agnostic model that lacks domain specific concepts or commitments. A given SEPIO Profile must extend the core ontology to define any domain- or application- specific concepts it requires. These are initially implemented as new ontology terms that 'specialize' core SEPIO classes and properties. These terms live in a separate file that imports the core SEPIO Ontology, to generate a profile-specific 'ontology extension'. Ontological representation of domain-specific concepts is an important prerequisite for their use in defining a SEPIO Profile, as all *types* and *attributes* defined in a data model must be based on corresponding *classes* and *properties* in a supporting ontology. 

In order to represent key aspects of the Variant Interpretation domain and ACMG Framework, the ClinGen Profile defined several extensions to the SEPIO ontology as specializations of core SEPIO classes. For example, 'Variant Pathogenicity Interpretation' and 'Criterion Assessment' are implemented as subclasses of SEPIO:Assertion (Figure 2A). Additional extensions are created to represent 'domain entities' that variant interpretations and their evidence are about - e.g. Alleles, Phenotypes, Genetic Conditions (Figure 2B). These are depicted as specializations of the root 'Entity' class in SEPIO, but in practice may be implemented as subclasses of more specific SEPIO terms (e.g. 'Person' as a subclass of  'Material Entity', or 'Genotype' as a subclass of 'Information Content Entity'). The ClinGen SEPIO ontology extension provides all terms needed to define the ClinGen ACMG Profile data model.
 

<sup> **Figure 2: ClinGen ACMG Ontology Specializations.** Core SEPIO Classes are in light orange, and specializations in dark orange boxes. (A) Specializations of core SEPIO concepts. The 'Statement' class is extended with specific types that will serve as evidence in the ClinGen Model - so these Statement subclasses can be seen as specializing the 'Evidence Item' class as well.(B) Specializations defining 'domain entities'. </sup> 

 

### 3. SEPIO Profile Definition
Once source data has been mapped to the SEPIO model and ontology extensions have been implemented, the next step is creating the data model the profile will implement. At a high level, this involves defining the overall shape of the model - including how objects will be connected, and how many 'levels' of evidence it will implement. This is an important consideration given that SEPIO allows for 'evidence graphs' of arbitrary depth, that trace the provenance of a 'target assertion' across multiple levels of evidence based on 'prior assertions' and their respective evidence (LINK).

The ClinGen ACMG Profile defines a multi-level structure as shown in Figure 3. The Criterion Assessment in the middle of the structure serves as a prior assertion in the first level of the model, where it represents an Evidence Item supporting the root Variant Interpretation. This same Criterion Assessment serves as the target assertion in a second level, where it is supported by a second tier of evidence lines.  Note that Evidence Items in the second level are uniformly represented as 'Statements' in the ClinGen model, and more foundational data items supporting these statements are captured within the Statement object - e.g. specific population frequency counts and calculations that support an Allele Frequency Statement. Note also that the structure does allow for additional levels of evidence are created, as there are some ClinGen data records where the Statement serving as evidence in the second level is a prior assertion that has its own trail of evidence information. 
  

<sup> **Figure 3: High-Level Structure of the ClinGen ACMG Profile.** Types representing specializations of core SEPIO classes are in darker orange. </sup> 
 
  
Once the high-level structure of the model is defined, the finer details of the profile can be specified. These include indicating cardinality and data type constraints on attributes, and binding coded attributes to value sets. Figure 4 shows the detailed information model for the ClinGen ACMG Profile, including cardinalities based on ClinGen application requirements, and value sets defined for the ClinGen use case. The model uses a subset of the types and patterns defined in the maximal SEPIO Information Model here (LINK), and the structure matches that defined in Figure 3 above.
 
<sup> **Figure 4: Detailed Structure of ClinGen-ACMG Profile.**  Basic UML notation is used to present data types and their attributes. Value sets bound to attributes are indicated in stereotypes (<< >>). Note that the attribute names shown here may differ slightly in the formal ClinGen schema to reflect application specific preferences, but the underlying identifiers for these attributes is the same. The ClinGen JSON-LD context capture mappings from the ClinGen-preferred labels to the corresponding SEPIO ontology terms.
 
 
### 4. Value Sets

For attributes that take a 'code' as a data type in the Information Model, a Profile can define value sets it will use here. SEPIO provides a Value Set Model (LINK) based on the SKOS framework (LINK), that supports creation of value sets and their implementation within the Profile's ontology extension. Briefly, a particular value set (e.g. the ClinGen 'Allelic Phase Value Set') is implemented in the ontology as an instance of the SEPIO 'Value Set' class. The individual terms comprising a value set (e.g. 'in cis') are implemented as instances of the SKOS Concept class, and linked to their containing value set using the SKOS 'isInScheme' property. Attributes of a value set defined in the SEPIO model include the notion of 'extensibility' (whether the set is closed or can be extended), and links to one or more 'identifier systems' from which terms in the value set can be taken. Figure 5A shows the basic schema for defining value sets in the SEPIO model
 
The ClinGen-ACMG Profile required the creation of [34 value sets] (http://dataexchange.clinicalgenome.org/interpretation/terminologies/), which are implemented in the ClinGen ontology extension using the SEPIO Value Set Model. As an example, Figure 5B shows the model for the 'Allelic Phase Value Set'. This is a 'fixed' value set (i.e. not extensible) that is comprised of just two values taken from the Genotype Ontology (GENO). Note that the valueSetExtensibility attribute itself takes a code for a value, that is drawn from the 'Value Set Extensibility Value Set'.

 
<sup> **Figure 5: SEPIO Value Set Creation**. (A) The schema for the SEPIO Value Set Model. (B) An example of the ClinGen 'Allelic Phase Value Set'. Boxes in grey are individual values from a value set. </sup> 

 
### 5. Formal Schema Implementation
Once a profile is informally specified, it can be implemented as a formal schema to support data creation and validation in a particular application. A given profile can be defined in any number of schema definition languages. ClinGen formalizes its profile as JSON-LD schema, and its applications generate JSON-LD data. An important component of this framework is the ClinGen LD-context file (LINK), which defines mappings between schema elements and ontology terms. This allows SEPIO-compliant RDF graph representations to be automatically derived from ClinGen JSON data. The ClinGen JSON-LD schema is described here (LINK). 


