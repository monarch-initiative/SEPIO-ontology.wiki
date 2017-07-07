## Source Information
The Zebrafish Information Network (ZFIN) is a curated knowledgebase that provides information about fish genotypes and the phenotypes they cause in this model system. Supporting evidence and provenance information provided by ZFIN includes:  
 - `Asserting agent`
 - `ECO code`
 - `Publication(s)`
 - `Data figures`  
  
## Scenario Description
The example here shows evidence and provenance for a single Assertion that _"The 'ndr2<sup>tf219/tf219</sup>;shha<sup>Df(Chr07)t4/Df(Chr07)t4</sup>' genotype causes a 'decreased size otolith' phenotype."_  
- The `asserting Agent` is the ZFIN organization itself, whose curators reviewed the evidence and created the Assertion.
- The `ECO code` provided is used to type in instance of the single Evidence Line supporting this claim. 
- The `data figure` showing supporting data serves as an Evidence Item that contributes to this line of evidence. 
- The `publication` describing this evidence is captured as a supporting reference for the Evidence Line.
  
**This simple example illustrates how SEPIO concisely represents the minimal level of evidence and provenance information encountered in most curated knowledgebases.**

## SEPIO RDF-Model
The graph below depicts how the [Monarch Initiative](https://monarchinitiative.org/) applies SEPIO in its Linked Data representation of evidence and provenance information provided by ZFIN.
  
![zfin_fig_004](https://user-images.githubusercontent.com/5184212/27942785-9e4b3e80-628e-11e7-84cb-774d43c8fdb9.jpg)
  
### Diagram and Modeling Conventions
- The root Assertion for which evidence and provenance is described is in BLUE. Evidence Line(s) are in GREEN, and Information serving as Evidence Items are in BROWN.
- The Proposition put forth by the root Assertion is formally represented in the encapsulated triple/subgraph at the top of the diagram, and informally described as free-text in the dc:description hanging from the Assertion itself. 
- Any number of reification approaches could be used to represent this Proposition as a node in the graph. For example, the Monarch Initiative linked data uses the [OBAN](https://github.com/EBISPOT/OBAN) reification model.
- Node IRIs are shown as compact CURIEs (link), whose prefix expansions are shown below. Monarch uses existing identifiers and IRIs are used where provided, creates anonymous or skolemized nodes where  no existing identifier or IRI exists, and in a few cases creates IRIs in its own namespace (e.g. for things like Assertions and Evidence Lines).
