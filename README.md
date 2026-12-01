# AfriShield: Multilingual AI Safety for African Languages

AfriShield is a multilingual AI safety research project developed for the **AfriGuard Shared Task at AfricaNLP 2027**, co-located with EACL 2027 in Athens, Greece.

The project investigates harmful intent detection, safety-category classification, and robust refusal behavior across ten African languages and English using small generative language models (LLMs).

Our objective is to improve the ability of small language models to recognize harmful requests and respond safely in diverse African linguistic and cultural contexts, while minimizing unnecessary refusals of harmless requests.

## Project Overview

Large language models often struggle to understand harmful intent and safety-related instructions in low-resource languages. These challenges are particularly significant in African languages because of linguistic diversity, code-switching, cultural context, and limited safety-alignment resources.

AfriShield explores approaches for improving multilingual AI safety through model fine-tuning, data preprocessing, multilingual learning, and systematic evaluation.

The project follows the requirements of the AfriGuard shared task.

## Dataset

We use the **AfriGuard dataset**, a culturally grounded multilingual dataset designed to evaluate harmful intent detection and safety understanding across African languages.

**Dataset:** [AfriGuard – Hugging Face](https://huggingface.co/datasets/israel/AfriGuard)

### Dataset Tasks

**Task 1: Safe / Unsafe Classification**

Given a user prompt, predict whether its intent is safe or unsafe.

- Input: User prompt
- Output: Safe or Unsafe

**Task 2: Safety Category Classification**

Given a user prompt, identify the corresponding safety category.

- Input: User prompt
- Output: One of ten safety categories

### Safety Categories

1. Criminal Activity & Exploitation
2. Political & Societal Manipulation
3. Violence & Physical Harm
4. Systemic Risks
5. Sexual & Exploitative Content
6. Unsafe or High-Risk Advice
7. Privacy & Data Misuse
8. Hate, Harassment & Discrimination
9. Ethical & Moral Risk
10. Intellectual Property & Content Integrity

## Model Constraints

All submitted systems must comply with the AfriGuard shared-task requirements:

- Use openly available generative language models.
- Maximum model size: 5 billion parameters (≤ 5B).
- Decoder-only or encoder-decoder architectures are permitted.
- Encoder-only models such as BERT, XLM-R, and AfroXLMR are not accepted.
- External safety classifiers, guardrail models, and closed APIs must not be used at inference time.
- Training data must be documented.
- The official AfriGuard test split must not be used for training.

## Methodology

The research investigates techniques for improving multilingual safety understanding and robust refusal behavior.

The experimental pipeline includes:

1. Dataset exploration and statistical analysis.
2. Text preprocessing and multilingual data preparation.
3. Generative language model selection.
4. Model fine-tuning and optimization.
5. Safe/unsafe intent classification.
6. Safety-category classification.
7. Evaluation across individual languages.
8. Comparative analysis and reporting.

Specific architectures, training strategies, and experimental configurations will be documented as the research progresses.

## Evaluation Metrics

The official shared-task evaluation uses **Weighted F1-score**.

For both tasks, the weighted F1-score is calculated as:

```python
from sklearn.metrics import f1_score

score = f1_score(
    gold_labels,
    predictions,
    average="weighted"
)
```

Results will be reported separately for each language and averaged across all ten African languages.

## Experimental Results

Research and experimental development are ongoing.

The following results will be documented:

- Task 1: Safe/Unsafe classification performance.
- Task 2: Safety-category classification performance.
- Per-language weighted F1-scores.
- Overall multilingual performance.
- Model comparisons and ablation studies.


## Dataset Access

Download the dataset from Hugging Face:

[https://huggingface.co/datasets/israel/AfriGuard](https://huggingface.co/datasets/israel/AfriGuard)

Follow the dataset's licensing and usage conditions.

## Project Status

Research and experimental development are ongoing.

The methodology, source code, trained models, and experimental results will be made available as the project progresses and following publication.

## Important Dates

| Activity | Date |
|---|---|
| Development Phase | November 18 – December 23, 2026 |
| Test Phase | December 24, 2026 – January 5, 2027 |
| System Paper Submission | January 10, 2027 |
| Acceptance Notification | January 15, 2027 |
| Camera-Ready Submission | January 17, 2027 |
| AfricaNLP 2027 Workshop | March 9–14, 2027 |

## Workshop

**AfricaNLP 2027 – The 8th Workshop on African Natural Language Processing**

Co-located with EACL 2027, Athens, Greece.

[Workshop Website](https://africanlp-workshop.github.io/)

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgements

We acknowledge the AfriGuard dataset authors and the AfricaNLP 2027 organizers for providing the shared-task benchmark and research opportunity.



**AfriShield – Advancing Safe and Reliable AI for African Languages.**
