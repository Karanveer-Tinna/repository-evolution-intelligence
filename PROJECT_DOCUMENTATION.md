# Repository Evolution Intelligence (REI)
## Technical Specification & Research Documentation

---

## 1. Executive Summary

Modern software applications are built as complex webs of functions, classes, data schemas, and loosely-coupled microservices. When source code evolves—through feature additions, performance refactoring, or bug fixes—localized modifications can produce unexpected ripple effects across upstream and downstream components.

Conventional change-impact analysis (CIA) relies either on:
* **Static Call Graphs**: Exact and deterministic, but strictly limited to direct in-process invocations. They are blind to implicit semantic couplings such as shared database representations, dynamic dispatch, state side-effects, and cross-process HTTP boundaries.
* **Lexical Text Search (`grep`)**: High recall, but produces an unmanageable volume of false positives due to a complete absence of syntactic and topological context.

**Repository Evolution Intelligence (REI)** investigates whether combining **Abstract Syntax Tree (AST) Dependency Knowledge Graphs**, **Dense Semantic Code Retrieval (Vector RAG)**, and **Specialized Sub-13B Large Language Models (LLMs)** can overcome these limitations.

---

## 2. Research Questions (RQs)

* **RQ1 (Semantic Discovery)**: Can dense vector retrieval identify relevant, implicit software dependencies that traditional static call graphs overlook?
* **RQ2 (Architecture Comparison)**: How does a sequential pipeline (Static Dependency + RAG) compare against an autonomous, multi-agent orchestration architecture in terms of precision, recall, and ranking quality?
* **RQ3 (Resource & Parameter Feasibility)**: Can specialized, lightweight models constrained to $\le 13\text{B}$ parameters provide competitive impact reasoning while remaining suitable for on-premise, local developer workstations?

---

## 3. System Architecture & Core Modules

The system is decomposed into four foundational layers:

### 3.1. Fine-Grained AST/CST Parser & Modular Inversion Engine (`backend/parser/`)
Built with a modular Dependency Inversion Principle (DIP) architecture across specialized components:
* **VCS Integration (`backend/parser/git_service.py`)**: Defines the abstract `VCSProvider` interface and concrete `GitService` implementing repository discovery, remote Git shallow cloning and caching, branch/commit resolution, tracked file filtering, encoding-safe file content streaming, historical commit log retrieval (`get_commit_history()`), and commit-level unified diff extraction (`get_commit_diff()`).
* **AST Entity Extractor (`backend/parser/ast_extractor.py`)**: Defines the abstract `EntityExtractor` interface and concrete `ASTEntityExtractor` utilizing Python's native `ast` library to walk abstract syntax trees and extract typed software entities:
  * **Functions & Methods**: Name, signature, docstring, body snippet, line range, local/global variable references, internal function calls, and async flags.
  * **Classes**: Class name, inheritance bases, docstrings, methods, and attributes.
  * **Variables**: Module-level, class-level, and local scope variables.
  * **Attributes**: Object attributes (`self.x`).
  * **REST Endpoints**: HTTP route decorations (`@app.get`, `@app.post`, etc.).
  * **Modules**: File-level container with import statements.
* **Multi-Language Tree-sitter Extractor (`backend/parser/tree_sitter_extractor.py`)**: Implements `TreeSitterExtractor` conforming to `EntityExtractor` via DIP, supporting Concrete Syntax Tree (CST) parsing across **Python, TypeScript/TSX, JavaScript, Java, C, and Rust** via `TreeSitterLanguageManager` (supporting both modular `tree-sitter-*` wheels and `tree-sitter-languages` meta-packages, with automatic fallback to `ASTEntityExtractor`).
* **Repository Orchestrator (`backend/parser/repo_orchestrator.py`)**: Pure orchestration coordinator depending strictly on abstract `VCSProvider` and `EntityExtractor` contracts to coordinate cloning, file traversal, and parallel entity extraction.
* **Facade & Entrypoint (`backend/parser/repo_parser.py` & `backend/parser/__init__.py`)**: Exposes public factory functions (`parse_git_repository()`, `parse_repository()`, `parse_smartfix_repository()`) and re-exports core parser interfaces and extractors.

