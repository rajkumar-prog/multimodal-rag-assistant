# 🧬 AlphaScience — Autonomous Drug Interaction Discovery Engine

> A closed-loop AI system that reads biomedical literature, generates drug interaction hypotheses, runs virtual molecular experiments via a Graph Neural Network, and iteratively refines its own discoveries — without human intervention.

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://python.org)
[![PyTorch Geometric](https://img.shields.io/badge/PyTorch_Geometric-GNN-orange)](https://pyg.org)
[![RDKit](https://img.shields.io/badge/RDKit-Cheminformatics-green)](https://rdkit.org)
[![W&B](https://img.shields.io/badge/W%26B-Weave-orange)](https://wandb.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 🧠 Why This Doesn't Exist Yet

DeepMind's AlphaFold predicts protein structure. The next frontier: **autonomous discovery of unknown drug interactions**.

Existing work:
- HypoGeniC — generates text hypotheses, **never runs an experiment**
- MARS / EmbodiedAct — physical robot labs or MATLAB engineering, **not drug chemistry**
- LLM-SCI-GEN — survey of papers, **no closed loop**

**What AlphaScience does that nobody has:**
> Uses a **Graph Neural Network as a virtual chemistry lab** — the LLM reasons and designs experiments, the GNN actually *computes* molecular binding, toxicity, and interaction scores. Results flow back to the LLM. The loop runs autonomously until a discovery is made.

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────┐
│           LITERATURE AGENT                        │
│  Reads PubMed abstracts + DrugBank entries        │
│  Extracts: known interactions, mechanisms,        │
│  molecular targets, contraindications             │
└─────────────────────┬────────────────────────────┘
                      │  structured knowledge
                      ▼
┌──────────────────────────────────────────────────┐
│           HYPOTHESIS ENGINE (LLM)                 │
│  Generates novel drug interaction hypotheses      │
│  Assigns confidence score + reasoning chain       │
└─────────────────────┬────────────────────────────┘
                      │  hypothesis → experiment spec
                      ▼
┌──────────────────────────────────────────────────┐
│           GNN VIRTUAL LAB (PyTorch Geometric)     │
│                                                   │
│  Drug A molecule → molecular graph                │
│  Drug B molecule → molecular graph                │
│  Target protein  → interaction graph              │
│                                                   │
│  GNN computes:                                    │
│    - Binding affinity score                       │
│    - Predicted toxicity                           │
│    - Interaction probability                      │
│    - Competing pathway interference               │
└─────────────────────┬────────────────────────────┘
                      │  experiment results
                      ▼
┌──────────────────────────────────────────────────┐
│           FEEDBACK LOOP (LLM + W&B Weave)         │
│  Analyzes GNN results vs hypothesis               │
│  Updates belief state                             │
│  Decides: refine → new experiment OR publish      │
│  W&B Weave traces every step end-to-end           │
└─────────────────────┬────────────────────────────┘
                      │  confirmed discovery
                      ▼
┌──────────────────────────────────────────────────┐
│           REPORT WRITER                           │
│  Auto-generates structured research report        │
│  Exports as PDF + stores in Pinecone memory       │
└──────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
alphascience-drug-discovery/
├── src/
│   ├── literature_agent/     # PubMed + DrugBank ingestion & parsing
│   ├── hypothesis_engine/    # LLM-based hypothesis generation & scoring
│   ├── gnn_simulator/        # GNN molecular interaction virtual lab
│   ├── feedback_loop/        # Result analysis + experiment refinement
│   ├── report_writer/        # Automated discovery report generation
│   └── evaluation/           # W&B Weave tracing + pipeline evaluation
├── models/
│   ├── gnn/                  # GNN weights (AttentiveFP / GraphSAGE)
│   └── llm_adapters/         # LoRA adapters for biomedical LLM
├── data/
│   ├── pubmed/               # Fetched biomedical abstracts
│   ├── drugbank/             # Drug molecular data + known interactions
│   ├── chembl/               # Chemical compound database
│   ├── pubchem/              # Molecular graph data
│   └── molecular_graphs/     # Preprocessed PyG graph objects
├── api/                      # FastAPI: trigger discovery runs, query results
├── configs/                  # YAML configs for all modules
├── notebooks/                # GNN training, LLM eval, molecule visualization
├── scripts/                  # Run discovery loop, train GNN, evaluate
└── tests/                    # Unit + integration tests
```

---

## 🛠️ Tech Stack

| Component | Technology | Why |
|---|---|---|
| Literature Ingestion | PubMed API + LangChain | Structured biomedical knowledge retrieval |
| Hypothesis Engine | LLaMA-3 / BioMedLM (LoRA) | Domain-tuned biomedical reasoning |
| GNN Virtual Lab | PyTorch Geometric (AttentiveFP) | SOTA molecular property prediction |
| Molecule Handling | RDKit | SMILES to molecular graphs |
| Feedback & Tracing | W&B Weave | Every loop iteration traced + scored |
| Vector Memory | Pinecone | Store + retrieve past hypotheses |
| Report Generation | LLM + ReportLab | Automated PDF research reports |
| Inference API | FastAPI | Trigger and query discovery runs |

---

## 🚀 Getting Started

```bash
git clone https://github.com/rajkumar-prog/multimodal-rag-assistant.git
cd multimodal-rag-assistant
pip install -r requirements.txt
cp .env.example .env   # add WANDB_API_KEY, PUBMED_API_KEY, HF_TOKEN
```

### Run the Discovery Loop
```bash
python scripts/run_discovery.py \
  --seed "metformin interaction with SGLT2 inhibitors in CKD patients" \
  --max-iterations 10 \
  --wandb
```

### Train the GNN Virtual Lab
```bash
python scripts/train_gnn.py \
  --dataset data/drugbank \
  --model attentivefp \
  --config configs/gnn_train.yaml
```

### Launch API
```bash
uvicorn api.main:app --host 0.0.0.0 --port 8000
```

---

## 📊 Datasets

| Dataset | Content | Link |
|---|---|---|
| DrugBank | 14,000+ drugs, known interactions | [drugbank.com](https://go.drugbank.com) |
| ChEMBL | 2M+ bioactive molecules | [ebi.ac.uk/chembl](https://www.ebi.ac.uk/chembl) |
| PubChem | Molecular graphs + properties | [pubchem.ncbi.nlm.nih.gov](https://pubchem.ncbi.nlm.nih.gov) |

---

## 🔮 Roadmap

- [ ] PubMed ingestion + knowledge extraction pipeline
- [ ] LLM hypothesis generator with structured output schema
- [ ] AttentiveFP GNN trained on DrugBank interaction data
- [ ] Closed-loop feedback: GNN results to refined hypothesis
- [ ] W&B Weave tracing for full loop observability
- [ ] Pinecone memory for hypothesis deduplication
- [ ] Automated PDF report writer
- [ ] FastAPI endpoint to trigger + monitor discovery runs
- [ ] Evaluation: compare discovered interactions vs known ground truth
- [ ] Benchmark against HypoGeniC baseline

---

## 📄 Related Work

- [HypoGeniC (UChicago)](https://github.com/ChicagoHAI/hypothesis-generation) — text only, no simulation
- [EmbodiedAct (2026)](https://arxiv.org/html/2602.20639) — MATLAB engineering, not drug discovery
- [MARS Multi-Agent](https://phys.org/news/2026-01) — physical robotics lab, not digital

**AlphaScience is the first fully digital, closed-loop system using a GNN as a virtual chemistry lab.**

---

## 👤 Author

**Raj Kumar Satya** — AI/ML Engineer | W&B • Possible Finance • Razorpay
- GitHub: [@rajkumar-prog](https://github.com/rajkumar-prog)
- Email: rajkumarsatya65@gmail.com
