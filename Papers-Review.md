# Ontological Representation of FAIR Principles: A Blueprint for FAIRer Data Sources (CAiSE 23)

The FAIR principles, introduced in 2016 to enhance the Findability, Accessibility, Interoperability, and Reuse of datasets, have become widely adopted but still face challenges in consistent application. This research proposes the OntoUML FAIR Principles Schema, an ontological framework that clarifies ambiguous aspects of FAIR guidelines for better implementation. The schema, tested on genomic data, serves as a template for designing FAIR classification strategies and contributes to existing data guidelines.

## Paper structure
### Introduction

- **Background on FAIR Principles**:
  - Since 2016, the FAIR (Findable, Accessible, Interoperable, Reusable) principles have been widely adopted in academia and industry, leading to various initiatives for FAIR-compliant implementations.

- **Implementation Challenges**:
  - Inconsistent interpretation of FAIR principles has led to diverse, potentially incompatible implementations due to:
    - Lack of specific definitions for implementation.
    - Limited detail on the intentions and implications in the original FAIR paper.

- **Need for Clarity in FAIR Principles**:
  - Some authors of the original FAIR paper later clarified the principles' intended interpretations and implementation guidelines to address three main questions:
    1. Current FAIRness of a resource.
    2. Target FAIRness level.
    3. Steps for improving FAIRness.

- **Role of Ontologies**:
  - Ontologies help in clarifying and sharing complex concepts. **OntoUML** is used as an ontologically-founded language (based on Unified Foundational Ontology) to represent FAIR principles for this purpose.

- **Research Objective**:
  - Propose the **OntoUML FAIR Principles Schema** to model FAIR principles ontologically, supporting clearer interpretations and applications.

- **Contributions of OntoUML FAIR Schema**:
  - Provides a shared interpretation of FAIR principles.
  - Offers a controlled vocabulary for semantic annotations.
  - Serves as a basis for FAIR evaluation metrics.
  - Supplies guidelines for operationalizing FAIR principles.

- **Schema Benefits**:
  - Enhances semantic annotations, making FAIR principles explicit to both humans and machines, and supports interoperability in information systems.

- **Paper Organization**:
  - Overview of FAIR principles.
  - Explanation of OntoUML and schema.
  - Genomics application for semantic annotation and operational guidelines.
  - Discussion and conclusion.

### FAIR Guiding Principles Summary

#### 1. Origin & Purpose
- **Origin**: Proposed by Wilkinson et al., expanded by GO-FAIR.
- **Goal**: Enhance dataset utility for human and machine use through **Findability, Accessibility, Interoperability, and Reusability** (FAIR).

#### 2. Findability
- **Objective**: Make datasets easily discoverable.
  - **F1**: **Unique Identifier** — Use a globally unique, persistent identifier (e.g., URI).
  - **F2**: **Rich Metadata** — Metadata should be detailed, aiding discovery.
  - **F3**: **Data Identifier in Metadata** — Metadata explicitly links to the dataset.
  - **F4**: **Indexed in Searchable Resources** — (Meta)data should be searchable.

#### 3. Accessibility
- **Objective**: Enable access to datasets, even if data is unavailable.
  - **A1**: **Standard Communication Protocol** — Use open, free protocols with support for authorization as needed.
  - **A2**: **Metadata Accessibility** — Metadata remains accessible even if data is not.

#### 4. Interoperability
- **Objective**: Support integration with other datasets/systems.
  - **I1**: **Standard Language** — Use a standard, interpretable data format.
  - **I2**: **FAIR Vocabularies** — Use vocabularies that adhere to FAIR principles.
  - **I3**: **Qualified References** — Provide meaningful links to related (meta)data.

#### 5. Reusability
- **Objective**: Optimize datasets for reuse.
  - **R1**: **Rich Metadata** — Metadata should be detailed and relevant.
    - **R1.1**: **Data Usage License** — Specify usage rights and legal terms.
    - **R1.2**: **Provenance Information** — Include data origins and history.
    - **R1.3**: **Community Standards** — Follow standards for data compatibility.

#### OntoUML Overview
- **Foundations**: Based on Unified Foundational Ontology (UFO), providing formal ontological distinctions.
- **Types of Endurants**:
  - **Kinds**: Fundamental, essential properties (rigid types).
  - **Subkinds**: Subdivisions of kinds, capturing more specific essential traits.
  - **Phases & Roles**: Represent contingent (anti-rigid) properties; e.g., ‘being a puppy’ (Phase) and ‘being a husband’ (Role).
- **Sortals vs. Non-Sortals**:
  - **Sortals**: Identity and individuation principles (e.g., Kinds, Subkinds).
  - **Non-Sortals**: Shared properties across multiple kinds.

#### Relationships and Dependencies
- **Relators**: Clusters of relational properties binding entities (e.g., enrollments).
  - **Existential/External Dependence**: Differentiates relationships; objects are distinct but interdependent.
- **RoleMixins**: Role classifications that span multiple kinds.
- **Components & Collectives**: Objects have parts; collectives feature uniform functional roles.

#### Applying OntoUML to FAIR Principles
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

#### OntoUML FAIR Schema as an Ontology
- **Ontology Definitions**:
  - **Ontological Unpacking**: Reveals foundational ontology in FAIR.
  - **Formal Specification**: OntoUML model captures FAIR as a shared conceptualization.
  - **OWL Knowledge Base**: OntoUML enables OWL generation, though this interpretation is debated.

### Example Implementations Summary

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