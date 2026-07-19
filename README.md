# Token-Level Annotation of Episodic and Semantic Memory

Transformer-based NLP pipeline for automatically identifying episodic and semantic memory segments in French autobiographical clinical narratives.

## At a glance

- **Task:** token classification / sequence labeling
- **Language:** French
- **Labels:** BIO scheme for episodic and semantic spans
- **Models:** CamemBERT, ModernCamemBERT, and DeBERTa-based architectures
- **Evaluation:** strict patient-level cross-validation
- **Domain:** clinical NLP and neuropsychology

## Problem

Episodic memory describes personally experienced events anchored in time and space, whereas semantic memory concerns general, decontextualized knowledge. Manually annotating these distinctions in clinical narratives is time-consuming and can vary between annotators.

This project investigates whether Transformer models can automate the annotation while preserving cross-patient generalization on a limited and imbalanced clinical dataset.

## Task formulation

The problem is formulated as a sequence-labeling task using the BIO scheme:

- `B-E` / `I-E`: episodic memory segment
- `B-S` / `I-S`: semantic memory segment
- `O`: outside an annotated segment

Evaluation is performed at span level using precision, recall, macro-F1, weighted-F1, and accuracy.

## Experimental pipeline

1. Prepare and normalize the interview corpus.
2. Segment interviews into sentences to reduce contextual noise.
3. Convert annotations to BIO labels.
4. Fine-tune Transformer models for token classification.
5. Evaluate with five-fold patient-level cross-validation.
6. Analyze errors and cross-patient generalization.

## Leakage-safe evaluation

All sentences from one patient remain in the same data split. This prevents patient-specific language patterns from appearing in both training and evaluation data and provides a more realistic measure of generalization.

## Investigated approaches

### Sentence-level segmentation

Interviews are segmented into sentences before training to improve linguistic consistency and boundary detection.

### Dynamic patient-wise sampling

Training samples are balanced across patients at each epoch to limit overfitting to the most represented narrative styles.

### Multi-task learning

The main BIO-tagging task is combined with an auxiliary interview-level prediction objective to encourage more coherent internal representations.

## Main observations

- Sentence-level segmentation improves macro-F1.
- Patient-wise sampling improves generalization across narrative styles.
- Multi-task learning increases robustness under limited-data conditions.
- ModernCamemBERT provides the best overall balance between precision and recall in the conducted experiments.
- Remaining errors are mainly caused by contextual ambiguity rather than simple lexical cues.

## Key challenges

- Strong linguistic similarity between episodic and semantic content
- Small and imbalanced clinical dataset
- High variability between patients
- Ambiguous segment boundaries

## Technologies

Python · PyTorch · Hugging Face Transformers · CamemBERT · ModernCamemBERT · Pandas · BIO tagging · token classification

## Authors

- Eldis Ymeraj — University of Caen Normandy
- Redwan Omari — University of Caen Normandy

## Usage note

The clinical corpus is not included in this public repository. The project is shared for academic and research purposes.

## Future work

- Integrate explicit linguistic features such as tense and temporal markers
- Explore hierarchical sentence/interview representations
- Evaluate on larger annotated clinical corpora
- Strengthen alignment with neurocognitive theory
