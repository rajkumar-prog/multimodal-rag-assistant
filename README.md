# 🔍 Multimodal RAG Assistant

> A production-grade Retrieval-Augmented Generation system that understands both images and text — powered by LLaVA, Pinecone, W&B Weave, and FastAPI.
> Built to demonstrate Google/DeepMind-style multimodal AI engineering.

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://python.org)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-yellow)](https://huggingface.co)
[![Pinecone](https://img.shields.io/badge/Pinecone-VectorDB-teal)](https://pinecone.io)
[![W&B](https://img.shields.io/badge/W%26B-Weave-orange)](https://wandb.ai)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-green)](https://fastapi.tiangolo.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🎯 Project Overview

This system accepts a user query (text, image, or both), retrieves semantically relevant context from a vector database, and generates grounded, accurate answers using a vision-language model. The full pipeline is instrumented with W&B Weave for observability, tracing, and evaluation — mirroring production LLM infrastructure at AI-first companies.

---

## 🏗️ Architecture

```
User Input (Text + Optional Image)
              │
              ▼
┌─────────────────────────┐
│   Multimodal Encoder    │  ← CLIP (image) + sentence-transformers (text)
└────────────┬────────────┘
             │  embeddings
             ▼
┌─────────────────────────┐
│    Pinecone Vector DB   │  ← similarity search → top-k context chunks
└────────────┬────────────┘
             │  retrieved context
             ▼
┌─────────────────────────┐
│  Vision-Language Model  │  ← LLaVA / LLaMA-3.2-Vision (LoRA fine-tuned)
│   (Grounded Generation) │
└────────────┬────────────┘
             │  answer
             ▼
┌─────────────────────────┐
│     W&B Weave Tracer    │  ← logs inputs, outputs, latency, eval scores
└────────────┬────────────┘
             │
             ▼
┌─────────────────────────┐
│   FastAPI REST Endpoint │  ← deployed on AWS EC2 / HuggingFace Spaces
└─────────────────────────┘
```

---

## 📁 Project Structure

```
multimodal-rag-assistant/
├── src/
│   ├── ingestion/          # Document + image ingestion & chunking
│   ├── retrieval/          # Pinecone indexing & similarity search
│   ├── generation/         # LLaVA inference + prompt engineering
│   └── evaluation/         # W&B Weave eval pipelines & scoring
├── models/
│   ├── embeddings/         # CLIP + sentence-transformer configs
│   └── llm/                # LoRA fine-tuning configs & adapters
├── api/                    # FastAPI app
├── data/
│   ├── raw/                # Source documents / images
│   └── processed/          # Chunked, embedded, indexed data
├── configs/                # Pipeline config YAMLs
├── notebooks/              # Experimentation & eval notebooks
└── tests/                  # Unit and integration tests
```

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Vision Encoder | CLIP (OpenAI) |
| Text Encoder | sentence-transformers |
| Vision-Language Model | LLaVA / LLaMA-3.2-Vision |
| Fine-Tuning | LoRA (PEFT library) |
| Vector Database | Pinecone |
| LLM Observability | W&B Weave |
| Inference API | FastAPI |
| Cloud Deployment | AWS EC2 / HuggingFace Spaces |
| Experiment Tracking | Weights & Biases |

---

## 🚀 Getting Started

### Installation
```bash
git clone https://github.com/rajkumar-prog/multimodal-rag-assistant.git
cd multimodal-rag-assistant
pip install -r requirements.txt
```

### Set Environment Variables
```bash
cp .env.example .env
# Fill in: PINECONE_API_KEY, WANDB_API_KEY, HF_TOKEN
```

### Index Your Documents
```bash
python scripts/ingest.py --source data/raw/ --index my-rag-index
```

### Run a Query
```bash
python scripts/query.py --text "What is the main finding?" --image data/raw/chart.png
```

### Start API Server
```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000
```

---

## 📊 Evaluation

All evaluations are tracked in W&B Weave:

| Metric | Baseline RAG | Fine-Tuned RAG |
|---|---|---|
| Answer Relevancy | TBD | TBD |
| Faithfulness | TBD | TBD |
| Context Precision | TBD | TBD |
| Latency (p50) | TBD | TBD |

---

## 🔮 Roadmap

- [ ] Document ingestion pipeline (PDF, images, HTML)
- [ ] Pinecone indexing with CLIP + text embeddings
- [ ] LLaVA inference with RAG context injection
- [ ] W&B Weave tracing for all model calls
- [ ] LoRA fine-tuning on domain-specific data
- [ ] FastAPI endpoint with streaming responses
- [ ] HuggingFace Spaces demo deployment
- [ ] Evaluation dashboard with W&B

---

## 👤 Author

**Raj Kumar Satya**
- GitHub: [@rajkumar-prog](https://github.com/rajkumar-prog)
- LinkedIn: [Raj Kumar Satya](https://linkedin.com/in/rajkumarsatya)
- Email: rajkumarsatya65@gmail.com

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
