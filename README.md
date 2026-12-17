# IIT Patna · Indian Cultural Reasoning — Annotation & Model Experiments

My work on **VIRAASAT**, a multi-hop question-answering benchmark for Indian culture, done at the **Drisha Lab, IIT Patna** (AI-NLP-ML Lab) under **Prof. Sriparna Saha**, May – Dec 2025.

> **Paper:** *VIRAASAT: Traversing Novel Paths for Indian Cultural Reasoning* — Surana, Maji, Vats, Ghosh, Saha, Sheth. [arXiv:2602.18429](https://arxiv.org/abs/2602.18429) (2026)

## My role

**Research Data Annotator and model-evaluation contributor** on the VIRAASAT benchmark, one of 13 student annotators. I built the cultural-artifact and question data, and wrote the Python code to run and evaluate language models on it. The paper credits the annotation team as a group; I am not a listed author.

## What I did

**1. Annotation**
- Curated cultural artifacts and wrote and checked multi-hop questions, covering **28 states, 8 Union Territories and 13 cultural attributes** (history, festivals, cuisine and others).
- Annotation quality was measured at **Cohen's κ = 0.92** (inter-annotator agreement, as reported in the paper).

**2. Running models on the dataset** (`3_Models_for_Submission/`)
Python and Hugging Face Transformers notebooks that run batches of questions through open models on GPU, with memory clean-up between runs and results saved as they go:

| Notebook | Model |
|---|---|
| `1Anjali_Llama 3.1-8B.ipynb` | Llama 3.1-8B-Instruct |
| `2Anjali_Llama 3.2-3B.ipynb` | Llama 3.2-3B |
| `3Anjali_Phi-4-mini-flash.ipynb` | Phi-4-mini-flash-reasoning |
| `AnjaliQwen.ipynb`, `1.ipynb` | Qwen2.5 (1.5B and 3B Instruct) |
| `Anjali_MultiModel_LLaMA_Phi.ipynb` | Llama and Phi in one run |
| `Telugu_Reference.ipynb` | Indic-Gemma-7B (Navarasa), as a Telugu reference |

These were exploratory runs during the project. The results reported in the paper are the authors' own and are not reproduced here.

**3. Dataset analysis** (`QUESTION_COUNT/`, `WordCloud/`)
- Counts of questions per state and per attribute, to check the dataset was balanced.
- Word clouds and frequency tables of the artifacts and named entities.

## Repository layout

```
3_Models_for_Submission/   model-inference notebooks
QUESTION_COUNT/            per-state / per-attribute question counts
WordCloud/                 named-entity and artifact word clouds
IITP.ipynb                 early exploration and setup
```

## Tools
Python · pandas · NumPy · PyTorch · Hugging Face Transformers · Jupyter

## Acknowledgement
Thanks to Prof. Sriparna Saha and the Drisha Lab team at IIT Patna for the opportunity, and to the VIRAASAT authors and annotation team.
