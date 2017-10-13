**Definition:** A statement is a declarative sentence that is either true or false.

**Subtypes:** `Study Finding`, `Assertion`

**Description:**
Statements are sentences that declare a definitive or proposed facts - expressing something about the world or one's experience of it that may or may not be true. The identity of a particular Statement is dependent upon (1) what it reports as true (its semantic content), (2) the Agent stating it, and (3) the occasion on which the statement is made. 

**Examples:** 
- The phrase "_the pink elephant_" describes an entity, but is not a Statement as it has no truth value. 
- The sentence "_pink elephants are hilarious_" makes a claim that is a matter of opinion that has no objective truth value, and is therefore not a Statement.
- The sentence "_the pink elephant is in the room_" **is** a Statement as this can be evaluated for its objective truth. 

## Scope and Usage
In SEPIO, a high-level distinction is made between Statements that are  'Findings' vs 'Assertions'. Findings are statements that report what was observed in an experiment or study, and are about only the direct participants in the experiment or study. Assertions are statements that derive from some degree of interpretation or inference based on the evaluation of 'evidence', and often make broader claims about the types or categories to which study participants belong. 

1. **Study Findings** are Statements reporting observations made in the context of a scientific experiment or study, describing what was observed, recorded, and/or calculated by an agent or device. Findings merely report an Agent's experience of the world. They are about only the instances directly participating in an experiment or study, but do not draw more general conclusions beyond what was observed (i.e. inferences about types or classes to which these instances belong).  This does not mean that the observations described by a Finding are always accurate reflections of reality - only that they were indeed made in a particular study. For example, if the finding that "Sequencing of DNA from patient X revealed an A->T mutation at position 2143 in gene Y" is based on an assay where sequencing coverage is very low, or an erroneous sequence read occurred, this mutation may not actually exist. But the Finding as stated above remains true because it is what the agent observed.  Metadata about the finding, such as sequencing methods used, coverage or read depth, are recorded so users can judge for themselves whether the objectively true  finding accurately reflects the biology it describes.

2. **Assertions** are Statements that put forth a particular proposition as true.  Unlike Findings, Assertions derive from some degree of inference based on a subjective interpretation of evidence, and often make broader claims about the types or categories to which study participants belong. More on Assertions can be found here [[1](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion)].
  
This distinction is important because the validity of a finding does not depend on evidence in the same way that the validity of an assertion does. This has modeling implications for Findings and Assertions are linked to information that supports them - specifically that Assertion-level statements are linked to supporting data through Evidence Lines, while Finding-level statements are linked directly to any data that support it. Finding objects are used in the data simply to group data items that came for the same study, and provide an anchor from which to hang a free-text description of the results of the study.

## References
1. https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion