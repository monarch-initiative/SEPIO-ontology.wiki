**Definition:** Statements are sentences that declare a definitive or proposed fact.

**Subtypes:** `Study Finding`, `Assertion`

**Description:**
Statements express something about the world or one's experience of it that may or may not be true. The identity of a particular Statement is dependent upon (1) what it reports as true (its semantic content), (2) the Agent stating it, and (3) the occasion on which the statement is made. 

**Examples:** 
- The phrase "_the pink elephant_" describes an entity, but is not a Statement as it has no truth value. 
- The sentence "_pink elephants are hilarious_" makes a claim that is a matter of opinion that has no objective truth value, and is therefore not a Statement.
- The sentence "_the pink elephant is in the room_" **is** a Statement as this can be evaluated for its objective truth. 

## Scope and Usage
SEPIO defines two high-level Statement subtypes:  
1. `Study Findings` are Statements reporting observations made in the context of a scientific experiment or study, describing what an agent observed, what a device recorded, and/or what mathematical calculations were made in the course of the  study. Findings are unequivocably true in that they merely report an Agent's experience of the world. They describe only what was observed, recorded, or calculated, and not more general conclusions that may have been inferred from such findings. As such, the scope of a Finding is limited to the direct participants in the study - describing the instances observed or recorded in the study.  It makes no broader inference or conclusion about types or classes to which these instances belong.  
A finding is therefore considered as a matter of fact, rather than a propositional assertion that may or may not be true. This does not mean that the observations it reports are necessarily accurate or correct - only that they were indeed made in a particular study. For example, the finding that "Sequencing of DNA from patient X revealed an A->T mutation at position 2143 in gene Y" is a matter of fact, even if the finding is an artifact of an erroneous sequence read, or the sequencing coverage is so low that this finding may be wrong. Metadata about the finding, such as sequencing methods used, coverage or read depth, are recorded so users can judge for themselves whether the objectively reported finding accurately reflects the biology it describes.

2. `Assertions` are Statements that put forth a particular proposition as true.  Unlike Findings, Assertions derive from some degree of inference based on the evaluation of evidence, and state a proposition that may or may not be true. More on Assertions can be found here [[1](https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion)].

This distinction between Findings and Assertions is important because the ultimate truth of a Finding does not depend on an evaluation of evidence in the same way that the truth of and Assertion does.  Accordingly, any data related to an Finding is not treated as evidence, and captured as supporting data for the Finding.

## References
1. https://github.com/monarch-initiative/SEPIO-ontology/wiki/Assertion