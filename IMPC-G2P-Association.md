The International Mouse Phenotyping Consortium ([IMPC](http://www.mousephenotype.org/)) database holds G2P Association as reported by centrally-coordinated phenotyping efforts. Phenotyping pipelines follow standardized workflows and reporting tools, resulting in rich and consistent evidence and provenance metadata. 
  
IMPC provides the following types of provenance and evidence information for its G2P claims:
- Values for primary phenotyping measurements
- Values of various statistical calculations and confidence scores (e.g. standard error, p-values, effect sizes) 
- Coded representations of experimental methods and parameters they measure
- The centers that performed studies generating phenotype data used as evidence for G2P claims

This IMPC example is provided to illustrate how SEPIO handles reporting of detailed experimental Evidence Items, and provides a scenario where these items are organized into multiple Evidence Lines that are used to support a single G2P claim.

Our exemplar Assertion states that _"The ndr2<sup>tf219/tf219</sup>;shha<sup>Df(Chr07)t4/Df(Chr07)t4</sup> genotype causes a decreased size otolith phenotype."_   This Assertion was made by a ZFIN curator based on evidence reviewed from a single publication reporting morphological assays showing the ears of zebrafish with this genotype to have abnormally small auditory otic vesicles relative to wild-type fish. 
  
In the SEPIO model, the **Assertion** is supported by two **Evidence Lines** typed as instances of the 'mutant phenotype evidence' ECO class. Data values representing **Evidence Items** are organized under the **Evidence Line** they support. The **Evidence Line** and **Evidence Items** are linked to an node representing an **Experimental Study**, which anchors a description of the type of procedure that generated them, and the organization that performed it.   



**Graph Description:**
- The RDF data depicted above was created by the [Monarch Initiative](https://monarchinitiative.org/) ETL pipeline.  
- Each node in the graph represents an instance (i.e. an OWL individual) with its IRI (and a label where applicable) shown in bold, and its type IRI and label shown non-bolded below. 
- IRIs are shown as compact CURIEs (link), whose prefix expansions are shown below.  
- Instance IRIs are based on existing identifier systems where possible (e.g. IMPC, IMPRESS). Where no such identifiers exist for a node, it is treated as an anonymous individual (i.e. 'blank node'), or given a hash-based IRI in the Monarch namespace.  
  
  
**Prefix Expansions:**  
- MONARCH: http://www.monarchinitiative.org/MONARCH_  
- SEPIO: http://purl.obolibrary.org/obo/SEPIO_  
- DC: http://purl.org/dc/elements/1.1/  
- SIO: http://semanticscience.org/resource/SIO_  
- IMPC: http://www.mousephenotype.org/data/genes/
- GENO:  http://purl.obolibrary.org/obo/GENO_
- STATO: http://purl.obolibrary.org/obo/STATO_> 
- FOAF: http://xmlns.com/foaf/0.1/> .
- IMPRESSparam: https://www.mousephenotype.org/impress/parameterontologies/
- OBI: http://purl.obolibrary.org/obo/OBI

 
-------------

**A Note on Assertion Semantics:**   
The meaning of the Assertion in the graph above is described only in a free-text annotation, but various approaches can be taken to formally represent Assertion semantics. SEPIO leaves such modeling choices to the implementer. In the Monarch Initiative dataset,  Assertion semantics are represented using the [OBAN](https://github.com/EBISPOT/OBAN) model, which reifies an RDF triple that formally expresses the meaning expressed in an Assertion as a node in the graph. The node, which OBAN calls an 'Association', represents a Proposition can be linked to any number of Assertions that put it forth, and to any number of Evidence Lines that support or refute it. See the page [here] for further discussion of this topic, including a depiction of how Monarch uses SEPIO and OBAN models to formalize the semantics of the ZFIN Assertion above.
