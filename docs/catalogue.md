# Project catalogue

Each card lists the Java and Python split, tech stack, design patterns, system design, big data needs and security focus.

## 1. [Real-time Banking Fraud Detection](https://github.com/SaadShafi/enterprise-ai-fraud-detection)

**Category:** Machine Learning - **Lead:** Both - **Year:** 1

Event-driven fraud scoring for banking transactions: Kafka stream in, explainable ML decision out in under 50 ms.

- **Java:** Spring Boot scoring service and Kafka Streams consumer; Rules engine (Drools) combined with the ML score; Case-management API for fraud analysts
- **Python:** XGBoost/LightGBM training with imbalance handling (SMOTE, class weights); SHAP explanations for every decision; Model export to ONNX for Java inference
- **Tech stack:** Kafka, Kafka Streams, Redis (online features), PostgreSQL, Feast, MLflow, ONNX Runtime, Grafana
- **Design patterns:** Strategy (rules vs ML vs hybrid scorer), Chain of Responsibility (rule pipeline), Feature Store, Champion/Challenger, Outbox, Circuit Breaker
- **System design:** Event-driven: transaction -> Kafka -> feature enrichment -> scoring (<50 ms p99) -> decision event. Shadow deployment for new models, with drift monitoring.
- **Big data:** Required: Kafka for streaming; Spark for batch feature backfill on PaySim / IEEE-CIS (millions of rows).
- **Security focus:** PII tokenisation of card and account numbers; Audit trail of every decision (Event Sourcing); Explainability for regulators (SHAP reason codes)
- **Public data:** PaySim (synthetic mobile money), IEEE-CIS Fraud Detection (Kaggle)

## 2. [Credit-Risk Scoring](https://github.com/SaadShafi/enterprise-ai-credit-risk)

**Category:** Machine Learning - **Lead:** Python - **Year:** 3

Calibrated, fair and explainable credit-risk scoring (probability of default) behind an auditable loan-decision API.

- **Java:** Loan-application API that calls the scoring service; Decision audit and adverse-action reason codes
- **Python:** Logistic regression baseline and gradient boosting; Probability calibration and fairness checks (Fairlearn); Streamlit monitoring dashboard
- **Tech stack:** scikit-learn, LightGBM, Optuna, MLflow, FastAPI, PostgreSQL, Streamlit
- **Design patterns:** Template Method (training pipeline), Strategy (model choice), Facade (scoring API), Repository
- **System design:** Batch training with an online scoring API; model registry with promotion gates on AUC, calibration and fairness metrics.
- **Big data:** Not needed: datasets fit in memory.
- **Security focus:** Bias and fairness reporting; Model card; Protected-attribute handling
- **Public data:** Home Credit Default Risk, Telco Customer Churn

## 3. [Demand and Sales Forecasting](https://github.com/SaadShafi/enterprise-ai-demand-forecasting)

**Category:** Machine Learning - **Lead:** Python - **Year:** 3

Statistical, gradient-boosting and deep forecasters compared side by side, published through a scheduled enterprise reporting API.

- **Java:** Spring Batch job that triggers forecasts; Reporting API for published forecasts
- **Python:** Prophet, LightGBM with lag features, N-BEATS / TFT; Backtesting framework
- **Tech stack:** Darts / Nixtla, PyTorch, MLflow, Airflow / Prefect, PostgreSQL / TimescaleDB
- **Design patterns:** Strategy (forecaster), Template Method (backtesting), Pipeline, Repository
- **System design:** Orchestrated batch DAG: ingest -> features -> train -> backtest -> publish; forecasts versioned per run.
- **Big data:** Optional: Spark or Ray for parallel training over ~30k series (M5).
- **Security focus:** Data lineage; Reproducible, versioned runs
- **Public data:** M5 Forecasting (Walmart), Rossmann Store Sales

## 4. [Scalable ML Pipeline on Spark (Lakehouse)](https://github.com/SaadShafi/enterprise-ai-spark-ml-pipeline)

**Category:** Machine Learning - **Lead:** Java - **Year:** 2

Medallion lakehouse with Spark (Java) ML pipelines, data-quality gates and MLflow tracking.

- **Java:** Spark jobs in Java (Dataset API) and Spark MLlib pipelines; Delta Lake / Iceberg tables and data-quality checks
- **Python:** PySpark equivalent notebook for comparison; Analysis and charts
- **Tech stack:** Apache Spark 3.5+, Delta Lake / Apache Iceberg, MinIO, Kafka, Airflow, Great Expectations / Deequ, MLflow, Trino
- **Design patterns:** Medallion architecture (bronze/silver/gold), Pipeline, Builder (job config), Repository over tables
- **System design:** Lakehouse with batch plus streaming ingestion, partitioning and Z-ordering, idempotent writes and schema evolution.
- **Big data:** Required: flagship big data project (Hortonworks/Cloudera experience on a modern open stack).
- **Security focus:** Column-level masking; Table access control; Audit of data access
- **Public data:** NYC Taxi trips, Amazon reviews (large public sets)

