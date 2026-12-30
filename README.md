# Roberto de la Camara

**Learning AI/ML by doing | LLMs from the inside, Hopfield Networks & Agents**

Lifelong curiosity for AI/ML since my university thesis on Hopfield Neural Networks (1998). I keep learning by building: a self-hosted homelab and open-source projects where I experiment with machine learning hands-on, from LLM internals and neural networks to agents.

---

### Learning in Public: [ai-lab](https://github.com/RobertoDeLaCamara/ai-lab)

My self-study path through modern AI/ML, one experiment at a time and in the open. Each experiment is a short lesson: questions and predictions written before any code, real runs on my own GPU (including the ones that went wrong), *what surprised me*, and an exercise. Configs are versioned, every run is tracked, and the code is tested in CI.

| Phase | Experiments done |
|-------|------------------|
| Lab setup | [hello-lab](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/00-hello-lab) · [reproducibility](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/01-reproducibility) · [mixed precision](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/02-mixed-precision) |
| LLMs from the inside | [BPE tokenizer](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/06-tokenizer) · [attention from scratch](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/07-attention-from-scratch) · [embeddings vs word2vec](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/08-embeddings) · [nanoGPT-size models and a mini scaling law](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/09-nanogpt-scaling) |
| Ontologies & knowledge graphs | [curriculum ontology (OWL, SPARQL, SHACL)](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/04-curriculum-ontology) · [ontology reasoning](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/05-ontology-reasoning) |

**Latest finding:** in a small GPT whose embeddings are shared with the output layer, initializing them with standard deviation 1 instead of 0.02 costs 0.7 of loss and leaves them meaningless. With 0.02 they get 21–24 of 29 analogies right, more than word2vec ([experiment 09](https://github.com/RobertoDeLaCamara/ai-lab/tree/main/experiments/09-nanogpt-scaling)).

**Next:** KV cache, LLM evaluation and quantization, then RAG and agents.

---

### Neural Network Research

| Project | Description | Stack |
|---------|-------------|-------|
| **[scikit-hopfield](https://github.com/RobertoDeLaCamara/scikit-hopfield)** | Modern Continuous Hopfield energy estimators for scikit-learn & PyOD: OOD detection (RecLag/SHE), metastable bifurcation clustering, and cross-domain BAM. | `Python` `NumPy` `scikit-learn` `PyOD` |
| [HopfieldAttention](https://github.com/RobertoDeLaCamara/HopfieldAttention) | From Hopfield Networks to Transformers: 7 articles tracing the mathematical bridge from associative memory to modern attention. Interactive Streamlit demo. | `Python` `Streamlit` `HuggingFace Spaces` |
| [HopfieldAssigmentProblemSolver](https://github.com/RobertoDeLaCamara/HopfieldAssigmentProblemSolver) | Assignment problem solver using Hopfield networks. Hybrid microservices: Go/Gin API gateway + Python/Flask solver. | `Go` `Python` `Docker` `Nginx` `CI/CD` |
| [HopfieldSPP](https://github.com/RobertoDeLaCamara/HopfieldSPP) | Shortest path solver via Hopfield network energy minimization. Three model versions scaling to 5000+ nodes with attention mechanisms. | `Python` `TensorFlow` `FastAPI` |

### AI Agents

| Project | Description | Stack |
|---------|-------------|-------|
| [Research-Agent](https://github.com/RobertoDeLaCamara/Research-Agent) | Autonomous research agent with 5 personas, 10 parallel sources, multi-source RAG, iterative re-planning, multi-format export. | `Python` `LangGraph` `ChromaDB` `Ollama` `Streamlit` |

### Network Security & Intrusion Detection

Three generations of ML-based intrusion detection, each building on the previous. The first two are archived; their engines live on in CNDS:

| Project | Description | Stack |
|---------|-------------|-------|
| **[Cognitive-Intrusion-Detection-System](https://github.com/RobertoDeLaCamara/Cognitive-Intrusion-Detection-System)** | Flagship home-network IDS: 5-engine weighted ensemble (FT-Transformer, Isolation Forest, LSTM Autoencoder, live baseline, rules + threat intel), DNS-level auto-response with rollback, FastAPI, CI/CD. Runs 24/7 on a Raspberry Pi 5. | `Python` `PyTorch` `FastAPI` `Scapy` `Docker` `CI/CD` |
| [CognitiveNetworkAnomalyDetector](https://github.com/RobertoDeLaCamara/CognitiveNetworkAnomalyDetector) *(archived)* | Triple-engine ensemble: Isolation Forest + LSTM Autoencoder + rule-based. Scapy capture, 18 per-IP features. | `Python` `PyTorch` `Scapy` `ML Tracking` `Streamlit` |
| [ML-IDS](https://github.com/RobertoDeLaCamara/ML-IDS) *(archived)* | Full-stack ML intrusion detection. Random Forest + Stacking on CIC-IDS2017 (78 features), real-time WebSocket dashboard. | `Python` `FastAPI` `PostgreSQL` `scikit-learn` `ML Tracking` |

---

### Home Lab

All projects run on a self-hosted infrastructure: multi-node network with automated CI/CD, private Docker registry, Git server, code quality analysis, centralized monitoring, and distributed backups. Every project follows production-grade practices — automated testing, containerized deployments, and continuous integration.

---

### Tech Stack

**Languages** &nbsp; `Python` `Go` `Rust`

**ML/AI** &nbsp; `TensorFlow` `PyTorch` `scikit-learn` `Prophet` `ML Tracking` `LangGraph` `LangChain` `ChromaDB` `Ollama`

**Infrastructure** &nbsp; `Docker` `Kubernetes` `CI/CD` `Monitoring Service` `Visualization Service` `Quality Analysis` `FastAPI`

---

### Contributing

All projects are open source and welcome contributions. Check out issues labeled [`good first issue`](https://github.com/search?q=user%3ARobertoDeLaCamara+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) or [`help wanted`](https://github.com/search?q=user%3ARobertoDeLaCamara+label%3A%22help+wanted%22+is%3Aissue+is%3Aopen&type=issues) across all repos.
