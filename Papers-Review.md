# Ontological Representation of FAIR Principles: A Blueprint for FAIRer Data Sources (CAiSE 23)

The FAIR principles, introduced in 2016 to enhance the Findability, Accessibility, Interoperability, and Reuse of datasets, have become widely adopted but still face challenges in consistent application. This research proposes the OntoUML FAIR Principles Schema, an ontological framework that clarifies ambiguous aspects of FAIR guidelines for better implementation. The schema, tested on genomic data, serves as a template for designing FAIR classification strategies and contributes to existing data guidelines.

## Paper structure

### 1. Introduction

- **1.1 Background on FAIR Principles**:
  - Since 2016, the FAIR (Findable, Accessible, Interoperable, Reusable) principles have been widely adopted in academia and industry, leading to various initiatives for FAIR-compliant implementations.

- **1.2 Implementation Challenges**:
  - Inconsistent interpretation of FAIR principles has led to diverse, potentially incompatible implementations due to:
    - Lack of specific definitions for implementation.
    - Limited detail on the intentions and implications in the original FAIR paper.

- **1.3 Need for Clarity in FAIR Principles**:
  - Some authors of the original FAIR paper later clarified the principles' intended interpretations and implementation guidelines to address three main questions:
    1. Current FAIRness of a resource.
    2. Target FAIRness level.
    3. Steps for improving FAIRness.

- **1.4 Role of Ontologies**:
  - Ontologies help in clarifying and sharing complex concepts. **OntoUML** is used as an ontologically-founded language (based on Unified Foundational Ontology) to represent FAIR principles for this purpose.

- **1.5 Research Objective**:
  - Propose the **OntoUML FAIR Principles Schema** to model FAIR principles ontologically, supporting clearer interpretations and applications.

- **1.6 Contributions of OntoUML FAIR Schema**:
  - Provides a shared interpretation of FAIR principles.
  - Offers a controlled vocabulary for semantic annotations.
  - Serves as a basis for FAIR evaluation metrics.
  - Supplies guidelines for operationalizing FAIR principles.

- **1.7 Schema Benefits**:
  - Enhances semantic annotations, making FAIR principles explicit to both humans and machines, and supports interoperability in information systems.

- **1.8 Paper Organization**:
  - Overview of FAIR principles.
  - Explanation of OntoUML and schema.
  - Genomics application for semantic annotation and operational guidelines.
  - Discussion and conclusion.

### 2. FAIR Guiding Principles Summary

#### 2.1 Origin & Purpose
- **Origin**: Proposed by Wilkinson et al., expanded by GO-FAIR.
- **Goal**: Enhance dataset utility for human and machine use through **Findability, Accessibility, Interoperability, and Reusability** (FAIR).

#### 2.2 Findability
- **Objective**: Make datasets easily discoverable.
  - **F1**: **Unique Identifier** — Use a globally unique, persistent identifier (e.g., URI).
  - **F2**: **Rich Metadata** — Metadata should be detailed, aiding discovery.
  - **F3**: **Data Identifier in Metadata** — Metadata explicitly links to the dataset.
  - **F4**: **Indexed in Searchable Resources** — (Meta)data should be searchable.

#### 2.3 Accessibility
- **Objective**: Enable access to datasets, even if data is unavailable.
  - **A1**: **Standard Communication Protocol** — Use open, free protocols with support for authorization as needed.
  - **A2**: **Metadata Accessibility** — Metadata remains accessible even if data is not.

#### 2.4 Interoperability
- **Objective**: Support integration with other datasets/systems.
  - **I1**: **Standard Language** — Use a standard, interpretable data format.
  - **I2**: **FAIR Vocabularies** — Use vocabularies that adhere to FAIR principles.
  - **I3**: **Qualified References** — Provide meaningful links to related (meta)data.

#### 2.5 Reusability
- **Objective**: Optimize datasets for reuse.
  - **R1**: **Rich Metadata** — Metadata should be detailed and relevant.
    - **R1.1**: **Data Usage License** — Specify usage rights and legal terms.
    - **R1.2**: **Provenance Information** — Include data origins and history.
    - **R1.3**: **Community Standards** — Follow standards for data compatibility.

### 3. Ontology Modelling

#### 3.1 OntoUML Overview
- **Foundations**: Based on Unified Foundational Ontology (UFO), providing formal ontological distinctions.
- **Types of Endurants**:
  - **Kinds**: Fundamental, essential properties (rigid types).
  - **Subkinds**: Subdivisions of kinds, capturing more specific essential traits.
  - **Phases & Roles**: Represent contingent (anti-rigid) properties; e.g., ‘being a puppy’ (Phase) and ‘being a husband’ (Role).
- **Sortals vs. Non-Sortals**:
  - **Sortals**: Identity and individuation principles (e.g., Kinds, Subkinds).
  - **Non-Sortals**: Shared properties across multiple kinds.

#### 3.2 Relationships and Dependencies
- **Relators**: Clusters of relational properties binding entities (e.g., enrollments).
  - **Existential/External Dependence**: Differentiates relationships; objects are distinct but interdependent.
- **RoleMixins**: Role classifications that span multiple kinds.
- **Components & Collectives**: Objects have parts; collectives feature uniform functional roles.

#### 3.3 Applying OntoUML to FAIR Principles
- **Findability & Interoperability**:
  - **Data & Metadata**: Data is collective; metadata describes context, forming a recursive chain that stops at Ground Data.
  - **Identifiers**: Data is assigned IDs via Identification Services for interoperability.
  - **Community Standards**: Data models align with community consensus for standards.

