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

- **Framework Overview**: End-to-end system for training/fine-tuning language models and GNNs.

- **CKG Transformation & Context Generation**:
  - **OntoUML to CKG**: Transforms OntoUML model into a CKG with simplified node attributes (label, stereotype).
  - **Neighbor Context**: Creates node data with paths to neighbors within specified hops to enhance contextual info.

- **Problem Definition**:
  - **Node Stereotype Prediction**: Uses language models to embed node text and GNNs for node classification.

- **GLaM4CM Architecture**:
  - **Data Preparation**: Splits nodes (80% training, 20% testing), masking labels in MLM tasks.
  - **Training**: Finetunes BERT for Masked Language Modeling (MLM) and Sequence Classification (SC).
  - **GNN Node Classification**: Uses BERT embeddings with GNNs to integrate graph structure.

## Framework Evaluation Summary

- **Dataset & Setup**:
  - **Dataset**: 144 OntoUML models, evaluating four, 21, and eight frequent stereotypes.
  - **Node Paths**: Tested max hops (k = 1, 2, 3); k = 0 (no contextual info).
  - **Embeddings**: Compared BERT (pre-trained), GLoVE, finetuned MLM, SC, and combined MLM+SC.

- **Model & Hyperparameters**:
  - **GNN Model**: GraphSage with two layers, learning rate = 0.01.
  - **Validation**: Five-fold cross-validation for robustness.

- **Results**:
  - **Seen Graphs**:
    - Finetuned embeddings + GNN improved accuracy, especially with k = 2.
    - Accuracy up to 83.1% (MLM+SC+GNN) vs. 57.4% (baseline GLoVE).
  - **Unseen Graphs**:
    - Finetuned embeddings generalized better, with accuracy up by 20%.
    - Limited accuracy gain on unseen graphs compared to seen.

- **Comparison with Rule-Based Approach**:
  - Outperformed rule-based method significantly:
    - **Accuracy@1** and **Accuracy@2** up by over 60%.
    - **Accuracy@3** improved by 4%.

- **Conclusions**:
  - Finetuned embeddings + GNN capture both linguistic and structural graph info.
  - Contextual paths (k = 2) were optimal, enhancing predictive performance.

## Discussion

- **Objective**: Discuss GLaM4CM results, automation, cross-domain transfer, and applications.

- **Results**:
  - Predicts stereotypes without explicit rules (e.g., "event" and "role").
  - Outperforms rule-based methods, which lack exhaustive coverage.

- **Automation in ODCM**:
  - Assists UML modelers with concept recommendations, not full automation.
  - Data-driven approach > rule-based for relational accuracy (e.g., "Person" as "kind").

- **Cross-Domain Transfer**:
  - Achieves 65% accuracy in zero-shot scenarios.
  - Comparable to industry models; will improve with more ODCM data and fine-tuning.

- **Framework Flexibility**:
  - Supports various PLMs (e.g., BERT, GPT) and GNNs (e.g., GCN, GATConv).
  - Applicable across modeling languages with CKG transformation.

- **Applications**:
  - **AI-Based ODCM**: Recommends metamodel elements.
  - **Domain Classification**: Uses embeddings for model clustering.
  - **Semantic Search**: Enables ontologically rich model search.

- **Threats to Validity**:
  - **Data Size**: Small dataset mitigated with cross-validation.
  - **Construct**: Avoided data leakage by limiting stereotype info to training nodes.
  - **Internal**: Tuned parameters to prevent overfitting.
  - **External**: Future work on diverse datasets for generalizability.