### 3.2. Multi-Relational Dependency Knowledge Graph (`backend/graph/dependency_graph.py`)
Built using `NetworkX`. Nodes represent the extracted entities, and directed edges model structural and architectural relationships:
* `DEFINES`: Module $\rightarrow$ Class/Function/Variable, Class $\rightarrow$ Method/Attribute.
* `CALLS`: Function $\rightarrow$ Function (resolved via scope-aware symbol matching that prioritizes same-file definitions and caps ambiguous cross-file candidate fan-out).
* `USES_VARIABLE`: Function $\rightarrow$ Variable (same-file priority with bounded cross-file fallback).
* `ATTRIBUTE_ACCESS`: Function $\rightarrow$ Attribute (same-file priority with bounded cross-file fallback).
* `INHERITS_FROM`: Class $\rightarrow$ Base Class.
* `IMPORTS`: Module $\rightarrow$ Imported Module/Symbol.
* `HTTP_CALLS`: Cross-service REST invocation links between microservice ports (e.g., Orchestrator calling Safety Engine on port 8003).

### 3.3. Vector Knowledge Base (`backend/vector_db/knowledge_base.py`)
* Vectorizes entity signatures, docstrings, and code snippets into dense vector representations.
* Supports cosine similarity top-$K$ semantic retrieval, allowing developers to query code logic in natural language and discover semantically coupled entities.

### 3.4. Dual Change-Impact Architectures & Live Local LLM Inference (`backend/architectures/`, `backend/llm/`)

Both architectures are executed by `REIArchitectureSimulator` (`backend/architectures/simulator.py`) and wired to local sub-13B inference via Ollama (`backend/llm/ollama_client.py` and `backend/architectures/ollama_client.py`) with automatic deterministic heuristic fallback if the local Ollama daemon (`http://127.0.0.1:11434`) is offline. Response contracts (`StaticRAGResponse`, `HybridAnalysisResponse` in `backend/architectures/contracts.py`) track live vs. simulated execution via `is_live_inference` and `llm_summary`.

#### Architecture 1: Static Dependency + RAG (Multi-Stage Pipeline)
* **Stage 1 (Graph Traversal)**: Traverses predecessor and successor nodes up to depth $K$.
* **Stage 2 (Vector Retrieval)**: Retrieves top-$N$ semantically similar code snippets using the change diff and target symbol context.
* **Stage 3 (Weighted Fusion)**: Fuses topological distance and vector similarity into a unified score:
  $$\text{Score}(e) = \alpha \cdot \text{GraphRelevance}(e) + (1-\alpha) \cdot \text{VectorSimilarity}(e)$$
* **Stage 4 (Sub-13B LLM Risk Summarizer)**: Summarizes breaking change ripple effects and categorizes severity levels (`HIGH`, `MEDIUM`, `LOW`) via `run_ollama_risk_summarization()` when live inference is enabled.

#### Architecture 2: Hybrid Intelligent Impact Analysis (Agentic Multi-LLM)
* **Intent & Scope Classifier Agent**: Classifies the change (e.g., `API_SIGNATURE_MODIFICATION`, `INTERNAL_REFACTOR`, `STATE_MUTATION`).
* **Graph-Informed Multi-Hop Retriever**: Executes multi-hop walks across the dependency graph coupled with semantic code retrieval.
* **Specialized Domain Agents** (powered by `run_ollama_agent_reasoning()` in live mode):
  * *Call-Chain Impact Agent*: Analyzes argument propagation and function signature breaks.
  * *Dataflow & State Agent*: Traces variable and attribute mutation side-effects.
  * *System Boundary Agent*: Traces API endpoints and inter-module/cross-microservice communication contracts.
* **Consensus Re-ranker**: Synthesizes agent outputs, computes a consensus confidence score, and generates a traceable, step-by-step proof chain.

---

## 4. Sub-13B LLM Selection Taxonomy

To guarantee privacy, low latency, and cost-efficient execution on local hardware or CI/CD runners, all candidate models are strictly constrained to **$\le 13\text{B}$ parameters**:

