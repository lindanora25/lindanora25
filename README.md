# Linda Lee — ML/AI Software Engineer 👋

I build **production-minded ML systems** with measurable evaluation: **LLMs (RAG, SFT/DPO)** and **drift-aware tabular ML**.

## 🚀 Featured Projects

### 1) Multimodal Product Search Suit (OpenCLIP + FAISS)

- Built an e-commerce **multimodal retrieval** system for **text→image** and **image→image** search using **OpenCLIP (ViT-B/32)** embeddings + **FAISS** Top-K vector search
- **Domain contrastive fine-tuning** improved retrieval quality on ABO-mini:
  - Test **Text→Image R@1: 0.5885 → 0.6904**, **R@5: 0.8279 → 0.9154**, **MRR: 0.7001 → 0.7958**
- Trained a **supervised product classifier** on top of the same backbone embeddings (ABO categories), and analyzed **long-tail / imbalanced labels** (macro-F1 sensitivity + confusion patterns)
- Includes a **Gradio demo** + evaluation scripts
- Tech: **PyTorch, OpenCLIP, FAISS, Gradio**

- Repo: https://github.com/lindanora25/multimodal-search-suite

### 2) CiteWise — Local-first PDF RAG with page citations

- Q&A + summarization with **retrieved evidence preview** and **page citations**
- Evaluation harness: **pass@1**, **citation hit-rate**, **latency**, **abstention accuracy**
- Tech: **LangChain, embeddings + vector search, Gradio, Docker**
- Repo: https://github.com/lindanora25/citewise-pdf-rag

### 3) Aligning Language Models — Base vs SFT vs DPO (UltraFeedback) on Mistral-7B

- Compare **Base vs SFT vs DPO** behavior changes on instruction-following and structured outputs
- Pairwise preference tuning: **chosen vs rejected** data
- Tech: **Hugging Face, PEFT/QLoRA, TRL, evaluation harness**
- Repo: https://github.com/lindanora25/alignment-dpo-llm

### 4) IEEE-CIS Fraud Detection — Drift & Leakage-Aware ML

- Time-aware splits, leakage checks, calibration, and **operating-point evaluation** (Recall @ fixed FPR)
- Models: **LightGBM, XGBoost, Logistic Regression**
- Repo: https://github.com/lindanora25/ieee-fraud-detection

## 🧰 Core Stack

**Python, PyTorch, Tensorflow, Hugging Face Transformers, LangChain, scikit-learn, LightGBM, XGBoost, Docker, Linux, Git**

## 📌 What I care about

- **Evaluation-first** ML (metrics, failure cases, ablations)
- **Reproducibility** (configs, seeds, one-command runs)
- **Deployment-minded** systems (latency, monitoring, cost)

## 📫 Connect

- LinkedIn: www.linkedin.com/in/linda-lee-2b25b41b8

- GitHub: https://github.com/lindanora25
