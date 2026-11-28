# Enterprise AI Lab

**Production-grade AI for enterprises: Java + Python, secure by design.**

![Projects](https://img.shields.io/badge/projects-16-indigo) ![Java](https://img.shields.io/badge/Java-21-orange) ![Python](https://img.shields.io/badge/Python-3.12-blue) ![License](https://img.shields.io/badge/license-Apache--2.0-blue)

Enterprise AI Lab is an open-source series of 16 AI projects across Machine Learning, Deep Learning,
LLMs, RAG and Agentic AI, built and documented in public by
[Muhammad Saad Shafi](https://saadshafi.com).

Most AI portfolios are notebooks. Every project here is built the way enterprises run AI:

- **Polyglot by design:** Python trains and serves models; Java runs the secure enterprise
  layer (APIs, workflows, integration). Nothing is written twice.
- **Architecture you can defend:** hexagonal / clean architecture, named design patterns,
  ADRs and C4 diagrams.
- **Security first:** OAuth2, threat models, OWASP Top 10 for LLM Applications, supply-chain
  scanning, fail-safe defaults.
- **Teachable:** every repo ships a step-by-step tutorial from zero to deployed.

## The projects

| # | Project | Category | Lead | Status |
| --- | --- | --- | --- | --- |
| 1 | [Real-time Banking Fraud Detection](https://github.com/SaadShafi/enterprise-ai-fraud-detection) | Machine Learning | Both | v1.0 |
| 2 | [Credit-Risk Scoring](https://github.com/SaadShafi/enterprise-ai-credit-risk) | Machine Learning | Python | v1.0 |
| 3 | [Demand and Sales Forecasting](https://github.com/SaadShafi/enterprise-ai-demand-forecasting) | Machine Learning | Python | v1.0 |
| 4 | [Scalable ML Pipeline on Spark (Lakehouse)](https://github.com/SaadShafi/enterprise-ai-spark-ml-pipeline) | Machine Learning | Java | v1.0 |
| 5 | [Document AI for Bank Forms (OCR + Extraction)](https://github.com/SaadShafi/enterprise-ai-document-intelligence) | Deep Learning | Python | v1.0 |
| 6 | [Object and Defect Detection](https://github.com/SaadShafi/enterprise-ai-object-detection) | Deep Learning | Python | v1.0 |
| 7 | [Urdu / Roman-Urdu NLP](https://github.com/SaadShafi/enterprise-ai-urdu-nlp) | Deep Learning | Python | v1.0 |
| 8 | [Skin-Tone-Aware Fashion Recommender](https://github.com/SaadShafi/enterprise-ai-fashion-recommender) | Deep Learning | Python | v1.0 |
| 9 | [Fine-tuned Domain LLM](https://github.com/SaadShafi/enterprise-ai-domain-llm) | LLM | Python | v1.0 |
| 10 | [LLM Evaluation and Guardrails Platform](https://github.com/SaadShafi/enterprise-ai-llm-guardrails) | LLM | Both | v1.0 |
| 11 | [AI Product Spec / PRD Generator](https://github.com/SaadShafi/enterprise-ai-prd-generator) | LLM | Java | v1.0 |
| 12 | [Banking Policy and Compliance Assistant (RAG)](https://github.com/SaadShafi/enterprise-ai-compliance-rag) | RAG | Java | v1.0 |
| 13 | [Multimodal RAG over PDFs, Tables and Images](https://github.com/SaadShafi/enterprise-ai-multimodal-rag) | RAG | Python | v1.0 |
| 14 | [GraphRAG Knowledge Assistant](https://github.com/SaadShafi/enterprise-ai-graphrag) | RAG | Both | v1.0 |
| 15 | [Multi-Agent Software Delivery Team](https://github.com/SaadShafi/enterprise-ai-multi-agent-delivery) | Agentic AI | Python | v1.0 |
| 16 | [Agentic RPA for Back-Office Operations](https://github.com/SaadShafi/enterprise-ai-agentic-rpa) | Agentic AI | Java | v1.0 |

## Reference architecture

```mermaid
flowchart TB
    clients["Clients: web and mobile apps, bank systems, JIRA, analysts"] -->|HTTPS, OAuth2 / JWT| java
    subgraph java["Java enterprise layer - Spring Boot 3, Java 21"]
        gw["API gateway + guardrails"]
        dom["Domain services<br/>hexagonal, DDD"]
        wf["Workflows and streams<br/>Temporal / Camunda, Kafka Streams, Spark"]
    end
    subgraph py["Python AI layer - Python 3.12"]
        serve["Model serving<br/>FastAPI, vLLM, ONNX"]
        train["Training and evaluation<br/>PyTorch, HF, MLflow, RAGAS"]
        agents["Agents and RAG ingestion<br/>LangGraph, MCP"]
    end
    subgraph data["Data and big data layer"]
        ops["PostgreSQL, Redis"]
        vec["pgvector, Qdrant, Neo4j"]
        lake["Kafka, MinIO, Delta / Iceberg, Spark, Trino"]
    end
    java -->|REST / gRPC / Kafka events| py
    java --> data
    py --> data
```

## More

[Project catalogue](docs/catalogue.md) - [Engineering standards](docs/standards.md) -
[Big data usage](docs/big-data.md)

## About the author

**Muhammad Saad Shafi**: engineering and product leader (CPO) who builds with AI, not just talks about it.
Background in enterprise Java, big data (Hortonworks, Cloudera), RPA, data science and
ML/DL consulting since 2019. [https://saadshafi.com](https://saadshafi.com)

## License

Apache License 2.0. Each project repository carries its own license file.