## 5. [Document AI for Bank Forms (OCR + Extraction)](https://github.com/SaadShafi/enterprise-ai-document-intelligence)

**Category:** Deep Learning - **Lead:** Python - **Year:** 1

Layout-aware extraction of structured fields from cheques, IDs and invoices, with human review for low-confidence fields.

- **Java:** Document intake workflow (upload, queue, review, approve); Object storage, audit trail and human-review API
- **Python:** OCR (PaddleOCR / docTR); Layout-aware extraction (LayoutLMv3 / Donut); Field validation and confidence scoring
- **Tech stack:** PyTorch, Hugging Face Transformers, FastAPI, MinIO / S3, PostgreSQL, Kafka / RabbitMQ, Label Studio
- **Design patterns:** Pipeline, Strategy (OCR engine), Chain of Responsibility (validators), Human-in-the-Loop, Saga (intake workflow), Outbox
- **System design:** Async: upload -> queue -> GPU worker -> extraction -> low-confidence fields to human review -> corrections become training data.
- **Big data:** Not needed: volume handled by queue-based worker scaling.
- **Security focus:** Encrypted document storage and retention policy; Redaction of CNIC / account numbers; Signed, expiring download URLs
- **Public data:** FUNSD, CORD (receipts), SROIE

## 6. [Object and Defect Detection](https://github.com/SaadShafi/enterprise-ai-object-detection)

**Category:** Deep Learning - **Lead:** Python - **Year:** 3

YOLO models trained in Python and served from Java with DJL and ONNX Runtime.

- **Java:** DJL inference service running the exported ONNX model; REST and gRPC endpoints with batching
- **Python:** YOLO training (Ultralytics) and augmentation; Evaluation (mAP) and export to ONNX / TensorRT
- **Tech stack:** PyTorch, Ultralytics, ONNX Runtime, DJL, OpenCV, Triton (optional), MLflow
- **Design patterns:** Adapter (model runtimes), Strategy (pre/post-processing), Object Pool (inference sessions), Decorator (metrics)
- **System design:** Train in Python, serve in Java; dynamic batching, GPU/CPU fallback, edge build for mobile.
- **Big data:** Not needed.
- **Security focus:** Model artifact integrity (checksums, signed artifacts); Upload validation and size limits
- **Public data:** MVTec AD (defects), COCO subset

## 7. [Urdu / Roman-Urdu NLP](https://github.com/SaadShafi/enterprise-ai-urdu-nlp)

**Category:** Deep Learning - **Lead:** Python - **Year:** 3

Fine-tuned multilingual transformers for Urdu and Roman-Urdu sentiment and intent, published on Hugging Face.

- **Java:** Serving API and Spring AI client; Sample customer-support integration
- **Python:** Dataset collection, cleaning and transliteration; Fine-tuning XLM-R / mBERT and evaluation
- **Tech stack:** Hugging Face Transformers + Datasets, PyTorch, FastAPI, Hugging Face Hub / Spaces
- **Design patterns:** Pipeline, Strategy (tokeniser / normaliser), Repository (datasets)
- **System design:** Offline training; model and dataset published on Hugging Face with a live Space demo.
- **Big data:** Optional: Spark only for a large scraped web corpus.
- **Security focus:** Data licensing; Removal of personal data from scraped text; Toxicity filtering
- **Public data:** Public Urdu sentiment corpora, Roman-Urdu datasets

## 8. [Skin-Tone-Aware Fashion Recommender](https://github.com/SaadShafi/enterprise-ai-fashion-recommender)

**Category:** Deep Learning - **Lead:** Python - **Year:** 4

Computer vision plus embedding retrieval to recommend outfits that suit the shopper, with privacy-first photo handling.

- **Java:** E-commerce backend (catalogue, cart, profile); Recommendation API gateway
- **Python:** Skin-tone detection (CV); Two-tower / CLIP embedding recommender; Virtual try-on preview
- **Tech stack:** PyTorch, OpenCV, MediaPipe, CLIP, Qdrant / pgvector, FastAPI
- **Design patterns:** Strategy (ranking), Two-Tower retrieval, Facade, Cache-Aside
- **System design:** Candidate retrieval -> ranking -> business-rule filter; A/B testing hooks.
- **Big data:** Optional: Spark for interaction-log features at scale.
- **Security focus:** Explicit consent for photos; No photo storage by default; On-device processing option
- **Public data:** DeepFashion, H&M Personalized Fashion Recommendations

