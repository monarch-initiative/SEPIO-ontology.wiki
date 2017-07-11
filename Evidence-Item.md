![sepio-wiki_014](https://user-images.githubusercontent.com/5184212/28091349-49395c24-6644-11e7-9b57-58d6bf1d69f0.jpg)

**Definition:**  An Evidence Item is any information that is used to evaluate the validity of a Proposition put forth by an Assertion (i.e. a piece of information that plays an 'Evidence Role'). 
  
**Supertypes:** `Information Content Entity`
  
**Subtypes:** `Evidence Statement`, `Evidence Data`
  
**Description**: SEPIO uses the term 'Evidence Items' to describe an Information Content Entity (ICE) that realizes an 'Evidence Role', through its interpretation toward evaluating the validity of a Proposition. Evidence Items commonly referenced in curated knowledgebases include primary research data (e.g. values of experimental measurements or observations), derived statistical calculations (e.g. p-values or z-scores), artifacts that summarize such such data (e.g. figures, tables), statements summarizing research outcomes, and prior assertions or conclusions inferred from these more fundamental data types. 
 
**Examples:** The International Mouse Phenotyping Consortium (IMPC) database [[1](http://www.mousephenotype.org/)] holds Assertions about causal relationships between genotypes and phenotypes. For the Assertion here [[2](http://www.mousephenotype.org/data/genes/MGI:1339711)] that _Lepr gene inactivation causes an 'increased circulating glucose level' phenotype_, Evidence Items reported by IMPC include: 
- a 548.5 mg/dl blood glucose measurement [[3](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell)] made in a Lepr<sup>tm1b/tm1b</sup> mutant mouse.  
- a 1.3951e-24 p-value [[4](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell)] derived from this measurement data, indicating a highly significant difference from wild-type mice.  

(Note that in the examples above, the measurement and statistical data values serve as Evidence Items that contribute tothe same argument and would therefore support the same Evidence Line for the documented Assertion. See [[5](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line)] for more.)

## Scope and Usage
Other than holding an 'Evidence Role', the Evidence Item class is assigned no specific attributes besides those inherited from its parent ICE class. Particular ICEs in SEPIO data need not be asserted as instances of the Evidence Item class, as this fact can be inferred its position as a component of an Evidence Line.  Rather, a broad range of generic and domain-specific information classes are provided by SEPIO for the purposes of typing ICE instances that serve as Evidence Items (e.g. 'measurement data', 'p-value', 'figure', 'study finding','allele frequency data', 'functional data'). 
  
The primary utility of the Evidence Item concept is in helping to explain key features and distinctions made in the SEPIO model, e.g. that the notion of an Evidence Line is distinct from these individual Evidence Items that comprise it.  SEPIO also defines 'Evidence Statement' and 'Evidence Data' as two broad subtypes of Evidence Item, in order to give precise definitions to these terms which are commonly used in databases and discourse describing on evidence and provenance information.

## Attributes
Evidence Item inherits all attributes of Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>