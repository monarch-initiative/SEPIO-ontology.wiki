# Table of Contents

1. [**Information Content Entity (ICE)**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity): an entity that is about something (supertype of Assertion, Evidence Item, and Evidence Line).
2. [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion): an ICE representing a statement of purported truth made by a particular agent on a particular occasion.
3. [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item): an ICE that is used to evaluate the validity of a proposition put forth by an assertion.
4. Evidence Line
5. Agent
6. Planned Process
7. Contribution
 
-------------------

TO DO: Figure 1: High-Level diagram showing relationships between the core concepts below


------------------
# `Information Content Entity`

- **Definition:** An `Information Content Entity (ICE)` is an entity that is about something.  
  
- **Examples:** ICEs are diverse in their form and content, and include things like data items or data sets, images, journal articles, figures or tables, databases, directive specifications such as protocols or software algorithms, and assertions or claims stated in the literature or curated knowledgebases. 
   
- **Description**:  ICEs are abstract (non-physical) entities that represent the information encoded in physical artifacts such as photographs, books, or digital storage medium. The same abstract ICE can be encoded simultaneously in many different physical or digital mediums and formats - as it is _information content_, not the physical form, that identifies an ICE instance.  
For example, consider Dr. Smith's Assertion that _"Lpr1 leptin receptor mutation causes increased blood glucose levels"_. This single ICE can be encoded physically in various mediums, formats, and languages -  e.g. in a digital lab notebook, a conference presentation, a journal article, and a curated public database. And each type of encoding may have multiple physical copies - e.g. backups of the lab notebook on different hard drives, or thousands of copies of the printed journal article. But at the ICE level, only one Assertion instance exists.

- **Supertypes:** `Entity` > `Generically Dependent Continuant` 
  
- **Subtypes:**  examples include `Assertion`, `Data Item`, `Data Set`,  `Evidence Item`, `Evidence Line`,  `Assertion Method`, `Document`
 
### Scope and Usage
Most of the core SEPIO concepts are subtypes of Information Content Entity (e.g. Assertions, Evidence Lines, Evidence Items) - so it is important to understand how instances are identified and distinguished in the practice of creating data.  As described above, it is abstract _information content_, not physical form, that identifies a particular ICE. 
The attributes listed below are generic features that apply to any type of ICE. Specific ICE subtypes defined in SEPIO inherit these generic attributes, and may hold additional attributes as described later in this document.

### Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _description_  | xsd:string | 0..m  | A free-text description of any entity | 
| _is_about_ | Entity | 1..m  | An entity that the information content entity is about. |
| _has_contributor_ | Agent | 1..m | An Agent that contributes to the creation, modification, or evaluation of the ICE. SEPIO defines sub-properties for these and other specific forms of contribution.
| _is_specified_by_  |  Directive Information Entity |  0..m |  A method (e.g. protocol, recipe, guideline) that specifies how an ICE such as an 'Assertion' or 'Data Item' is generated. |
| _is_output_of_ | Planned Process | 1..1  | The activity that generated the ICE. |
| _date_ | xsd:dateTime | 1..1 | A date associated with an event in the life-cycle of an ICE (from Dublin Core)
| _source_  | Information Content Entity | 0..m  | A related information resource from which an ICE is derived (from Dublin Core). |
| _qualified_contribution_ | Contribution | 0..m  |   This property reifies the _has_contributor_ relation as a `Contribution` object to allow additional information about the contribution made by a particular agent to the creation, modification, or evaluation of an entity to be captured (e.g. a role played, or organization on behalf of which the contribution was made. It is analogous to the prov:qualifiedAttribution approach. |
   
-------------------

# `Assertion`

- **Definition:** An `Assertion`, aka a `Claim`, is a statement of purported truth, as made by a particular agent on a particular occasion.

- **Example:** Dr. Smith's Assertion that _"Lpr1 leptin receptor mutation causes increased blood glucose levels"_.

- **Description**: The identity of a particular Assertion is dependent upon (1) what it claims (ie. the Proposition it puts forth as being true), (2) the agent asserting it, and (3) the occasion on which the Assertion is made. Many agents can make Assertions expressing belief in the same Proposition - e.g. Dr. Smith's Assertion that "Lpr1 mutations cause increased blood glucose levels" is a separate instance from Dr. Jones' Assertion of the same underlying Proposition, which may be based on entirely different evidence. Likewise, a single Agent can make more than one Assertion of belief in the same Proposition on different occasions - e.g. Dr. Smith may make a separate Assertion of the same Proposition at a later date, based on additional findings. As noted above, a clear and precise understanding of how instances of ICEs such as Assertions are identified and distinguished is critical when generating SEPIO data.

- **Supertypes:** `Information Content Entity`

- **Subtypes:** examples include `Annotation`, `Hypothesis`, and various domain-specific subtypes, e.g. `Diagnosis` (an  Assertion about a disorder borne by a patient), and `Variant Interpretation` (an Assertion about the pathogenicity of a genetic variant for a particular disease).
 
### Scope and Usage
Assertions can play two roles in a SEPIO evidence graph (Figure 1). First, they anchor the graph as the root entity whose evidence and provenance are described. Second, a separate Assertion can appear deeper in the graph as evidence for this  root Assertion . We refer to the former as the **'target' Assertion**, and the latter as a **'supporting' Assertion**. Often, a SEPIO evidence graph may include evidence for the supporting Assertion itself - creating a chain of Assertions linked by `Evidence Lines` that describe how one is used as evidence for another. For an example of this, see the model of Clinical Variant Interpretations in an ACMG-Guideline-based workflow, here. 


### Attributes
Inherits from `Information Content Entity`, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|_asserted_by_| Agent | 1..1  | The agent who made the assertion. If more than one agent involved, consider them collectively as a group or organization. |
| _date_asserted_   | xsd:dateTime  | 1..1  |  The date and time on which the assertion was originally made. |
| _is_specified_by_  |  Assertion Method |  0..m |  The method (e.g. a protocol, guideline, rule set) that specifies how the assertion was generated by some agent. An `Assertion Method` may describe what types of data may be used as evidence, what weight to give a particular type of evidence, and how to combine different lines of evidence to make a final assertion. |
| _has_evidence_line_  | Evidence Line  | 1..m  | An evidence line that is used to evaluate the validity of the Proposition put forth by the Assertion. As the focus of  SEPIO is  evidence-based scientific claims,  it is assumed that all assertions will have at least one line of evidence supporting them. |  
|  _asserts_  | Proposition  | 1..1  | The proposition that is put forth as true by the assertion. SEPIO recommends that data is captured at the Assertion level, and post-processed as needed to aggregate Assertions making the same claim under a single Proposition using this property. |   
| _assertion_validated_by_   | Agent  | 0..m  | An agent that validates the quality of an Assertion - typically by reviewing the provenance and interpretation of evidence on which it is based.  Validation is common practice in many assertion pipelines, e.g. clinical variant interpretation performed by ClinGen or CIViC. |   
| _date_validated_  | xsd:dateTime   | 0..m  | The date and time at which the Assertion is validated as meeting some standard of quality or rigor. |   
| _assertion_confidence_level_  | Value Set  |  0..1 | A qualitative value assigned to an Assertion that indicates the degree of confidence that the Proposition it puts forth is true. Different data sources often create their own enumerations or value sets to capture this concept - e.g. [CIViC 'trust ratings](https://civic.genome.wustl.edu/help/evidence/trust-ratings)' are based on a 5-star scale. |   
| _assertion_confidence_score_  |  integer or float |  0..1 | A quantitative value that is calculated as an indicator of the degree of confidence that the Proposition put forth by an Assertion is true. Same intent as assertion_confidence_level, but used for quantitative numerical values.  |   
|  _has_subject_  | Entity  | 0..1  |  When a dataset attempts to formally capture Assertion semantics, this property can be used to indicate its subject (e.g. the first slot of an RDF triple that expresses the Assertion) |   
|  _has_predicate_ |  Property | 0..1   |  When a dataset attempts to formally capture Assertion semantics, this property can be used to indicate its predicate (e.g. the middle slot of an RDF triple that expresses the Assertion)  |   
|  _has_object_ | Entity  | 0..1  |   When a dataset attempts to formally capture Assertion semantics, this property can be used to indicate its object (e.g. the third slot of an RDF triple that expresses the Assertion) |   

----------------------------
# `Evidence Item`

- **Definition:**  An `Evidence Item` is any `Information Content Entity` that is used to evaluate the validity of a `Proposition` put forth by an `Assertion` (i.e. an ICE that plays an `Evidence Role`). 

- **Examples:** For the Assertion made [here](http://www.mousephenotype.org/data/genes/MGI:1339711) that the Lepr gene contributes to a 'increased circulating glucose level' phenotype, documented Evidence Items include: (1) a [548.5 mg/dl measurement](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell)  of blood glucose in a Lepr<sup>tm1b/tmb1</sup> mutant mouse; and (2) a [1.3951E-24 p-value](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell) derived from this measurement data indicating a highly significant difference from wild-type mice.  
.  
_(Note that because these Evidence Items contribute to the same argument, they support the same Evidence Line for this Assertion. More on this below.)_  

- **Description**: Evidence Items are simply Information Content Entities that play an `Evidence Role`.  A particular ICE exists independently of its use as evidence, and becomes an Evidence Item only if such a role is realized through its use in evaluating the validity of a Proposition. Diverse types of ICEs are used as evidence for scientific claims - including primary research data (e.g. experimental measurements or observations), derived statistical calculations (e.g. p-values or z-scores), artifacts that summarize data (e.g. publications, figures, or evidence codes), or assertions based on interpretation of more fundamental data.

- **Supertypes:** `Information Content Entity`
 
### Scope and Usage
In the SEPIO framework, the concept of an Evidence Item is primarily useful in helping to clearly characterize the notion of an Evidence Line as an entity that is separate from the individual Evidence Items that comprise it. ICE instances used as evidence are not asserted as Evidence Items in creating SEPIO-compliant data, but can be inferred as such based on their asserted relationships to Evidence Lines. 


### Attributes
Inherits from `Information Content Entity`, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.

--------------------------



As noted above, Assertions can serve as 'evidence Items' that support other assertions
(i.e. as an `Evidence Item` that supports an `Evidence Line` for the root `Assertion`)