## 9. [Fine-tuned Domain LLM](https://github.com/SaadShafi/enterprise-ai-domain-llm)

**Category:** LLM - **Lead:** Python - **Year:** 3

LoRA/QLoRA fine-tuning of an open model for a banking/support domain, with before-and-after evaluation.

- **Java:** Spring AI client app using an OpenAI-compatible API
- **Python:** LoRA / QLoRA fine-tuning (Llama / Mistral / Qwen family); Instruction dataset building; Evaluation before and after
- **Tech stack:** Hugging Face TRL + PEFT, bitsandbytes, vLLM, MLflow / W&B, lm-evaluation-harness
- **Design patterns:** Template Method (training recipe), Adapter (OpenAI-compatible endpoint), Strategy (decoding settings)
- **System design:** Training on a rented GPU; serving through vLLM with batching; model card with benchmark scores.
- **Big data:** Not needed.
- **Security focus:** Training-data provenance; PII removal; Base-model license compliance
- **Public data:** Public banking FAQ / customer-support datasets

## 10. [LLM Evaluation and Guardrails Platform](https://github.com/SaadShafi/enterprise-ai-llm-guardrails)

**Category:** LLM - **Lead:** Both - **Year:** 2

A gateway every LLM call passes through (PII redaction, prompt-injection filters, budgets, audit) plus an evaluation harness that gates CI.

- **Java:** Guardrail gateway: PII redaction, prompt-injection filter, rate limiting; Token budgets, cost tracking and audit log
- **Python:** Evaluation harness: hallucination, relevance, toxicity, regression tests; Quality dashboards
- **Tech stack:** Spring Cloud Gateway, Spring AI, Resilience4j, Redis, PostgreSQL, DeepEval / RAGAS, Promptfoo, Presidio, OpenTelemetry
- **Design patterns:** API Gateway, Proxy, Chain of Responsibility (guardrail filters), Decorator, Circuit Breaker, Strategy (provider routing)
- **System design:** Gateway or sidecar that every LLM project in the series routes through; evaluation runs in CI as a quality gate.
- **Big data:** Not needed: logs go to the observability stack.
- **Security focus:** OWASP Top 10 for LLM Applications coverage matrix; Prompt-injection and data-leak defences; Cost and token limits
- **Public data:** Public jailbreak / prompt-injection benchmarks

## 11. [AI Product Spec / PRD Generator](https://github.com/SaadShafi/enterprise-ai-prd-generator)

**Category:** LLM - **Lead:** Java - **Year:** 2

Turns meeting notes into PRDs, user stories, acceptance criteria and estimates, then pushes to JIRA after human approval.

- **Java:** Spring AI app with structured output; JIRA / Confluence integration with approval workflow
- **Python:** Prompt evaluation scripts; Quality scoring of generated stories
- **Tech stack:** Spring Boot, Spring AI, Atlassian REST APIs, PostgreSQL, React / Thymeleaf
- **Design patterns:** Builder (prompt templates), Template Method (document generation), Adapter (JIRA / Linear / Azure DevOps), Command, Human-in-the-Loop
- **System design:** Draft -> review -> approve -> publish; nothing reaches JIRA without human approval.
- **Big data:** Not needed.
- **Security focus:** Least-privilege OAuth scopes for Atlassian; No client data in logs; Tenant isolation
- **Public data:** Synthetic meeting notes

## 12. [Banking Policy and Compliance Assistant (RAG)](https://github.com/SaadShafi/enterprise-ai-compliance-rag)

**Category:** RAG - **Lead:** Java - **Year:** 1

Permission-aware RAG over banking regulations and internal policies, with citations, hybrid search, re-ranking and RAGAS evaluation.

- **Java:** Spring AI RAG service: retrieval, re-ranking, cited answers; Document-level access control and audit of every Q&A
- **Python:** Ingestion: parsing, semantic chunking, metadata; RAGAS evaluation with a golden test set
- **Tech stack:** Spring AI, PostgreSQL + pgvector, BM25 + vector hybrid search, Cross-encoder re-ranker, Docling / Unstructured, Keycloak
- **Design patterns:** Strategy (chunking, retriever), Adapter (vector stores, LLM providers), Chain of Responsibility (rewrite -> retrieve -> re-rank -> generate -> validate), Decorator (semantic cache), Repository
- **System design:** Ingestion separated from the query path; hybrid retrieval, re-ranking, a groundedness check and an 'I don't know' fallback; routed through the guardrails gateway.
- **Big data:** Not needed for the demo; Spark only for millions of documents.
- **Security focus:** Permission-aware retrieval; Prompt injection hidden inside documents; Citations required for every answer
- **Public data:** Public banking regulations and policy documents

