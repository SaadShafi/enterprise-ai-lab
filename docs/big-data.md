# Big data usage

Big data tools are a core requirement in 2 projects and optional in 6 more. Using Spark
where data fits in memory is a common portfolio mistake, so each choice is justified in that
project's ADRs.

| # | Project | Need | Why |
| --- | --- | --- | --- |
| 1 | [Real-time Banking Fraud Detection](https://github.com/SaadShafi/enterprise-ai-fraud-detection) | Required | Kafka for streaming; Spark for batch feature backfill on PaySim / IEEE-CIS (millions of rows). |
| 2 | [Credit-Risk Scoring](https://github.com/SaadShafi/enterprise-ai-credit-risk) | Not needed | datasets fit in memory. |
| 3 | [Demand and Sales Forecasting](https://github.com/SaadShafi/enterprise-ai-demand-forecasting) | Optional | Spark or Ray for parallel training over ~30k series (M5). |
| 4 | [Scalable ML Pipeline on Spark (Lakehouse)](https://github.com/SaadShafi/enterprise-ai-spark-ml-pipeline) | Required | flagship big data project (Hortonworks/Cloudera experience on a modern open stack). |
| 5 | [Document AI for Bank Forms (OCR + Extraction)](https://github.com/SaadShafi/enterprise-ai-document-intelligence) | Not needed | volume handled by queue-based worker scaling. |
| 6 | [Object and Defect Detection](https://github.com/SaadShafi/enterprise-ai-object-detection) | Not needed. |  |
| 7 | [Urdu / Roman-Urdu NLP](https://github.com/SaadShafi/enterprise-ai-urdu-nlp) | Optional | Spark only for a large scraped web corpus. |
| 8 | [Skin-Tone-Aware Fashion Recommender](https://github.com/SaadShafi/enterprise-ai-fashion-recommender) | Optional | Spark for interaction-log features at scale. |
| 9 | [Fine-tuned Domain LLM](https://github.com/SaadShafi/enterprise-ai-domain-llm) | Not needed. |  |
| 10 | [LLM Evaluation and Guardrails Platform](https://github.com/SaadShafi/enterprise-ai-llm-guardrails) | Not needed | logs go to the observability stack. |
| 11 | [AI Product Spec / PRD Generator](https://github.com/SaadShafi/enterprise-ai-prd-generator) | Not needed. |  |
| 12 | [Banking Policy and Compliance Assistant (RAG)](https://github.com/SaadShafi/enterprise-ai-compliance-rag) | Not needed for the demo; Spark only for millions of documents. |  |
| 13 | [Multimodal RAG over PDFs, Tables and Images](https://github.com/SaadShafi/enterprise-ai-multimodal-rag) | Not needed. |  |
| 14 | [GraphRAG Knowledge Assistant](https://github.com/SaadShafi/enterprise-ai-graphrag) | Optional | Spark for entity extraction over a large corpus. |
| 15 | [Multi-Agent Software Delivery Team](https://github.com/SaadShafi/enterprise-ai-multi-agent-delivery) | Not needed. |  |
| 16 | [Agentic RPA for Back-Office Operations](https://github.com/SaadShafi/enterprise-ai-agentic-rpa) | Optional | Kafka for high event volume. |

## Shared big data platform

- **Storage:** MinIO (S3-compatible) locally, S3 or GCS in the cloud; Delta Lake or Apache Iceberg
- **Processing:** Apache Spark 3.5+ (Java and PySpark), Structured Streaming
- **Streaming:** Apache Kafka (KRaft), Schema Registry with Avro or Protobuf
- **Orchestration:** Apache Airflow
- **Data quality and lineage:** Great Expectations or Deequ, OpenLineage
- **Query:** Trino

From Hadoop-era platforms to today: HDFS becomes object storage, Hive tables become
Iceberg/Delta, and NiFi flows become Kafka plus Airflow.
