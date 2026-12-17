# LLVM Project: Accident Dataset

Collision-type classification and situation-report (sitrep) generation on the [`picekl/accident`](https://www.kaggle.com/datasets/picekl/accident) Kaggle dataset, using large vision-language models.

## Notebooks

| Notebook | Purpose |
|---|---|
| `Ground_Truth_Labelling.ipynb` | Builds the ground-truth collision labels |
| `Classification_using_LLM.ipynb` | Collision classification with Claude and Gemini |
| `Classification_using_OpenAI_fixed.ipynb` | Collision classification with OpenAI, using the same split, frame, prompt and label snapping as the Claude/Gemini runs |
| `Generating_sitreps_using_VLMS.ipynb` | Generates situation reports from accident clips with VLMs |
| `Evaluation.ipynb` | Scores the SitReps: field accuracy/F1 vs. ground truth; narrative similarity with BLEU (sacrebleu `corpus_bleu`), ROUGE-L and rescaled BERTScore; LLM-as-a-judge (hallucination, relevance, actionability) |
| `Benchmark_all_clips_3_models.ipynb` | Collision-type benchmark on all 2,027 real clips: GPT-4.1 vs Gemini 3.8 Flash vs Claude Sonnet 5.5 (Kaggle or Colab) |
| `Benchmark_all_clips_3_models_colab.ipynb` | Same benchmark, Colab version that saves progress to Google Drive and resumes |

## Annotation tool

`annotation_tool.html` is a standalone browser tool for manually annotating accident clips. Open it in a browser, load the clip CSV and video folder, and export the annotations as CSV. It needs no server or install.

## Setup

The notebooks were written for Google Colab / Kaggle. API keys are read from **Colab Secrets** (🔑) or **Kaggle Secrets**. Never paste a key into a notebook:

- `OPENAI_API_KEY`
- `GEMINI_KEY`
- `ANTHROPIC_KEY`
- `KAGGLE_KEY` (to download the dataset on Colab)
