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

## BAckgroud

- **Conceptual Knowledge Graphs (CKGs):**
  - Conceptual models aid error detection, but traditional models (e.g., ER, UML) lack ontological semantics.
  - Ontologies enhance models’ representation accuracy and semantic quality.
  - Knowledge Graphs (KGs) link entities, supporting data integration and ML applications.
  - CKGs are "ontologically enriched KGs" for representing conceptual models.

- **Transformer-Based Node Classification:**
  - Transformers (e.g., BERT) capture word context in NLP, trained via pretraining and fine-tuning.
  - BERT adapts to graph data by encoding nodes as text, learning contextual node representations.
  - Fine-tuning tasks (MLM, SC) use BERT embeddings for node labeling.

- **Graph Neural Networks (GNNs):**
  - GNNs use message passing for local/global node context, useful in social networks, biology, and KGs.
  - Variants (GCN, GAT, GraphSAGE) offer diverse neighborhood aggregation.
  - GNNs combined with BERT embeddings enrich node-specific information.

## Related Work

- **Ontological Category Prediction**:
  - **Barcelos et al.**:
    - Rule-based approach with 37 rules for UFO semantics to predict stereotypes for eight class categories.
    - Accurate predictions in 15-20% of cases; often identifies correct stereotype in top 3.
  - **Keet et al.**: Decision tree for DOLCE categories; foundational ontology enrichment noted by Trojahn et al.
  - **Felipe et al.**: Mapping rules between Wordnet noun synsets and UFO constructs.
  - **RDF2Vec/OWL2Vec**:
    - RDF2Vec: Node embeddings with lexical terms, treating multi-word entities as single units.
    - OWL2Vec: Adds word compositions and OWL constraints.
  - **Junior et al.**: Classifies entities into top-level concepts with word embeddings and informal definitions.

- **Word Embeddings for Conceptual Modeling**:
  - **Efstathiou et al.**: Word2vec model on 15GB software engineering text.
  - **Lopez et al.**: Word2vec model for model-driven engineering (MDE) and conceptual modeling.

- **Synopsis of Contribution**:
  - **Comparison with Barcelos et al.**:
    - **Approach**: Barcelos is rule-based; this work uses deep learning on semantics and graph structure.
    - **Scope**: Barcelos focuses on class stereotypes; this work includes relations.
    - **Coverage**: Barcelos addresses eight classes; this work covers 21 classes, including rare ones.
  - Comparative analysis with Barcelos et al. and embeddings from Efstathiou et al. and Lopez et al.

## The GLaM4CM Framework