- **Accessibility**:
  - **Access Requirements**: Defines Open vs. Restricted Data with machine-readable access contracts.
  - **Protocols**: Requires authorization/authentication protocols governed by standards.

- **Reusability**:
  - **Rich Metadata**: Community-standardized metadata for relevance and provenance.
  - **Licensing**: Data usage licenses directed at target communities.

#### 3.4 OntoUML FAIR Schema as an Ontology
- **Ontology Definitions**:
  - **Ontological Unpacking**: Reveals foundational ontology in FAIR.
  - **Formal Specification**: OntoUML model captures FAIR as a shared conceptualization.
  - **OWL Knowledge Base**: OntoUML enables OWL generation, though this interpretation is debated.

### 4. Example Implementations Summary

- **Objective**: Demonstrate practical use of the proposed ontological schema.
- **Examples**:
  - **4.1 Semantic Annotation**: Annotation of BRCA1 gene data.
  - **4.2 Operationalizing Guidelines**: Refinement of FAIR principles for practical use.

#### 4.1 Semantic Annotation

- **BRCA1 Gene Data**:
  - **Source**: Gene Database from RefSeq.
  - **Data Files**:
    - **gene.fna**:
      - Contains DNA sequences.
      - Attributes:
        - **Sequence Data**: Long sequence starting with "GCTGAGAC…".
        - **Data Item ID**: "NC_000017.11" (FAIR principle F3).
    - **rna.fna**:
      - Contains RNA sequence, identified by ID "NM_007297.4".
    - **data_report.json**:
      - Includes metadata with attributes like chromosome, organism, and gene transcripts.
      - **Link**: Connects gene.fna and rna.fna using accessionVersion.

#### 4.2 Refining and Operationalizing Guidelines

- **Purpose**: Translate abstract FAIR principles into actionable guidelines.
- **Community Standards (R1.3)**:
  - Emphasizes **community consensus** in defining data standards (protocols, languages).
  - Highlights the need for **community-endorsed standards** to meet FAIR principles.
- **Implications**:
  - Data creators must align **accessibility requirements and standards** with community beliefs.
  - **Guideline Refinement**: Redefine principles like R1.3 to focus on community-driven standards, making FAIR principles more actionable.

### 5. Discussion

- **5.1 Refinement of FAIR Principles**:
  - Certain aspects of FAIR need clearer specifications (e.g., persistent identifiers, metadata attributes, data models).

- **5.2 Persistent Identifiers (F1)**:
  - Many databases lack persistent identifiers, impacting findability.

- **5.3 Metadata Attribute Consistency (F3)**:
  - Data ID should be standardized as a metadata attribute; current usage is inconsistent.

- **5.4 Data Model Updates (I1)**:
  - Continuous updating of data models is necessary to align with FAIR and domain standards.

- **5.5 Explained Keys & Extrinsic Values (I2 & I3)**:
  - Scientific data sources need consistent terminology; lack of controlled vocabulary complicates interoperability.

- **5.6 Metadata Accessibility (A2)**:
  - Metadata should be accessible even if data isn’t; this is inconsistently applied.

- **5.7 Community Standards Ambiguity (R1.3)**:
  - Unclear who defines standards; lack of authority in some fields (e.g., proteins) limits FAIR compliance.

- **5.8 FAIR Principle Asymmetry**:
  - "Findable" is tech-based, "Interoperable" is conceptually complex and under-defined.

- **5.9 Community Roles in Standards**:
  - Clarity needed on who defines standards and how they’re applied; impacts metadata richness.

- **5.10 Ambiguity of "Rich" Metadata**:
  - "Rich" is vaguely defined; may relate to structure or community relevance, affecting usability across domains.

- **5.11 Need for Consensus**:
  - Without community standards, metadata quality suffers, impacting findability, interoperability, and reusability.

### 6. Conclusion

- **6.1 FAIR Principles in Data Science**: Adoption of FAIR principles is crucial and widely recognized in data science.
- **6.2 OntoUML FAIR Principles Schema**: Proposed an ontologically grounded schema to extend existing FAIR principles adoption.
- **6.3 Effectiveness**: Application of the schema proved effective, supporting FAIR principles implementation.
- **6.4 Future Research**: Further research needed to:
  - Apply the schema in diverse contexts.
  - Refine it to fully support all FAIR principles.









CAiSE 23
--------
Where Are the Readings Behind Your Concept Maps? Annotation-driven
Ontological Representation of FAIR Principles: A Blueprint for FAIRer
Enabling Representation Learning in Ontology-Driven Conceptual
DOML: A New Modelling Approach to Infrastructure-as-Code
Task Completeness Assessments in the Evolution of Domain-Specific
Lessons Learned in Model-Based Reverse Engineering of Large Legacy

CAiSE 2024
----------
A Model-Driven Framework to Support Portfolio Management Under Uncertainties
A Graph Language Modeling Framework for the Ontological Enrichment of Conceptual Models
Designing Virtual Knowledge Graphs
Configuring and Validating Multi-aspect Risk Knowledge for Industry 4.0 Information Systems

CAiSE Legal
-----------
Detecting Deviations Between External and Internal Regulatory Requirements for Improved Process Compliance Assessment

CAiSE KG Extraction
----------------------
Bridging Research Fields: An Empirical Study on Joint, Neural Relation Extraction Techniques