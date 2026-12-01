# Generative AI & Large Language Models — Lab Notebooks

A set of four hands-on Jupyter notebooks that introduce the core building blocks of modern generative AI: text generation, prompt engineering, embeddings and semantic search, and Retrieval-Augmented Generation (RAG). Each notebook includes learning outcomes, runnable demos, student exercises and worked solutions.

All labs use small, open Hugging Face models, so **no API key is required** and they run on a free Google Colab CPU/GPU runtime.

## Contents

| # | Notebook | Topics | Models used |
|---|----------|--------|-------------|
| 1 | `01_LLM_Text_Generation.ipynb` | Tokenization, autoregressive generation, greedy decoding vs. sampling, `temperature`, `top_k`, `top_p`, `max_new_tokens` | `distilgpt2` |
| 2 | `02_Prompt_Engineering.ipynb` | Zero-shot, one-shot and few-shot prompting, role/audience/context/format prompts, structured JSON output and its limits | `distilgpt2` |
| 3 | `03_LLM_Embeddings_and_Semantic_Search.ipynb` | Sentence embeddings, cosine similarity, nearest-neighbour semantic search, failure cases | `sentence-transformers/all-MiniLM-L6-v2` |
| 4 | `04_RAG_Document_QA.ipynb` | Chunking with overlap, vector retrieval, grounded answer generation, with vs. without context, optional PDF question answering | `all-MiniLM-L6-v2` + `google/flan-t5-small` |

## Learning outcomes

After completing the labs you will be able to:

- Load a pretrained causal language model and tokenizer, and explain how text becomes token IDs.
- Compare decoding strategies and tune generation parameters.
- Write effective prompts using examples, roles, context and output constraints.
- Convert text into embeddings and rank documents by cosine similarity.
- Build a minimal RAG pipeline: chunk → embed → retrieve → generate.
- Recognise limitations such as hallucination, invalid JSON from small models, and misleading semantic matches.

## Getting started

### Option A: Google Colab (recommended)
1. Upload a notebook to [Google Colab](https://colab.research.google.com/) or open it from GitHub.
2. Run the first cell to install dependencies.
3. Run the remaining cells in order.

### Option B: Run locally
```bash
git clone <your-repo-url>
cd Generative-AI-Large-Language-Models

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install jupyter transformers torch sentence-transformers scikit-learn pypdf
jupyter notebook
```

> **Note:** The optional PDF-upload cell in notebook 4 uses `google.colab.files`, which only works in Colab. Locally, replace it with a normal file path passed to `pypdf.PdfReader`.

## Dependencies

| Notebook | Packages |
|----------|----------|
| 01, 02 | `transformers`, `torch` |
| 03 | `sentence-transformers`, `scikit-learn` |
| 04 | `transformers`, `sentence-transformers`, `pypdf` (plus `scikit-learn`, `torch`) |

Models are downloaded automatically from the Hugging Face Hub on first run (an internet connection is needed once).

## Suggested order

Work through the notebooks in numeric order. Each one builds on the previous:

1. **Generation** shows how an LLM produces text.
2. **Prompting** shows how to steer it without changing its weights.
3. **Embeddings** shows how to represent and search meaning.
4. **RAG** combines embeddings and generation to ground answers in your own documents.

## Notes and limitations

- The models are intentionally small so the labs run quickly. Outputs can be repetitive, off-topic or factually wrong; that is part of what the labs demonstrate.
- Sampling results vary between runs unless a seed is set (`set_seed`).
- Prompting for JSON does **not** guarantee valid JSON — always validate.
- Similarity scores are useful for ranking, but a high score does not guarantee relevance or correctness.
- Grounding a model in retrieved context reduces, but does not eliminate, hallucinations.

## License

Add a license of your choice (e.g. MIT) before publishing.
