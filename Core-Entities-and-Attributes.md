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

- **Definition:** An `Information Content Entity (ICE)` is an entity that is about something. ICEs are abstract (non-physical) entities that represent the _information encoded in_ physical artifacts such as photographs, books, or digital storage medium (as opposed to the physical pattern or medium itself).
  
- **Supertypes:** `Entity` > `Generically Dependent Continuant` 
  
- **Subtypes:**  examples include `Assertion`, `Data Item`,  `Evidence Item`, `Evidence Line`,  `Assertion Method`, `Document`, `Protocol`, `Figure`, `Data Set`
  
- **Examples:** 
    - A _**548.5 mg/dl data item**_ representing a measurement of blood glucose in mutant mice. 
    - A _**glucose measurement protocol**_ that describes how the measurement was taken. 
    - A _**1.3951E-24 p-value statistic**_ indicating a highly significant difference from wild-type mice.  
    - A _**assertion**_ that _"Lpr1 leptin receptor mutations cause increased blood glucose levels"_. 
    - A _**journal article**_ that publishes this Assertion.
    - A _**figures**_ or _**tables**_ from this publication that describe the relevant data.  
    - A _**text-mining algorithm**_ that mines the literature to identify and extract this claim.
    - The _**MGI database**_ (Mouse Genome Informatics) that stores the claim as a structured gene-phenotype annotation.
   