```text
+----------------------------------------------------------------------------------------------------+
| Task Role                   | Primary Candidate            | Fallback Candidate         | Size     |
+-----------------------------+------------------------------+----------------------------+----------+
| AST Symbol & Parsing        | DeepSeek-Coder-1.3B-Instruct | Qwen2.5-Coder-1.5B-Instruct| 1.3B-1.5B|
| Graph-RAG Query Translator  | Qwen2.5-Coder-7B-Instruct    | CodeLlama-7B-Instruct      | 7B       |
| Semantic Code Embeddings    | Nomic-Embed-Code             | BGE-Code-v1.5              | 0.3B-3B  |
| Impact Causal Reasoner      | DeepSeek-Coder-6.7B-Instruct | Mistral-7B-Instruct-v0.3   | 6.7B-7B  |
| Consensus Re-ranker         | Phi-3-mini-4K-Instruct       | Llama-3.1-8B-Instruct      | 3.8B-8B  |
+----------------------------------------------------------------------------------------------------+
```

---

## 5. Evaluation Targets: SmartFix (v1.0.0) & Real-World `pallets/flask`

REI supports dynamic target repository switching between a controlled microservice testbed and a production open-source Python repository (`backend/main.py` via `POST /api/repository/target`):

### 5.1. Controlled Testbed: SmartFix Repository (Pinned Version: v1.0.0)
Controlled scenario evaluations are pinned against version **`v1.0.0`** of the **SmartFix Controlled Benchmark Testbed**:
* **Version Identification**: `v1.0.0` (Controlled Benchmark Release)
* **Target Architecture**: Modular microservices and intelligence engine encompassing repository orchestration, multi-relational AST extraction, vector knowledge bases, and architectural simulation pipelines.
* **Extraction Metrics (Testbed v1.0.0)**:
  * **Files Analyzed**: 29 Python files
  * **AST Entities Extracted**: 719 entities
  * **Graph Nodes**: 633 nodes
  * **Relational Edges**: 2,677 dependencies

### 5.2. Real-World Open-Source Target: `pallets/flask` (Default Runtime Target)
The backend defaults on startup to cloning/loading **`https://github.com/pallets/flask`** via `parse_git_repository()` to validate scalability, scope-aware graph disambiguation, historical Git co-change ground truth, and live Ollama inference on a production framework.

---

## 6. Evaluation Framework & Ground-Truth Scenarios

### 6.1. Metrics Formulations
* **Prediction Quality**:
  $$\text{Precision} = \frac{|\text{Predicted} \cap \text{GroundTruth}|}{|\text{Predicted}|}, \quad \text{Recall} = \frac{|\text{Predicted} \cap \text{GroundTruth}|}{|\text{GroundTruth}|}$$
  $$\text{F1} = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$
* **Ranking Quality**:
  * **Mean Reciprocal Rank (MRR)**: Measures how early the first true impact appears in the ranked candidate list.
  * **Mean Average Precision (MAP)**: Measures precision across all relevant ranks.
  * **NDCG@5**: Normalized Discounted Cumulative Gain at $K=5$, penalizing true impacts that appear lower in the list.
* **System Performance**:
  * Execution latency (ms), peak resident set memory (MB), and CPU utilization (%).

### 6.2. Controlled Ground-Truth Scenarios (Pinned to v1.0.0)
All evaluation scenarios are grounded in the active codebase and pinned to version **`v1.0.0`**, exercising key architectural interfaces and propagation paths:

1. **Scenario 1 (`SCENARIO_1` | Orchestrator Parse Pipeline Refactoring)**:
   * **Target Symbol**: `backend.parser.repo_orchestrator.RepositoryOrchestrator.parse`
   * **Diff**: `- def parse(self, path_or_url: Optional[str] = None):\n+ def parse(self, path_or_url: Optional[str] = None, enable_caching: bool = True):`
   * **Ground-Truth Impacts**: `backend.parser.repo_parser.parse_git_repository`, `backend.parser.repo_orchestrator.RepositoryOrchestrator`, `backend.parser.git_service.VCSProvider.get_metadata`, `backend.parser.ast_extractor.ASTEntityExtractor.extract`.
