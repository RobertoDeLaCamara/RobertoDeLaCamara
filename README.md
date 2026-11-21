# Roberto de la Camara

**Senior Technical Product Manager | AI-Native Transformation & Cloud-Native Network Functions**

20+ years leading product strategy in telecom, now focused on the convergence of AI/ML and cloud-native 5G network infrastructure. Defining AI-native transformation strategies for complex Kubernetes-based network functions — embedding ML-driven lifecycle management, AIOps, and intelligent automation into telecom products.

Lifelong AI/ML engagement since my university thesis on Hopfield Neural Networks (1998). I maintain a personal lab and build projects to stay hands-on with the technologies shaping the products I manage.

---

### Network Security & Intrusion Detection

Three generations of ML-based intrusion detection, each building on the previous. The first two are archived; their engines live on in CNDS:

| Project | Description | Stack |
|---------|-------------|-------|
| **[Cognitive-Intrusion-Detection-System](https://github.com/RobertoDeLaCamara/Cognitive-Intrusion-Detection-System)** | Flagship home-network IDS: 5-engine weighted ensemble (FT-Transformer, Isolation Forest, LSTM Autoencoder, live baseline, rules + threat intel), DNS-level auto-response with rollback, FastAPI, CI/CD. Runs 24/7 on a Raspberry Pi 5. | `Python` `PyTorch` `FastAPI` `Scapy` `Docker` `CI/CD` |
| [CognitiveNetworkAnomalyDetector](https://github.com/RobertoDeLaCamara/CognitiveNetworkAnomalyDetector) *(archived)* | Triple-engine ensemble: Isolation Forest + LSTM Autoencoder + rule-based. Scapy capture, 18 per-IP features. | `Python` `PyTorch` `Scapy` `ML Tracking` `Streamlit` |
| [ML-IDS](https://github.com/RobertoDeLaCamara/ML-IDS) *(archived)* | Full-stack ML intrusion detection. Random Forest + Stacking on CIC-IDS2017 (78 features), real-time WebSocket dashboard. | `Python` `FastAPI` `PostgreSQL` `scikit-learn` `ML Tracking` |

### Neural Network Research

| Project | Description | Stack |
|---------|-------------|-------|
| [HopfieldAttention](https://github.com/RobertoDeLaCamara/HopfieldAttention) | From Hopfield Networks to Transformers: 7 articles tracing the mathematical bridge from associative memory to modern attention. Interactive Streamlit demo. | `Python` `Streamlit` `HuggingFace Spaces` |
| [HopfieldAssigmentProblemSolver](https://github.com/RobertoDeLaCamara/HopfieldAssigmentProblemSolver) | Assignment problem solver using Hopfield networks. Hybrid microservices: Go/Gin API gateway + Python/Flask solver. | `Go` `Python` `Docker` `Nginx` `CI/CD` |
| [HopfieldSPP](https://github.com/RobertoDeLaCamara/HopfieldSPP) | Shortest path solver via Hopfield network energy minimization. Three model versions scaling to 5000+ nodes with attention mechanisms. | `Python` `TensorFlow` `FastAPI` |

### AI Agents

| Project | Description | Stack |
|---------|-------------|-------|
| [Research-Agent](https://github.com/RobertoDeLaCamara/Research-Agent) | Autonomous research agent with 5 personas, 10 parallel sources, multi-source RAG, iterative re-planning, multi-format export. | `Python` `LangGraph` `ChromaDB` `Ollama` `Streamlit` |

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
