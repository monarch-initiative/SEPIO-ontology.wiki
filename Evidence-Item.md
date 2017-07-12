![sepio-wiki_014](https://user-images.githubusercontent.com/5184212/28091349-49395c24-6644-11e7-9b57-58d6bf1d69f0.jpg)

**Definition:**  An Evidence Item is any Information that is used to evaluate the validity of a Proposition put forth by an Assertion.  (Evidence Item is shown parenthetically above because it is a 'defined class' in SEPIO, representing any piece of Information that plays an evidence role.)
  
**Supertypes:** `Information Content Entity`
  
**Subtypes:** `Evidence Statement`, `Evidence Data`
  
**Description**: An Evidence Item is simply an Information Content Entity (ICE) that realizes an 'Evidence Role', through its use in evaluating the validity of some Proposition. SEPIO describes the most common types of artifacts referenced as evidence in curated knowledgebases, including those below: 
1.  **Measured Data Items:** e.g. a '548.5 mg/dl' measurement of blood glucose in mutant mice.
2. **Derived Statistical Calculations:** - e.g. a 1.3951e-24 p-value statistic indicating a significant increase relative to wild-type mice.
3.  **Data Figures or Tables:** e.g. a figure or table that presents the data or statistics or statistics above
4. **Study Findings:** e.g. the outcome of a specific study reporting that "C57/BL6 Lepr knock-out mice showed increase blood glucose concentrations after 2 weeks on high-fat diets relative to WT mice"  
5. **Prior Assertions:** An assertion stating that "Lpr1 leptin receptor mutations can lead to diabetes".

SEPIO makes a high level distinction between Evidence Items that are more elemental data and those that are higher-order Statements based on such data. The former are considered as `Evidence Data`, and would include 1, 2, and 3 in the list above. The latter are considered `Evidence Statements`, and would include items 4 and 5 above. Here, Findings are statements reporting observed findings from a particular experiment or study, while Assertions are statements that derive from some degree of inference based on the evaluation of evidence. More on this distinction here [1].
  
Finally, note that Publications are not considered Evidence Items in the SEPIO model, as they are only proxies for where actual evidence information is described.

**Examples:**  The International Mouse Phenotyping Consortium (IMPC) database [[1](http://www.mousephenotype.org/)] holds Assertions about causal relationships between genotypes and phenotypes. For the Assertion here [[2](http://www.mousephenotype.org/data/genes/MGI:1339711)] that _Lepr gene inactivation causes increased circulating glucose levels_, Evidence Items reported by IMPC include: 
- a 548.5 mg/dl blood glucose measurement [[3](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell)] made in a Lepr<sup>tm1b/tm1b</sup> mutant mouse.  
- a 1.3951e-24 p-value [[4](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell)] derived from this measurement data, indicating a highly significant difference from wild-type mice.  

Note that the measurement and statistical values above are Evidence Items that contribute to the same argument for the documented assertion, and would therefore support a single Evidence Line in a SEPIO model. See [[5](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line)] for more.)

## Scope and Usage
Particular ICEs in SEPIO data need not be asserted as instances of the Evidence Item class, as this fact can be inferred its position as a component of an Evidence Line.  Rather, a broad range of generic and domain-specific information classes are provided by SEPIO for the purposes of typing ICE instances that serve as Evidence Items (e.g. 'measurement data', 'p-value', 'figure', 'data table','allele frequency data', 'functional data', 'study finding', 'assertion', etc.). The primary utility of the Evidence Item concept is in helping to explain key features and distinctions made in the SEPIO model, e.g. that the notion of an Evidence Line is distinct from these individual Evidence Items that comprise it.  SEPIO also defines 'Evidence Statement' and 'Evidence Data' as two broad subtypes of Evidence Item, in order to give precise definitions to these terms which are commonly used in databases and discourse describing on evidence and provenance information.

## Attributes
Other than holding an 'Evidence Role', the Evidence Item class is assigned no specific attributes besides those inherited from its parent ICE class.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Information-Content-Entity) |  [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Evidence-Line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Contribution) | [**Statement**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Statements) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Proposition) </sub>