2. **Scenario 2 (`SCENARIO_2` | Vector Search Query Scoring Modification)**:
   * **Target Symbol**: `backend.vector_db.knowledge_base.VectorKnowledgeBase.search`
   * **Diff**: `- def search(self, query: str, top_k: int = 5):\n+ def search(self, query: str, top_k: int = 5, min_score: float = 0.05):`
   * **Ground-Truth Impacts**: `backend.main.search_vector_kb`, `backend.architectures.simulator.REIArchitectureSimulator.run_static_rag`, `backend.vector_db.knowledge_base.build_smartfix_vector_kb`, `backend.vector_db.knowledge_base.VectorKnowledgeBase`.
3. **Scenario 3 (`SCENARIO_3` | Dependency Graph Edge Builder Optimization)**:
   * **Target Symbol**: `backend.graph.dependency_graph.DependencyGraphBuilder.build_graph`
   * **Diff**: `- def build_graph(self) -> nx.DiGraph:\n+ def build_graph(self, include_transitive: bool = False) -> nx.DiGraph:`
   * **Ground-Truth Impacts**: `backend.graph.dependency_graph.build_smartfix_dependency_graph`, `backend.architectures.simulator.REIArchitectureSimulator.__init__`, `backend.graph.dependency_graph.DependencyGraphBuilder`.
4. **Scenario 4 (`SCENARIO_4` | AST Entity Extraction Method Signature Update)**:
   * **Target Symbol**: `backend.parser.ast_extractor.ASTEntityExtractor.extract`
   * **Diff**: `- def extract(self) -> List[Dict[str, Any]]:\n+ def extract(self, strict_mode: bool = False) -> List[Dict[str, Any]]:`
   * **Ground-Truth Impacts**: `backend.parser.repo_orchestrator.RepositoryOrchestrator.parse`, `backend.parser.ast_extractor.ASTEntityExtractor`, `backend.parser.ast_extractor.EntityExtractor.extract`.
5. **Scenario 5 (`SCENARIO_5` | Static RAG Architecture Execution Tuning)**:
   * **Target Symbol**: `backend.architectures.simulator.REIArchitectureSimulator.run_static_rag`
   * **Diff**: `- def run_static_rag(self, req: StaticRAGRequest):\n+ def run_static_rag(self, req: StaticRAGRequest, timeout_ms: int = 5000):`
   * **Ground-Truth Impacts**: `backend.architectures.simulator.REIArchitectureSimulator.run_hybrid_intelligent_analysis`, `backend.main.simulate_static_rag`, `backend.architectures.simulator.REIArchitectureSimulator`.

### 6.3. Comprehensive 13-Metric Evaluation Suite (`backend/evaluation/comprehensive_eval.py`)
To evaluate REI on real-world repositories beyond synthetic scenarios, `run_comprehensive_evaluation()` computes **13 metrics across 6 categories** comparing the **Static Baseline** against **Ollama Hybrid**, backed by `FLASK_HISTORICAL_COMMITS` (4 curated `pallets/flask` commits with co-change ground truth), `CURATED_FLASK_QA_DATASET` (5 architectural QA ground-truth items), and live Ollama inference:

| Category | Metrics | Ground Truth Source |
| :--- | :--- | :--- |
| **Dependency** | Precision, Recall, F1 | Static AST analyzer entity & edge validity |
| **Impact Analysis** | Precision@K, Recall@K ($K=5$) | Historical `pallets/flask` Git commit co-changes |
| **Evolution** | Change detection F1 | Git history (breaking public API vs. internal refactor) |
| **Retrieval** | Recall@K ($K=5$), MRR | `CURATED_FLASK_QA_DATASET` target files |
| **QA** | Answer F1, Faithfulness | Human reference answers & grounded AST symbol verification |
| **Efficiency** | Indexing time (s), Query latency (ms), Memory (MB RSS) | Runtime measurements (cross-platform `resource` fallback) |

---

## 7. Web Application & Dashboard Architecture