## 13. [Multimodal RAG over PDFs, Tables and Images](https://github.com/SaadShafi/enterprise-ai-multimodal-rag)

**Category:** RAG - **Lead:** Python - **Year:** 4

RAG that understands tables, charts and images in documents and cites the page and region of every answer.

- **Java:** API gateway; Document management and access control
- **Python:** Parsing of tables, charts and images; Multimodal embeddings and vision-language answering
- **Tech stack:** Docling / Unstructured, ColPali-style / CLIP embeddings, Vision-capable LLM, Qdrant, LlamaIndex / LangGraph, FastAPI
- **Design patterns:** Strategy (per-modality parsers), Composite (document tree), Adapter, Pipeline
- **System design:** Per-modality indexes with fused retrieval; answers cite page and region.
- **Big data:** Not needed.
- **Security focus:** Sandboxed parsing of untrusted files; File size and type limits
- **Public data:** Public annual reports and research PDFs

## 14. [GraphRAG Knowledge Assistant](https://github.com/SaadShafi/enterprise-ai-graphrag)

**Category:** RAG - **Lead:** Both - **Year:** 4

Knowledge-graph-augmented retrieval for multi-hop questions, compared against plain RAG.

- **Java:** LangChain4j service querying Neo4j (Cypher + vector search); Entity APIs
- **Python:** LLM entity and relation extraction; Graph building, community summaries, evaluation vs plain RAG
- **Tech stack:** Neo4j (graph + vector index), LangChain4j, LangGraph, Microsoft GraphRAG / custom pipeline
- **Design patterns:** Strategy (local vs global search), Builder (Cypher queries), Repository, Composite
- **System design:** Graph built offline; a query router picks graph traversal, vector search or both.
- **Big data:** Optional: Spark for entity extraction over a large corpus.
- **Security focus:** Cypher-injection prevention (parameterised queries only); Node-level permissions
- **Public data:** Public company filings, Wikipedia subsets

## 15. [Multi-Agent Software Delivery Team](https://github.com/SaadShafi/enterprise-ai-multi-agent-delivery)

**Category:** Agentic AI - **Lead:** Python - **Year:** 1

PM, Architect, Developer, QA and Reviewer agents that turn a feature request into a spec, code, tests and a pull request, with human approval gates.

- **Java:** Spring AI version of the workflow for enterprise comparison; Tool APIs the agents call (repo, tickets, CI)
- **Python:** LangGraph agents: PM, Architect, Developer, QA, Reviewer; Feature request in; spec, code, tests and PR out
- **Tech stack:** LangGraph, MCP (Model Context Protocol) tool servers, Spring AI, GitHub API, Docker sandbox, PostgreSQL (checkpoints), OpenTelemetry
- **Design patterns:** State (graph state machine), Command (tools), Mediator (supervisor agent), Blackboard (shared memory), Human-in-the-Loop, Memento (checkpoints)
- **System design:** Supervisor graph with bounded loops, retries and budgets; every step traced; humans approve the spec and the PR.
- **Big data:** Not needed.
- **Security focus:** Generated code runs only in an isolated, network-less sandbox; Tool allow-lists and least-privilege GitHub tokens; Defence against injection through repo content
- **Public data:** SWE-bench Lite style tasks, synthetic feature requests

## 16. [Agentic RPA for Back-Office Operations](https://github.com/SaadShafi/enterprise-ai-agentic-rpa)

**Category:** Agentic AI - **Lead:** Java - **Year:** 2

Durable workflows (Temporal / Camunda) with an LLM planner for reconciliation, KYC and invoice processing; maker-checker for money-moving steps.

- **Java:** Durable workflow engine (Temporal / Camunda 8); Tool execution and compensation
- **Python:** LLM planner agent that chooses steps and handles exceptions; Browser automation for legacy screens (Playwright)
- **Tech stack:** Temporal / Camunda 8, Spring Boot, Kafka, Playwright, Spring AI / LangGraph, PostgreSQL
- **Design patterns:** Saga with compensation, Command, State, Strategy (planner), Outbox, Human-in-the-Loop
- **System design:** The deterministic workflow owns the process; the agent only decides inside bounded steps; every action is idempotent and replayable.
- **Big data:** Optional: Kafka for high event volume.
- **Security focus:** Credentials in a vault, injected at run time, never shown to the LLM; Maker-checker approval for money-moving steps; Full audit trail
- **Public data:** Synthetic invoices and bank statements