- **Comments**: ICEs are abstract entities that carry information about things in the real world. A single ICE instance can be encoded simultaneously in many physical or digital mediums and formats. For example, only one instance of the first edition of "War and Peace" exists at the ICE level, representing abstract information this work conveys.  But many instances of "War and Peace" exist at the level of their concretization and materialization in specific formats and mediums - e.g. encodings in different languages, that get materialized in manifold printed books or digital devices. A deeper account of ICEs as treated by the Basic Formal Ontology (BFO) and Information Artifact Ontology (IAO) can be found [here](http://ontology.buffalo.edu/smith/ppt/IAO/IAO-and-BFO-Oct-2013.pptx).
 
### Scope and Usage
Most of the core SEPIO concepts are subtypes of Information Content Entity (Assertions, Evidence Items, Evidence Lines). It is therefore important to understand how ICE instances are identified and distinguished in the practice of creating data - where it is abstract information content, not physical encoding, that identifies and distinguishes ICE instances.  A more in depth treatment of ICEs in the SEPIO model can be found [here]. Notably, all of the types of ICEs in the examples above can serve as evidence that support  or refute an Assertion.

### Attributes
Listed below are attributes that apply generally to any type of ICE. These are inherited by all ICE subtypes defined in SEPIO, including the core concepts of an `Assertion`, `Evidence Item`, and `Evidence Line`.

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _description_  | xsd:string | 0..m  | A free-text description of an entity. | 
| _date_ | xsd:dateTime | 1..1 | A date associated with an event in the life-cycle of an entity (from Dublin Core)
| _is_about_ | Entity | 1..m  | An entity that the ICE is about (describes, denotes, mentions, specifies, etc). |
| _has_contributor_ | Agent | 1..m | An Agent that contributes to the creation, modification, or evaluation of an entity. SEPIO defines sub-properties for these and other specific forms of contribution.
| _is_output_of_ | Planned Process | 1..1  | An activity that generated an entity. |
| _is_specified_by_  |  Directive Information Entity |  0..m |  A method (e.g. protocol, recipe, guideline) that specifies how an ICE such as an 'Assertion' or 'Data Item' is generated. |
| _source_  | Information Content Entity | 0..m  | An information resource from which an entity is derived (from Dublin Core). |
| _qualified_contribution_ | Contribution | 0..m  |   This property reifies the _has_contributor_ relation as a `Contribution` object to allow additional information about the contribution made by a particular agent to the creation, modification, or evaluation of an entity to be captured (e.g. a role played, or organization on behalf of which the contribution was made). It is analogous to the [prov:qualifiedAttribution] approach. |
   
-------------------

# `Assertion`

- **Definition:** An `Assertion`, aka a `Claim`, is a statement of purported truth, as made by a particular agent on a particular occasion.
  
- **Supertypes:** `Information Content Entity`

- **Subtypes:** examples include `Annotation`, `Hypothesis`, and various domain-specific subtypes, e.g. `Diagnosis` (an  Assertion about a disorder borne by a patient), and `Variant Interpretation` (an Assertion about the pathogenicity of a genetic variant for a particular disease).
 
- **Example:** Dr. Smith's Assertion that _"Lpr1 leptin receptor mutation causes increased blood glucose levels"_.  Dr. Jones Assertion that _"Lpr1 leptin receptor mutation causes increased blood glucose levels"_. Dr. Stanley's Assertion that _"Lpr1 leptin receptor mutation causes decreased blood glucose levels"_.

- **Comments**: As abstract informational entities, the general considerations described above for identifying and distinguishing ICE instances apply. In addition, the identity of a particular Assertion is dependent upon (1) what it claims (ie. the Proposition it puts forth as being true), (2) the agent asserting it, and (3) the occasion on which the Assertion is made. Many agents can make Assertions expressing belief in the same Proposition - e.g. Dr. Smith's Assertion that _"Lpr1 mutations cause increased blood glucose levels"_ is a separate instance from Dr. Jones' Assertion of the same underlying Proposition, which may be based on identical, overlapping, or entirely different evidence. Likewise, a single Agent can make more than one Assertion of belief in the same Proposition on different occasions - e.g. Dr. Smith may make a separate Assertion of this Proposition at a later date, based on additional findings. As noted above, a clear and precise understanding of how instances of ICEs such as Assertions are identified and distinguished is critical when modeling real data using SEPIO.

### Scope and Usage
Assertions can serve two functions in a SEPIO evidence graph (Figure 1). First, they anchor all graphs as the root entity whose evidence and provenance is described. Second, in some cases a separate Assertion can appear downstream in the graph, where it serves as evidence for this root Assertion. Informally, we refer to the former as the **'target'** Assertion, and the latter as a **'supporting'** Assertion. Notably, if the evidence for the downstream Assertion is described in a given SEPIO model, it plays dual functions as 'supporting' an upstream Assertion, and a 'target' for evidence captured downstream in the graph. In this way chains of Assertions can be created, linked by `Evidence Lines` that describe how one is used as evidence for another. For an example of this, see the model of Clinical Variant Interpretations in an ACMG Guideline-based workflow, [here].
  
A more in depth treatment of Assertions in the SEPIO model can be found [here].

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
| _assertion_confidence_score_  |  integer or float |  0..1 | A quantitative value that is calculated as an indicator of the degree of confidence that the Proposition put forth by an Assertion is true. Same intent as assertion_confidence_level, but used for quantitative numerical values. |   

----------------------------
# `Evidence Item`

- **Definition:**  An `Evidence Item` is any `Information Content Entity` that is used to evaluate the validity of a `Proposition` put forth by an `Assertion` (i.e. an ICE that plays an `Evidence Role`). 
  
- **Supertypes:** `Information Content Entity`
  
- **Subtypes:** none asserted
  
- **Examples:** The Assertion recorded [here](http://www.mousephenotype.org/data/genes/MGI:1339711) that _"Lepr gene mutations cause an 'increased circulating glucose level' phenotype"_ reports the following Evidence Items: 
    - (1) a [548.5 mg/dl measurement](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell) of blood glucose in a Lepr<sup>tm1b/tmb1</sup> mutant mouse. 
    - (2) a [1.3951E-24 p-value](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell) derived from this measurement data, indicating a highly significant difference from wild-type mice.  
  
- **Comments**: Evidence Items are simply Information Content Entities that play an `Evidence Role`.  A particular ICE becomes an Evidence Item only if such a role is realized through its use in evaluating the validity of a Proposition. Diverse types of ICEs are cited as evidence for scientific claims - including primary research data (e.g. experimental measurements or observations), derived statistical calculations (e.g. p-values or z-scores), artifacts that summarize such research data (e.g. figures, tables), or assertions based on interpretation of these more fundamental data types. 
_(Note that in the example above, the two Evidence Items contribute to the same argument and would therefore support the same Evidence Line for this Assertion. More on this [here].)_  
 
### Scope and Usage
The Evidence Item class is not intended to be instantiated in SEPIO data models. A particular ICE used as evidence is not asserted as an 'Evidence Item', but this role can be inferred from its placement as a component of an Evidence Line. Rather, the Evidence Item concept is useful in helping users to understand key features and distinctions in the SEPIO model, e.g. that only information used to evaluate the validity of a proposition is considered to be evidence, and that the notion of an Evidence Line is distinct from these individual Evidence Items that comprise it. 

A more in depth consideration of `Evidence Items` and`Evidence Lines` in the SEPIO framework can be found [here].

### Attributes
Inherits from `Information Content Entity`, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.

--------------------------


# `Evidence Line`

- **Definition:** An `Evidence Line` is
  
- **Supertypes:** `Information Content Entity`

- **Subtypes:** SEPIO draws from the evidence and Conclusion Ontology (ECO) to type instances of Evidence Lines in a given SEPIO data model, thereby considering ECO classes as subtypes of SEPIO Evidence Line.
 
- **Example:** `Allele Frequency Evidence`, `Mutant Phenotype Evidence`

- **Comments**: 

### Scope and Usage

  
A more in depth treatment of `Evidence Lines` in the SEPIO model can be found [here].

### Attributes
Inherits from `Information Content Entity`, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| | | | |





As noted above, Assertions can serve as 'evidence Items' that support other assertions
(i.e. as an `Evidence Item` that supports an `Evidence Line` for the root `Assertion`)




--------------------------
## Terms and conventions used in this document

### Formatting:
- The first mention of a SEPIO class in a given section is boxed in grey
- Classes from SEPIO capitalized
- Relations in italics (but not all italics denote relations)

## Terms: 
- 'SEPIO model' refers to instance data that uses SEPIO to describe E/P metadata about an Assertion