* **Backend**: FastAPI running on Python 3.13 / Uvicorn (Port 8000). Key endpoints include `/api/health`, `/api/repository/target` (switch active repository between `pallets/flask` and `SmartFix`), `/api/llm/status` (Ollama availability & active model), `/api/parser/entities`, `/api/graph/dependency`, `/api/vector-db/search`, `/api/impact/simulate/static`, `/api/impact/simulate/hybrid`, `/api/architectures`, `/api/eval/benchmark`, and `/api/eval/comprehensive`.
* **Frontend**: React 18, Vite 5, Tailwind CSS, `d3-force` (`^3.0.0`), Lucide Icons (Port 3000).
* **Global Header Controls**: Live **Repository Switcher** (`pallets/flask` vs. `SmartFix`), real-time **Ollama Status Badge** (`Live` with active model vs. `Simulated Fallback`), and live entity/graph-node counters.
* **Views**:
  1. *Architectural Design & LLMs*: Interactive data flow cards and sub-13B LLM selection matrix table.
  2. *Dependency Graph Explorer* (`DependencyGraphView.jsx` & `DependencyCanvas.jsx`): Dual-mode explorer featuring an HTML5 Canvas + `d3-force` interactive 1-Hop/2-Hop/3-Hop BFS neighborhood graph with click-to-recenter navigation alongside a searchable List Inspector with incoming and outgoing dependency links.
  3. *Vector Knowledge Base*: Semantic search sandbox over the active repository's indexed embeddings.
  4. *Impact Simulator* (`ImpactSimulatorView.jsx`): Code diff input with preset `pallets/flask` and `SmartFix` scenarios, side-by-side comparison of Static RAG vs. Hybrid Multi-Agent analysis, and live Ollama inference indicators.
  5. *Evaluation Dashboard* (`EvaluationDashboardView.jsx`): Dual-tab suite featuring the **Comprehensive Evaluation Matrix (Flask + Ollama)** (KPI summary cards, 13-metric comparison table with lift deltas, and interactive historical commit verification) alongside **SmartFix Controlled Scenarios**.

---

## 8. Summary of Phase Status & Engineering Roadmap

* **Phase 1 (Complete)**:
  * **AST Parser & Extraction Pipeline**: Fine-grained extraction of functions, classes, variables, attributes, imports, and route decorators (`backend/parser/ast_extractor.py`).
  * **Multi-Relational Dependency Graph**: NetworkX graph generator building `DEFINES`, `CALLS`, `INHERITS_FROM`, `USES_VARIABLE`, `ATTRIBUTE_ACCESS`, and `HTTP_CALLS` edges (`backend/graph/dependency_graph.py`).
  * **Vector Knowledge Base**: TF-IDF semantic vector space and cosine similarity retrieval over code chunks (`backend/vector_db/knowledge_base.py`).
  * **Architectural Data Contracts**: Pydantic schemas for `CodeChangeInput`, `ImpactedEntity`, `StaticRAGRequest`, and `HybridAnalysisRequest` (`backend/architectures/contracts.py`).
  * **VCS Integration & Dynamic Ingestion**: `GitService` and `RepositoryOrchestrator` providing repository resolution and git metadata inspection, eliminating hardcoded filesystem paths.
  * **Web Application & UI Dashboard**: React 18 + Tailwind CSS + Lucide Icons dashboard with zero compilation errors across 5 main views.

