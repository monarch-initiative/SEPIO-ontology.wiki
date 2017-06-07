# Table of Contents
1. [**Core Model Diagram**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#core-concepts-and-relationships)
2. [**Entities and Attributes**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#entities-and-attributes)  
    a. [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity)  
    b. [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion)  
    c. [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item)  
    d. [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line)  
    e. [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity)  
    f. [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent)  
    g. [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution)  
    h. [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition)  
3. [**Terms and Conventions**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#terms-and-conventions)  

-------------------
# 1. Core Model Diagram

![wiki](https://cloud.githubusercontent.com/assets/5184212/26815931/03b5bda8-4a44-11e7-8659-ad55b4f9321c.jpg)

**Figure 1:** High-Level diagram highlighting core concepts and relationships in the SEPIO model.  Examples are shown to the right. Brief definitions are given below.
1. **Assertion**: a statement of purported truth made by a particular agent on a particular occasion.
2. **Evidence Item**: information used to evaluate the validity of a proposition put forth by an assertion.
3. **Evidence Line**:  a set of one or more Evidence Items interpreted together to provide one independent and meaningful argument for a proposition.
4. **Activity**: A process occurring over time that acts upon or with entities.
5. **Agent**:
6. **Proposition**:

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

------------------
# 2. Entities and Attributes

## `Information Content Entity`

- **Definition:** An `Information Content Entity (ICE)` is an entity that is about something. ICEs are abstract (non-physical) entities that represent the _information encoded in_ physical artifacts such as photographs, books, or digital storage medium (as opposed to the physical pattern or medium itself).
  
- **Supertypes:** `Entity` > `Generically Dependent Continuant` 
  
- **Subtypes:**  examples include `Assertion`, `Data Item`,  `Evidence Item`, `Evidence Line`,  `Assertion Method`, `Document`, `Protocol`, `Figure`, `Data Set`
  
- **Examples:** 
    - A _**'548.5 mg/dl' data item**_ measuring blood glucose in mutant mice.  
    - A _**glucose measurement protocol**_ that describes how the measurement was taken. 
    - A _**1.3951e-24 p-value statistic**_ indicating a significant difference from wild-type mice.  
    - An _**assertion**_ that _"Lpr1 leptin receptor mutations cause increased blood glucose levels"_. 
    - A _**journal article**_ that publishes this Assertion.
    - A _**figure**_ or _**table**_ from this publication that describe the relevant data.  
    - A _**text-mining algorithm**_ that mines the literature to identify and extract this claim.
    - The _**MGI database**_ (Mouse Genome Informatics) that stores the claim as a structured gene-phenotype annotation.
   
- **Comments**: ICEs are abstract entities that carry information about things in the real world. A single ICE instance can be encoded simultaneously in many physical or digital mediums and formats. For example, only one instance of the first edition of "War and Peace" exists at the ICE level, representing abstract information this work conveys.  But many instances of "War and Peace" exist at the level of their concretization and materialization in specific formats and mediums - e.g. encodings in different languages, that get materialized in manifold printed books or digital devices. A deeper account of ICEs as treated by the Basic Formal Ontology (BFO) and Information Artifact Ontology (IAO) can be found [here](http://ontology.buffalo.edu/smith/ppt/IAO/IAO-and-BFO-Oct-2013.pptx).
 
## Scope and Usage
Most of the core SEPIO concepts are subtypes of Information Content Entity (Assertions, Evidence Items, Evidence Lines). It is therefore important to understand how ICE instances are identified and distinguished in the practice of creating data - where it is abstract information content, not physical encoding, that identifies and distinguishes ICE instances.  A more in depth treatment of ICEs in the SEPIO model can be found [here]. Notably, all of the types of ICEs in the examples above can serve as evidence that support  or refute an Assertion.

## Attributes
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
| _qualified_contribution_ | Contribution | 0..m  |   This property reifies the _has_contributor_ relation as a `Contribution` object to allow additional information about the contribution made by a particular agent (e.g. a role played, or organization on behalf of which the contribution was made). It is analogous to the [prov:qualifiedAttribution] approach. |
   
<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

-------------------

## `Assertion`

- **Definition:** An `Assertion`, aka a `Claim`, is a statement of purported truth, as made by a particular agent on a particular occasion.
  
- **Supertypes:** `Information Content Entity`

- **Subtypes:** examples include `Annotation`, `Hypothesis`, and various domain-specific subtypes, e.g. `Diagnosis` (an  Assertion about a disorder borne by a patient), and `Variant Interpretation` (an Assertion about the pathogenicity of a genetic variant for a particular disease).
 
- **Examples:** 
    - Dr. Smith's Assertion that _"Lpr1 gene inactivation causes increased blood glucose levels"_. 
    - Dr. Jones' Assertion that _"Lpr1 gene inactivation causes increased blood glucose levels"_. 
    - Dr. Stanley's Assertion that _"Lpr1 gene inactivation causes decreased blood glucose levels"_.

- **Comments**: As abstract informational entities, the general considerations described above for identifying and distinguishing ICE instances apply. In addition, the identity of a particular Assertion is dependent upon (1) what it claims (ie. the Proposition it puts forth as being true), (2) the agent asserting it, and (3) the occasion on which the Assertion is made. Many agents can make Assertions expressing belief in the same Proposition - e.g. Dr. Smith's Assertion that _"Lpr1 mutations cause increased blood glucose levels"_ is a separate instance from Dr. Jones' Assertion of the same underlying Proposition, which may be based on identical, overlapping, or entirely different evidence. Likewise, a single Agent can make more than one Assertion of belief in the same Proposition on different occasions - e.g. Dr. Smith may make a separate Assertion of this Proposition at a later date, based on additional findings. As noted above, a clear and precise understanding of how instances of ICEs such as Assertions are identified and distinguished is critical when modeling real data using SEPIO.

## Scope and Usage
Assertions can serve two functions in a SEPIO evidence graph (Figure 1). First, they anchor all graphs as the root entity whose evidence and provenance is described. Second, in some cases a separate Assertion can appear downstream in the graph, where it serves as evidence for this root Assertion. Informally, we refer to the former as the **'target'** Assertion, and the latter as a **'supporting'** Assertion. Notably, if the evidence for the downstream Assertion is described in a given SEPIO model, it plays dual functions as 'supporting' an upstream Assertion, and a 'target' for evidence captured downstream in the graph. In this way chains of Assertions can be created, linked by `Evidence Lines` that describe how one is used as evidence for another (see below). For an example of this, see the model of Clinical Variant Interpretations in an ACMG Guideline-based workflow, [here].
  
A more in depth treatment of Assertions in the SEPIO model can be found [here].

## Attributes
Assertion inherits from Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|_asserted_by_| Agent | 1..1  | The agent who made the assertion. If more than one agent involved, consider them collectively as a group or organization. |
| _date_asserted_   | xsd:dateTime  | 1..1  |  The date and time on which the assertion was originally made. |
| _is_specified_by_  |  Assertion Method |  0..m |  The method (e.g. a protocol, guideline, rule set) that specifies how the assertion was generated by some agent. An `Assertion Method` may describe what types of data may be used as evidence, what weight to give a particular type of evidence, and how to combine different lines of evidence to make a final assertion. |
| _has_evidence_line_  | Evidence Line  | 1..m  | An Evidence Line that is used to evaluate the validity of the Proposition put forth by the Assertion. As the focus of  SEPIO is  evidence-based scientific claims,  it is assumed that all assertions will have at least one line of evidence supporting them. |  
|  _asserts_  | Proposition  | 1..1  | The Proposition that is put forth as true by the assertion. SEPIO recommends that data is captured at the Assertion level, and post-processed as needed to aggregate Assertions making the same claim under a single Proposition using this property. |   
| _assertion_validated_by_   | Agent  | 0..m  | An Agent that validates the quality of an Assertion - typically by reviewing the provenance and interpretation of evidence on which it is based.  Validation is common practice in many assertion pipelines, e.g. clinical variant interpretation performed by ClinGen or CIViC. |   
| _date_validated_  | xsd:dateTime   | 0..m  | The date and time at which the Assertion is validated as meeting some standard of quality or rigor. |   
| _assertion_confidence_level_  | Value Set  |  0..1 | A qualitative value assigned to an Assertion that indicates the degree of confidence that the Proposition it puts forth is true. Different data sources often create their own enumerations or value sets to capture this concept - e.g. [CIViC 'trust ratings](https://civic.genome.wustl.edu/help/evidence/trust-ratings)' are based on a 5-star scale. |   
| _assertion_confidence_score_  |  integer or float |  0..1 | A quantitative value that is calculated as an indicator of the degree of confidence that the Proposition put forth by an Assertion is true. Same intent as assertion_confidence_level, but used for quantitative numerical values. |   
| _has_evidence_from_source_ | Publication | 0..m  | A shortcut relation used to directly link an Assertion to a Publication that describes evidence used  to evaluate its validity. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

----------------------------
## `Evidence Item`

- **Definition:**  An `Evidence Item` is any `Information Content Entity` that is used to evaluate the validity of a `Proposition` put forth by an `Assertion` (i.e. an ICE that plays an `Evidence Role`). 
  
- **Supertypes:** `Information Content Entity`
  
- **Subtypes:** none asserted
  
- **Examples:** The Assertion recorded [here](http://www.mousephenotype.org/data/genes/MGI:1339711) that _"Lepr gene inactivation causes an 'increased circulating glucose level' phenotype"_ reports the following Evidence Items: 
    - a [548.5 mg/dl measurement](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell) of blood glucose in a Lepr<sup>tm1b/tmb1</sup> mutant mouse. 
    - a [1.3951e-24 p-value](http://www.mousephenotype.org/data/charts?accession=MGI:104993&allele_accession_id=MGI:5692557&zygosity=homozygote&parameter_stable_id=IMPC_CBC_018_001&pipeline_stable_id=HRWL_001&phenotyping_center=MRC%20Harwell) derived from this measurement data, indicating a highly significant difference from wild-type mice.  
  
- **Comments**: Evidence Items are simply Information Content Entities that play an `Evidence Role`.  A particular ICE becomes an Evidence Item only if such a role is realized through its use in evaluating the validity of a Proposition. Diverse types of ICEs are cited as evidence for scientific claims - including primary research data (e.g. experimental measurements or observations), derived statistical calculations (e.g. p-values or z-scores), artifacts that summarize such research data (e.g. figures, tables), and related facts or assertions derived from interpretation of these more fundamental data types. 
_(Note that in the example above, the two Evidence Items contribute to the same argument and would therefore support the same Evidence Line for this Assertion. More on this [here].)_  
 
## Scope and Usage
The Evidence Item class is not intended to be instantiated in SEPIO data models. A particular ICE used as evidence is not asserted as an 'Evidence Item', but this role can be inferred from its placement as a component of an Evidence Line. Rather, the Evidence Item concept is useful in helping users to understand key features and distinctions in the SEPIO model, e.g. that only information used to evaluate the validity of a proposition is considered to be evidence, and that the notion of an Evidence Line is distinct from these individual Evidence Items that comprise it. 

A more in depth consideration of `Evidence Items` and`Evidence Lines` in the SEPIO framework can be found [here].

## Attributes
Evidence Item inherits from Information Content Entity, and adds the following attributes or constraints:

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_role_  |  Evidence Role  | 1..1  | Any ICE that qualifies as an Evidence Item bears an Evidence Role.


<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------

## `Evidence Line`

- **Definition:** Three proposals: 
1. As a Collection 
    - An `Evidence Line` represents a set of one or more `Evidence Items` interpreted together to provide one independent and meaningful argument for evaluating the validity of the `Proposition` put forth in an `Assertion`.
    - An `Evidence Line` represents a grouping of `Evidence Items` evaluated together to make an independent argument for or against the `Proposition` put forth in an `Assertion`
2. As an Argument
    - An `Evidence Line` represents an independent and meaningful argument for or against the `Proposition` put forth in an `Assertion`
3. As a Relationship
    - An `Evidence Line` describes a relationship between a set of one or more `Evidence Items` and a `Proposition` or  `Assertion`, wherein the `Evidence Items` are interpreted together as one independent and meaningful argument for evaluating the `Proposition` put forth in an `Assertion`

- **Supertypes:** `Information Content Entity`

- **Subtypes:** SEPIO contains an extensible set of more specific Evidence Line classes, seeded initially from terms in  the Evidence and Conclusion Ontology (ECO) which it considers subtypes of Evidence Line. The majority of these classes are defined based on the type of data comprising the Evidence Line (e.g. `Allele Frequency Evidence`), or the methodology employed in generating this data (e.g.`Mutant Phenotype Evidence`).




- **Comments**:  Implicit in the act of formulating an evidence-based Assertion is the cognitive task of organizing pertinent information into distinct arguments for or against the Proposition it puts forth. This level of organization is a key function served by Evidence Lines in a SEPIO model, which enable representation of the way in which information is used as evidence. Specifically, Evidence Lines capture the **discrete arguments** to which individual Evidence Items contribute, and provide an anchor for describing the **direction** (does it support or refute), and the **strength** (does it provide weak or strong support) each argument makes. These features support critical [Use Cases] related to computational evaluation of Assertions, which rely on an ability to estimate the quantity, quality, diversity, and concordance of evidence supporting them.

- **Example:** Consider the Proposition that _"Inactivating mutations in the human Leptin receptor (Lepr) gene contribute to Diabetes"_. One potential supporting Evidence Line would be comprised of the measurement data and p-value from the mouse experiment described [above](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) - which showed that knockout of the mouse Lepr gene led to increased blood glucose levels. A separate Evidence Line might be comprised of data from a different study demonstrating that exposure of human cell lines to an Lepr antagonist caused insulin insensitivity. These two Evidence Lines represent separate, independent arguments supporting the validity of the target Proposition.  It is up to an Agent to evaluate the strength of each Evidence Line, and whether their combined strength justifies a definitive Assertion being made.

## Scope and Usage
Evidence Lines are more than the sum of their parts - they represent a particular perspective on  information that describes its interpretation and use as it is used as evidence. This confers additional meaning and import above and beyond what is represented by the Evidence Item(s) alone. So an Evidence Line comprised of a single Assertion is not equivalent to the Assertion itself - it has additional qualities such as the strength of support it provides for its target Assertion, and is contextualized by a provenance that describes who evaluated it, how, and when. 
A more in depth treatment of `Evidence Lines` in the SEPIO model can be found [here]. A diverse set of examples of how SEPIO Evidence Lines are applied in practice can be found [here]. 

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

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------

## `Activity`

- **Definition:** A process occurring over time that acts upon or with entities. Activities can generate, modify, evaluate, or destroy entities, including Assertions, Evidence Lines, and Evidence Items.
  
- **Supertypes:** `Entity` > `Occurrent`

- **Subtypes:**  `Research Study`, `Assay`, `Curation`, `Contribution`

- **Example:** A research study performed in the Smith lab to characterize glucose levels Lepr knockout vs wild-type mice. 
The curation of data from various variant frequency databases to procure Evidence Items relevant for evaluating the pathogenicity of a particular genetic variant. 

## Scope and Usage
In the interest of more concise modeling, SEPIO avoids representation of Activities as possible - focusing instead on the artifacts they generate, and describing their provenance directly (i.e. who generated them, how, and when). 
This approach is sufficient for describing Assertions and Evidence Lines - but an exception is made in the case of the Evidence Items. Here, research data that fundamentally underlie evidence-based Assertions has diverse and complex experimental provenance that is best modeled around the activities that create, transform, and curate them.  This  provenance is  critical  for  assessing the utility and credibility of the Assertions they support. The challenge here is that these activities can be described from various perspectives, at different levels of granularity, and numerous standards exist in this space (e.g. OBI, KEfED, EMM, WRO). At present SEPIO provides a lightweight model for describing key aspects of research studies and curation tasks, to provide key experimental provenance metadata for Evidence Items. 
While users are free to enhance this with other models to meet their specific needs, we do advocate use of a core set of vocabularies to describe domain concepts and value sets, drawn from existing community standards (e.g. OBI, IAO, STATO, and ECO), to meet minimal interoperability requirements.

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _has_agent_ | Agent | 1..m | An Agent or Agents that perform the Activity. |
| _date_of_activity_ | xsd:dateTime | 1..1 | The date the activity was performed. If Activity spanned multiple days, it is common to record the end date, or use date_ended and date_started properties. |
| _has_input_ |  Material Entity or Information Content Entity | 1..m | An entity that is present as input at the beginning of an Activity. |
| _has_output_ | Information Content Entity | 1..m | An entity output from the activity - given scope of SEPIO this will always be an ICE. |
| _has_part | Activity | 0..m | A smaller task or process that is part of some larger Activity, e.g. a particular Assay or data processing task performed in a Research Study. |


<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------

## `Agent`

- **Definition:** 
  
- **Supertypes:** 

- **Subtypes:** 

- **Example:** 

- **Comments**: 


## Scope and Usage


## Attributes


| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
|  | |  |  |  | 

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------

## `Contribution`

- **Definition:** The part played by a particular agent in the creation, modification, assessment, or descruction of an artifact.
  
- **Supertypes:** Activity

- **Subtypes:** n/a

- **Example:** 

- **Comments**: 


## Scope and Usage

A more in depth treatment of `Contribution` objects in the SEPIO model can be found [here].

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|

| _has_agent_ | Agent | 1..1 | The Agent making the Contribution. |
| _date_of_contribution_ | xsd:dateTime | 1..1 | The date the Contribution was made. |
| _realizes_  | Agent Role | 1..m | A role realized in the act of contributing, indicating a specific type of contribution made (e.g. Creator, Validator, Curator). | 
| _performed_on_behalf_of| Agent | 0..m | A separate Agent, typically an organization, on whose behalf an agent makes a Contribution. |
 

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------

## `Proposition`

- **Definition:** A `Proposition` is an abstract entity representing the sharable meaning expressed in a particular `Assertion`.
  
- **Supertypes:** `Entity`

- **Subtypes:** n/a

- **Example:** The single Proposition that "Lepr receptor inactivation causes increased blood glucose levels", as put forth in separate Assertions made by Dr. Smith and Dr. Jones.

- **Comments**: Propositions are sharable statements of purported truth. They are are abstract entities that, like numbers, are independent of space and time.  They represent the core fact or meaning that is put forth as true in an Assertion.  They are 'sharable' in that the same Proposition can be expressed in separate Assertions made by different Agents, on different occasions. As truth bearers, Propositions are either true or false. 

## Scope and Usage
We advocate that whenever possible,  primary data collection occurs at the level of Assertions - i.e. separately collect metadata about the evidence for individual Assertions, even where there may be many Assertions that put forth the same Proposition. In the future, the SEPIO Framework will offer automated support for post-processing Assertion-level data to aggregate evidence information at the Propositions level - providing views that coalesce all evidence relevant to particular Proposition, across all Assertions that express a belief in its validity.

## Attributes

| Property | Value Type| Cardinality | Description |
|------|---------|---------|---------------------|
| _asserted_in_ | Assertion | 1..m | An Assertion that puts forth the Proposition as true. |
| _has_evidence_line_ | Evidence Line | 1..m | An Evidence Line that is used to evaluate the validity of the Proposition. |

<sub> **Jump to:** [**Information Content Entity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#information-content-entity) | [**Assertion**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#assertion) | [**Evidence Item**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-item) | [**Evidence Line**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#evidence-line) | [**Agent**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#agent) | [**Activity**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#activity) | [**Contribution**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#contribution) | [**Proposition**](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Core-Entities-and-Attributes#proposition) </sub>

--------------------------
# 3. Terms and Conventions 
A  list of terms and conventions used in this document.
## Formatting:
- The first mention of a SEPIO class in a given section is boxed in grey
- Classes from SEPIO capitalized
- Relations in italics (but not all italics denote relations)

## Terms: 
- 'SEPIO model' refers to instance data that uses SEPIO to describe E/P metadata about an Assertion

## Miscellaneous
- The phrase "validity of an assertion" is often used as shorthand way of saying "validity of a proposition out for in an assertion"
- Cardinality constraints in Attribute tables reflect an ontological account of what exists, and are not intended as a constraint to be enforced on data collection. 

