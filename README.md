# Exhaustive Token-Level Annotation of Episodic and Semantic Memory in Autobiographical Narratives

## Overview

This project investigates the **automatic token-level annotation of autobiographical interview narratives**, with the objective of distinguishing between **episodic memory** and **semantic memory** segments.

Autobiographical memory plays a fundamental role in human cognition and identity construction. In cognitive neuropsychology, episodic memory refers to the recollection of personally experienced events anchored in time and space, whereas semantic memory concerns decontextualized, general knowledge about oneself or the world.

Manual annotation of such narratives is time-consuming, costly, and subject to inter-annotator variability. This project proposes a robust **Transformer-based NLP framework** to automate this process in a clinically realistic setting.

---

## Research Objective

The central research question addressed in this work is:

> How can we design a model capable of automatically annotating autobiographical narratives by distinguishing episodic from semantic memory segments, while ensuring robustness and cross-patient generalization in a constrained clinical dataset?

---

##  Task Formulation

The problem is formulated as a **sequence labeling task** using the BIO tagging scheme:

- `B-E` / `I-E` → Episodic memory segments  
- `B-S` / `I-S` → Semantic memory segments  
- `O` → Outside  

Evaluation is performed at the **span level** using standard metrics:
- Precision
- Recall
- Macro-F1
- Weighted-F1
- Accuracy

---

## Methodology

### Pre-trained Language Models

We evaluate several Transformer-based models adapted for French clinical narratives:

- **CamemBERT**
- **ModernCamemBERT**
- DeBERTa-based architectures

These models are fine-tuned for token-level classification.

---

### Sentence-Level Segmentation (H1)

Interviews are segmented into sentences before training.

This reduces contextual noise and:
- Improves linguistic homogeneity
- Facilitates boundary detection
- Enhances macro-F1 performance

---

### Strict Patient-Wise Splitting

To prevent information leakage and ensure realistic evaluation:

- No sentence from the same patient appears in both train and test sets.
- 5-fold cross-validation is performed at the **patient level**.

This setup enforces true **cross-patient generalization**, which is critical in clinical NLP.

---

### Dynamic Patient-Wise Sampling (H2)

To mitigate imbalance across patients:

- Each training epoch samples a balanced number of sentences per patient.
- This prevents overfitting to dominant narrative styles.
- It enhances robustness and generalization.

---

### Multi-Task Learning Framework (H3)

We introduce a **multi-task learning (MTL)** setup:

- Primary task: Token-level BIO tagging
- Auxiliary task: Global interview-level prediction (memory distribution signals)

This multi-level supervision:
- Encourages coherent internal representations
- Improves discrimination between linguistically similar memory types

---

## Key Challenges

This task presents several domain-specific difficulties:

- Strong linguistic similarity between episodic and semantic memory
- Limited and imbalanced dataset
- High inter-individual variability in narratives
- Clinical constraints (small sample size, high ambiguity)

Error analysis reveals that most confusions arise from subtle contextual differences rather than lexical cues alone.

---

## Contributions

This work provides:

1. **Formalization of episodic/semantic distinction** as a token-level sequential annotation task in clinical French narratives.
2. **Systematic evaluation** of segmentation, dynamic sampling, and multi-task learning.
3. **Strict experimental protocol** preventing patient-level data leakage.
4. **Detailed error analysis** highlighting linguistic ambiguity as the main source of model confusion.
5. A computational bridge between **clinical neuropsychology and NLP**.

---

## Results

Our experiments show that:

- Sentence-level segmentation improves macro-F1.
- Dynamic patient-wise sampling enhances generalization.
- Multi-task learning improves robustness under constrained data.
- ModernCamemBERT provides the best overall trade-off between precision and recall.

The proposed framework significantly improves cross-patient robustness while maintaining strong span-level coherence.

---

## Keywords

Autobiographical Memory · Episodic Memory · Semantic Memory · Clinical NLP · Transformer Models · CamemBERT · Multi-Task Learning · Sequence Labeling · Token Classification · Neuropsychology

---

## Authors

- **Eldis Ymeraj** — University of Caen Normandy  
- **Redwan Omari** — University of Caen Normandy  

---

## License

This project is released for academic and research purposes.

---

## Future Directions

- Integration of explicit linguistic features (tense, temporal markers)
- Hierarchical modeling (sentence + interview-level encoding)
- Larger annotated clinical corpora
- Alignment with neurocognitive theoretical frameworks

---