* **Phase 2 (In-Progress: Empirical Benchmarking & System Maturation)**:
  * **1. Interactive Visual Graph Horizon (1-Hop, 2-Hop, 3-Hop) [COMPLETED]**:
    * Implemented localized hop-constrained graph visualization in `frontend/src/components/DependencyCanvas.jsx` and `DependencyGraphView.jsx` powered by HTML5 Canvas and `d3-force`.
    * Replaced the monolithic 'whole project' graph view with Breadth-First Search (BFS) neighborhood extraction:
      * **1-Hop**: Immediate direct callers and callees.
      * **2-Hop**: Second-degree transitive dependencies.
      * **3-Hop**: Extended propagation paths.
    * Added visual distinctions: root center entity highlighted with an indigo dashed halo, hop distance tags on hover tooltips, and interactive click-to-recenter graph navigation.
  * **2. Tree-sitter Extractor & Multi-Language Core [COMPLETED]**:
    * Implemented `TreeSitterExtractor` (`backend/parser/tree_sitter_extractor.py`) strictly conforming to REI's `EntityExtractor` interface via Dependency Inversion.
    * Multi-language grammar mapping for Python, TypeScript/JavaScript, Java, C, and Rust.
    * Integrated dual backend detection (modular wheels and meta-packages) with transparent fallback to `ASTEntityExtractor`.
    * Updated `backend/requirements.txt` with tree-sitter core and language grammars.
  * **3. VCS Commit History & Diff Extraction [COMPLETED]**:
    * Extended `VCSProvider` and `GitService` (`backend/parser/git_service.py`) with `get_commit_history()` (`git log --name-only`) and `get_commit_diff()` (`git show -U<context_lines> --patch --no-color`) to extract historical commit metadata, modified file lists, and unified diffs directly from Git.
  * **4. Local Model Inference Integration [IN-PROGRESS — Ollama Live Wired]**:
    * Integrated local Ollama HTTP clients (`backend/llm/ollama_client.py` and `backend/architectures/ollama_client.py`) targeting `http://127.0.0.1:11434` (`qwen2.5-coder:1.5b`, `deepseek-coder:1.3b`, `codellama:7b`) with live status monitoring (`/api/llm/status`) and graceful deterministic fallback.
    * Wired live inference into `REIArchitectureSimulator` for Stage 4 risk summarization and Hybrid Multi-Agent reasoning (`Call-Chain`, `Dataflow & State`, `System Boundary`).
    * *Remaining*: Multi-runtime expansion (vLLM / Hugging Face `transformers`) and dedicated model-per-agent routing across larger sub-13B models (`DeepSeek-Coder-6.7B`, `Qwen2.5-Coder-7B`, `Phi-3-mini-4K-Instruct 3.8B`).
  * **5. Live Model Evaluation & Ablation Suite [IN-PROGRESS — 13-Metric Suite Implemented]**:
    * Implemented the 13-metric, 6-category `comprehensive_eval.py` suite exposed at `/api/eval/comprehensive` and visualized in `EvaluationDashboardView.jsx`, alongside cross-platform Windows compatibility in `eval_metrics.py`.
    * *Remaining*: Remove remaining baseline adjustments/multipliers in `/api/eval/benchmark` (`backend/main.py`) and conduct multi-agent ablation studies quantifying the marginal contribution and latency cost of individual agents (Call-Chain vs. Dataflow vs. System Boundary vs. Consensus Re-ranker).
  * **6. Real-World Open-Source Target Repository Integration [IN-PROGRESS — `pallets/flask` Integrated]**:
    * Integrated **`pallets/flask`** as the active default repository target with scope-aware graph disambiguation (`backend/graph/dependency_graph.py`), curated Flask QA ground truth, and historical commit co-change validation (`FLASK_HISTORICAL_COMMITS`), plus UI switching between `pallets/flask` and `SmartFix`.
    * *Remaining*: Add **`encode/httpx`** as an additional open-source benchmark target and automate historical PR/commit ground-truth extraction via `GitService.get_commit_history()` and `get_commit_diff()`.
  * **7. Hyperparameter, Embedding & Retrieval Experimentation [PLANNED]**:
    * **LLM Selection Comparison**: Benchmarking impact reasoning fidelity across DeepSeek-Coder, Qwen2.5-Coder, Mistral-7B, and Phi-3-mini.
    * **Top-$K$ & Depth Tuning**: Parameter sweeps across vector retrieval cutoffs ($K \in [3, 5, 10, 20]$) and graph traversal search horizons (depth $D \in [1, 2, 3]$).
    * **Embedding Techniques**: Comparing sparse lexical search (TF-IDF / BM25) against dense code representations (`Nomic-Embed-Code`, `BGE-Code-v1.5`, `StarCoder2-3B`).
    * **Chunking Strategies**: Evaluating AST semantic chunking (per function/class boundary) versus fixed-size token chunking with sliding-window overlap.
    * **Retriever Comparison**: Evaluating Pure Vector RAG vs. Graph-Only Walk vs. Hybrid Graph-Vector Alpha Fusion ($\alpha \in [0.0, 1.0]$).

* **Phase 3 (Upcoming: Universal Polyglot Engine & Dynamic Service Discovery)**:
  * **Polyglot Call-Graph Construction**: Extending `DependencyGraphBuilder` to resolve cross-language calls and module definitions across TypeScript/JavaScript, Java, C, and Rust.
  * **Dynamic Microservice Discovery**: Replacing hardcoded port/regex matching with dynamic service boundary detection via OpenAPI/Swagger specifications, Docker Compose/Kubernetes network manifests, and protobuf/gRPC contract definitions.
