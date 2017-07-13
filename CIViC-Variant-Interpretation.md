The [Clinical Interpretations of Variants in Cancer (CIViC)](https://civic.genome.wustl.edu/home) database is a crowd-sourced database that curates evidence from the literature that support or refute cancer variant interpretations - i.e. assertions about the clinical relevance of genetic variants to cancer. Four categories of variant interpretations are captured in CIViC: 
- **Diagnostic:** claims that a variant is statistically associated with a particular type of cancer
- **Predictive:** claims that a variant confers sensitivity or resistance to a treatment of a particular cancer
- **Prognostic:** claims that a variant impacts disease progression, severity, or patient survival
- **Predisposition:** claims that a variant increases likelihood of developing a particular cancer

CIViC curators generate "evidence statements" that present specific Study Findings as putative lines of evidence for or against a particular variant interpretation.  While the actual data support these Findings is summarized only as free text, CIVic provides some structured evidence and provenance information:
- The **publication** from which the evidence statement was curated
- An **evidence level** indicating the type and significance of the study that generated the evidence 
- A **trust rating** reflecting the quality of the evidence the curated Finding provides
- The **agents** and **dates** of contributions to evidence statements across its lifecycle (as it is submitted, accepted, modified, and reviewed in the system). 

The exemplar Assertion is a 'Predictive' interpretation  that states _"The BRAF V600E variant correlates with sensitivity of colorectal cancer to  combination therapy with Vemurafenib + Panitumumab"_. This variant interpretation was made by CIViC curators based on there being at least one evidence statement reporting a Study Finding that supports it - here a case report describing a colorectal cancer patient with this variant who responded to this particular treatment. However, there is also an Evidence Statement that **does not support** the variant interpretation, based on a Finding from a 12-pateint clinical study reporting the majority of subjects failed to respond to this treatment. 

This example illustrates how SEPIO models conflicting lines of evidence for a particular claim, and assertions about the strength of support offered by a particular Evidence Line. It also highlights the distinction between statements that represent Study Findings and those representing evidence-based Assertions.

In the SEPIO model, the main **Assertion** is linked to two **Evidence Lines** - one _supporting_ the proposition it puts forth and one _disputing_ it. The asserted strength of each **Evidence Line** is captured using scores from CIViC's '5-star' system. Each CIViC evidence statement is represented as a **Study Finding**, and linked to the type of study that generated it, and the **Publication** that described it. Finally, SEPIO can represent the various contributions made by curators to the evidence statement - shown here for the curator who initially accepted the statement into the system.

![civic-example](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/Wiki%20Docs/Images/civic-example.jpg)
View raw image [here](https://github.com/monarch-initiative/SEPIO-ontology/blob/master/docs/Wiki%20Docs/Images/civic-example.jpg).

**Graph Description:**
- The RDF data depicted above was created by the [Monarch Initiative](https://monarchinitiative.org/) ETL pipeline.  
- Each node in the graph represents an instance (i.e. an OWL individual) with its IRI (and a label where applicable) shown in bold, and its type IRI and label shown non-bolded below. 
- IRIs are shown as compact CURIEs (link), whose prefix expansions are shown below.  
- Instance IRIs are based on existing identifier systems where possible (e.g. IMPC, IMPRESS). Where no such identifiers exist for a node, it is treated as an anonymous individual (i.e. 'blank node'), or given a hash-based IRI in the Monarch namespace.  
  
  
**Prefix Expansions:**  
- MONARCH:  http://www.monarchinitiative.org/MONARCH_
- RO: http://purl.obolibrary.org/obo/RO_
- PMID: http://www.ncbi.nlm.nih.gov/pubmed/
- FOAF: http://xmlns.com/foaf/0.1/
- CIVIC-variant: http://civic.genome.wustl.edu/links/variants/
- CIVIC-evidence: http://civic.genome.wustl.edu/links/evidence/
- CIVIC-drug: http://civic.genome.wustl.edu/links/drug/ 
- CIVIC-agent: http://civic.genome.wustl.edu/links/agent/ 


------------

**A Note on Assertion Semantics:**   
The meaning of the Assertion in the graph above is described only in a free-text annotation, but various approaches can be taken to formally represent Assertion semantics. SEPIO leaves such modeling choices to the implementer. In the Monarch Initiative dataset,  Assertion semantics are represented using the [OBAN](https://github.com/EBISPOT/OBAN) model, which reifies an RDF triple that formally expresses the meaning expressed in an Assertion as a node in the graph. The node, which OBAN calls an 'Association', represents a Proposition can be linked to any number of Assertions that put it forth, and to any number of Evidence Lines that support or refute it. See the page [here] for further discussion of this topic, including a depiction of how Monarch uses SEPIO and OBAN models to formalize the semantics of the CIViC Assertion above.
