**_NOTE - THIS PAGE STILL UNDER DEVELOPMENT.  FINAL TEXT COMING SOON_**

--------------

![sepio-wiki_017](https://user-images.githubusercontent.com/5184212/28137596-bcb8a5f6-6702-11e7-8173-4584b5dbb730.jpg)

**Definition:** An Evidence Line`represents an independent and meaningful argument for or against a particular Proposition 

**Supertypes:** `Information Content Entity`

**Subtypes:**  `Experimental Evidence`, `Mutant Phenotype Evidence`, `Author Statement`, `Sequence Similarity Evidence`, `Allele Frequency Evidence`, . . .

**Description**:  
Implicit in the act of formulating an evidence-based Assertion is the cognitive task of organizing pertinent information into distinct arguments for or against the Proposition it puts forth. This level of organization is a key function served by Evidence Lines in a SEPIO model, which enable representation of the way in which information is used as evidence. Specifically, Evidence Lines capture the **discrete arguments** to which individual Evidence Items contribute, and provide an anchor for describing the **direction** (does it support or refute), and the **strength** (does it provide weak or strong support) each argument makes. These features support critical [Use Cases] related to computational evaluation of Assertions, which rely on an ability to estimate the quantity, quality, diversity, and concordance of evidence supporting them.

The semantics and structure of the core SEPIO model directly reflect the implicit cognitive tasks that are performed in the process of making evidence-based assertions. These include: (1) the organization of evidence information into separate, meaningful arguments; (2) the evaluation of these arguments to determine the direction and strength of support they provide for a particular proposition; and (3) the combined assessment of these arguments to make a final assertion expressing belief (or not) in this proposition. By capturing these perspectives, SEPIO enables assessment of the overall **quantity**, **quality**, **diversity**, and **concordance** of evidence for a particular claim - key features that support computational approaches for evidence and provenance-based evaluation [6].

**Example:**  
Consider the proposition that _"Inactivating mutations in the human Leptin receptor (Lepr) gene contribute to Diabetes"_.  The argument made by a finding that Lepr1 KO mice exhibit lower blood glucose levels than matched WT controls could represent one Evidence Line supporting this proposition. The argument made by the finding that exposure of WT mice to a Lepr receptor antagonist caused insulin insensitivity would represent a separate Evidence Line supporting the proposition.  Note  that these findings exist independently of their use as evidence, and the Evidence Lines above would come into existence only when an Agent interprets them it as independent, meaningful arguments for the proposition.  It is up to an Agent to evaluate the strength of each Evidence Line, and whether their combined weight would justify making an Assertion that puts forth the proposition as true.

## Scope and Usage
Evidence Lines are more than the sum of their parts - they represent a particular perspective on  information that describes its interpretation and use as it is used as evidence. This confers additional meaning and import above and beyond what is represented by the Evidence Item(s) alone. So an Evidence Line comprised of a single Assertion is not equivalent to the Assertion itself - it has additional qualities such as the strength of support it provides for its target Assertion, and is contextualized by a provenance that describes who evaluated it, how, and when. 
A more in depth treatment of Evidence Lines in the SEPIO model can be found [here]. A diverse set of examples of how SEPIO Evidence Lines are applied in practice can be found [here]. 
  
SEPIO contains an extensible set of more specific Evidence Line classes, seeded initially from terms in the Evidence and Conclusion Ontology (ECO) which it considers subtypes of Evidence Line. The majority of these classes are defined based on the type of data comprising the Evidence Line or the methodology employed in generating this data (e.g. Allele Frequency Evidence, Mutant Phenotype Evidence).

## Attributes
Evidence Line inherits from Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|_has_evidence_item_ | Evidence Item | 1..m | The individual information entities (Evidence Items) that support the argument the Evidence Line represents. |
|_has_supporting_activity_ | Activity | 0..m  |  Activities (studies, assays, computation, curation) that generated Evidence Items that comprise the Evidence Line |
|_has_supporting_reference_ | Document| 0..m | Citable documents or reports (e.g. journal articles) that describe Evidence Items that comprise the Evidence Line. |
| _evidence_strength_ | Value Set | 0..1  | An quality reflecting how strongly an Evidence Line supports or refutes a Proposition. Different resources often create their own value sets to capture this attribute. e.g. the [2015 ACMG guidelines](http://www.nature.com.liboff.ohsu.edu/gim/journal/v17/n5/abs/gim201530a.html) use the terms 'Very Strong', 'Strong', 'Moderate', and 'Supporting'. 
| _evidence_strength_assessed_by_ | Agent |  0..1  | An Agent who determines the asserted strength of the Evidence Line. |
| _date_evidence_strength_assessed_ | xsd:dateTime |  0..1  | The data and time on which the asserted strength of the Evidence Line was assessed. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) |  [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Item) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>
