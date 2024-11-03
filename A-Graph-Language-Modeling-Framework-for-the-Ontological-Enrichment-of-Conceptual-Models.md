# A Graph Language Modeling Framework for the Ontological Enrichment of Conceptual Models

## Abstract

- **Conceptual Models (CMs)**: Structure and communicate information in information systems.
- **Issue**: Lack of domain-specific semantics leads to inconsistent interpretations.
- **Ontology-Driven Languages**: Use ontological categories (stereotypes) from foundational ontologies.
- **Traditional CMs**: Often ontologically-neutral (e.g., UML, ER).
- **Benefits of Ontological Enrichment**: Enhances model evaluation, meaning negotiation, interoperability, and complexity management.
- **Challenge**: Manually adding stereotypes to legacy models is infeasible.
- **Proposed Solution**: 
  - Graph language modeling framework using fine-tuned language models and graph neural networks (GNNs) for stereotype prediction.
- **Result**: Outperforms existing methods in stereotype prediction (validated through extensive evaluation).

## Introduction

- **Conceptual Models (CMs)**: Aid in understanding systems among stakeholders in information systems.

- **Ontologies in Modeling**:
  - Evaluate model accuracy and real-world representation.
  - **Unified Foundational Ontology (UFO)**: Defines core concepts (types, roles) for clarity; basis for **OntoUML**, enhancing model quality with aligned syntax and semantics.

- **OntoUML Benefits**:
  - Supports semantic interoperability, analysis, modularization, and database design.
  - Enriching ontologically-neutral models (e.g., UML) adds value but is challenging manually.

- **Automated Enrichment**:
  - Prior GNN-based methods for OntoUML enrichment; this work improves accuracy by combining **Transformer-based Language Models (PLMs)** and **GNNs**.

- **GLaM4CM Framework**:
  - Uses **Knowledge Graphs (CKG)** for model tasks (autocompletion, classification, enrichment).
  - Addresses key issues:
    - **Context**: Adds neighboring node context for improved stereotype prediction.
    - **PLM Finetuning**: Custom finetuning for OntoUML data.
    - **Label Propagation**: Uses stereotypes of labeled nodes to predict others.

- **Evaluation**:
  - Shows improved stereotype prediction and model performance using OntoUML FAIR dataset.
  - Code available on GitHub for reproduction and further research.

- **Paper Outline**:
  - Background (Sect. 2), advances (Sect. 3), contributions (Sect. 4), experimental results (Sect. 5), discussion (Sect. 6), and conclusion (Sect. 7).


