Specific use cases driving SEPIO development fall into four categories, and have been evaluated to generate requirements and competency questions to inform the model. 

### 1. Data Integration
Biomedical databases provide varying accounts of evidence and provenance metadata to data consumers. The 'Integration' use case requires that the model represent the full diversity of scientific claims,  evidence, and provenance information across  target data sources, and is able to unify them under a coherent and compatible semantic framework. 

**Evidence types include**:
* Primary and derived data  values
* Statistical calculations describing data (e.g. p-values, z-scores, standard errors)
* Artifacts summarizing data (e.g. publications, reports, figures, evidence codes)
* Claims and conclusions from interpreting data 
* Background knowledge/assumptions of domain experts

**Provenance types include**:
* Processes used to generate data supporting an assertion
* Processes used to interpret data in support of an assertion (e.g. classification guidelines)
* Agents involved in these processes (persons, organizations)
* Resources used in these processes (model systems, reagents, instruments, software, etc.)
* Time and location these processes occurred

### 2. Data Discovery
It is often the case that scientists want to discover or filter information presented to them based on various aspects of the evidence and provenance of the information.  For example, the type of data or studies support a claim, the number of evidence lines supporting or refuting it, or specific agents responsible for the claims or their supporting data. The 'Discovery' use case requires that the model is able to support queries, filtering, and presentation of information to users based on such dimensions.

### 3. Evaluation of Scientific Claims
In order for researchers to trust and effectively use data, it is critical that they know where it came from and how it was produced. The 'Evaluation' use case requires that the model support critical evaluation of strength of an assertion based on its lines of evidence and provenance. To achieve this, the model must clearly distinguish distinct lines of evidence for a given assertion, capture when lines of evidence are conflicting, and when they support or refute a particular proposition. It must also track the provenance histories for an assertion through distinct lines of evidence, including the relationships between data, agents, and resources relevant to each.

### 4. Attribution
Linked to the provenance of a scientific claim is the notion of attribution of responsible agents. The 'Attribution' use case requires that the model supports attribution of agents who generate data used as evidence, and interpret it to support an assertion.  It must allow for attribution for the assertion separately from that for supporting data, and that for resources that support generation of data or evidence. It should also support transitive attribution - the capacity to infer a degree credit when data or resources are indirectly contribute to scientific claim.

### 5. Analysis
Evidence and provenance metadata can be used to answer questions about the state of our knowledge and drive new cycles of investigation.  For example, we might ask if there are certain factors (data or method types, asserting agents or guidelines) that are common for ‘controversial’ claims subject to conflicting lines evidence in a given field. Or seek to understand what researchers are most widely attributed for methods or data used supporting variant classifications in a given field.  We might also query this metadata to discover variants of uncertain significance where additional data of a given type may be useful in making a definitive classification.  
