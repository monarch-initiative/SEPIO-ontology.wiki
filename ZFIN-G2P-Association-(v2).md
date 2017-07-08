The Zebrafish Information Network ([ZFIN](http://zfin.org/)) is a curated knowledgebase that curates genotype-to-phenotype (G2P) associations from the literature. ZFIN provides the following types of evidence and provenance and evidence information for G2P claims:
 - An `ECO code` indicating the type of evidence used to support the claim.
 - The `publication` that reported the curated evidence.
 - The `figure` from this publication that reports relevant evidence.

The exemplar Assertion states that _"The ndr2<sup>tf219/tf219</sup>;shha<sup>Df(Chr07)t4/Df(Chr07)t4</sup> genotype causes a decreased size otolith phenotype."_   This Assertion  was made by a ZFIN curator based on evidence reviewed from a single publication reporting morphological assays showing the ears of zebrafish with this genotype to have abnormally small auditory otic vesicles relative to wild-type fish. 

--------

**Table 1: Evidence and Provenance 'Metadata' for this Assertion and its Representation in SEPIO.**

| Metadata Type | Description | Example Value | SEPIO Representation |
|------|-------------|-------|---------------------|
| Asserting agent | the agent making the assertion | ZFIN organization | linked directly from Assertion node |  
| ECO Code | used to indicate the type of evidence used to support the claim | ECO:0000059 ('experimental evidence') | the ECO class is used to type an Evidence Line individual |
| Published data figure | a figure holding data used as evidence | ZDB-FIG-100402-3 (Figure 7 from Hammond et al. 2003) | an Evidence Item that supports an Evidence Line |
| Publication | a journal article that reports evidence and its provenance | PMID:12588855 (Hammond et al .2003) | a _supporting reference_ for the Evidence Line, that _describes_ the evidence |

-------------


| <sub>Metadata Type</sub> | <sub>Description</sub> | <sub>Example Value</sub> | <sub>SEPIO Representation</sub> |
|----------|----------------|-------|---------------------|
| <sub>Asserting agent</sub> | <sub>the agent making the assertion</sub> | <sub>ZFIN organization</sub> | <sub>linked directly from Assertion node</sub> |  
| <sub>ECO Code</sub> | <sub>used to indicate the type of evidence used to support the claim</sub> | <sub>ECO:0000059 ('experimental evidence')</sub> | <sub>the ECO class is used to type an Evidence Line individual</sub> |
| <sub>Published data figure</sub> | <sub>a figure holding data used as evidence</sub> | <sub>ZDB-FIG-100402-3 (Figure 7 from Hammond et al. 2003)</sub> | <sub>an Evidence Item that supports an Evidence Line</sub> |
| <sub>Publication</sub> | <sub>a journal article that reports evidence and its provenance</sub> | <sub>PMID:12588855 (Hammond et al .2003)</sub> | <sub>a _supporting reference_ for the Evidence Line, that _describes_ the evidence</sub> |


--------

**Figure 1: The SEPIO RDF Representation of the Example ZFIN Assertion**
![zfin cmap](https://user-images.githubusercontent.com/5184212/27982506-d49a4386-6357-11e7-9c7f-5021847444c3.jpg)

The RDF data depicted above was created by the [Monarch Initiative](https://monarchinitiative.org/).  
Each node in the graph represents an instance (i.e. an OWL individual) with its IRI (and a label where applicable) shown in bold, and its type IRI and label shown non-bolded below.  
IRIs are shown as compact CURIEs (link), whose prefix expansions are shown below.  IRIs are based on existing identifier systems where possible (e.g. PMID, ZFIN).   
Where no such identifiers exist for a node, it is treated as an anonymous individual (i.e. 'blank node'), or given a hash-based IRI in the Monarch namespace.  

**Prefix Expansions:**  
MONARCH:  http://www.monarchinitiative.org/MONARCH_  
SEPIO: http://purl.obolibrary.org/obo/SEPIO_  
DC: http://purl.org/dc/elements/1.1/  
SIO: http://semanticscience.org/resource/SIO_  
PMID: http://www.ncbi.nlm.nih.gov/pubmed/  

**A Note on Assertion Semantics:** The meaning of the Assertion in the graph above is described only in a free-text annotation, but various approaches can be taken to formally represent Assertion semantics. SEPIO leaves such modeling choices to the implementer.  In the Monarch Initiative dataset,  Assertion semantics are represented using the [OBAN](https://github.com/EBISPOT/OBAN) model, which reifies an RDF triple that formally expresses the meaning expressed in an Assertion as a node in the graph. The node, which OBAN calls an 'Association', represents a Proposition can be linked to any number of Assertions that put it forth, and to any number of Evidence Lines that support or refute it. See the page [here] for further discussion of this topic, including a depiction of how Monarch uses SEPIO and OBAN models to formalize the semantics of the ZFIN Assertion above.
