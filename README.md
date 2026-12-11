
# Knowledge Editing for Large Language Models: A Survey

**University of Trier**  
M.Sc. Natural Language Processing  
Course: Trends in Machine Learning | Group 9b

## 1. Overview

Large Language Models (LLMs) may contain outdated or incorrect knowledge.
Retraining these models is computationally expensive and can affect
existing knowledge.

Knowledge-based Model Editing (KME) aims to update specific knowledge
without negatively affecting unrelated information.

**Research Question:** How can LLMs be updated efficiently while
preserving existing knowledge?

## 2. Research Paper

- **Authors:** Song Wang, Yaochen Zhu, Haochen Liu,
  Zaiyi Zheng, Chen Chen and Jundong Li
- **Year:** 2024
- **Paper:** [Read the original research paper](https://arxiv.org/abs/2310.16218v4)

## 3. Knowledge Editing Example

| Unedited LLM | Edited LLM |
|---|---|
| Did Messi win a FIFA World Cup? | Did Messi win a FIFA World Cup? |
| No | Yes, in 2022 |

The objective is to update the targeted fact while preserving
unrelated knowledge.

## 4. Methodology

```mermaid
flowchart TD
    A[New Knowledge] --> B[Knowledge Editing]
    B --> C[External Memorization]
    B --> D[Global Optimization]
    B --> E[Local Modification]
    C --> F[Edited LLM]
    D --> F
    E --> F
    F --> G[Evaluation]
```

### Comparison of Editing Strategies

| Strategy | Approach | Examples | Limitation |
|---|---|---|---|
| External Memorization | Store additional knowledge externally | SERAC, IKE, GRACE | Memory growth |
| Global Optimization | Optimize model parameters | MEND, RecAdam, SLAG | Computational cost |
| Local Modification | Update selected parameters | ROME, MEMIT, BIRD | Knowledge localization |

## 5. Evaluation Metrics

| Metric | Description |
|---|---|
| Accuracy | Correctness of the edited answer |
| Locality | Preservation of unrelated knowledge |
| Generality | Correct answers to paraphrased questions |
| Portability | Transfer to logically related facts |
| Retainability | Preservation of previous edits |
| Scalability | Ability to handle multiple edits |

## 6. Benchmark Datasets

The survey reviews 22 benchmark datasets.
Representative datasets include:

| Dataset | Test Samples | Purpose |
|---|---:|---|
| zsRE | 244,173 | Factual QA and paraphrases |
| CounterFact | 21,919 | Factual knowledge editing |
| MQuAKE-CF | 9,218 | Multi-hop reasoning |
| UKE | 2,478 | Unstructured knowledge editing |
| FEVER | 10,444 | Fact checking |

## 7. Key Findings

- Knowledge editing can avoid full model retraining.
- Locality and generality remain difficult to balance.
- Sequential edits may interfere with previous edits.
- Large-scale and unstructured knowledge editing remain challenging.

## 8. Future Directions

- Optimization-free editing
- Automatic discovery of editing targets
- Continual knowledge editing
- Robust knowledge editing
- Editable fairness

## 9. Research Poster

![Research Poster](images/poster.png)

[Download Research Poster (PDF)](Knowledge_Editing_Group_9b.pdf)

## 10. Group Members

| Name | Matriculation Number |
|---|---|
| Bilal Shahid | 1825045 |
| Naveen Krishnan | 1898670 |
| Manesh Kumar | 1906124 |

## Reference

Wang et al. (2024). Knowledge Editing for Large Language
Models: A Survey. arXiv:2310.16218.
