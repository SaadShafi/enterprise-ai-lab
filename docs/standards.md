# Engineering standards

Every repository in the series meets this baseline before it is called done.

| Area | Java | Python |
| --- | --- | --- |
| Runtime | Java 21 LTS, Spring Boot 3, Gradle (Kotlin DSL) | Python 3.12, uv, pyproject.toml |
| Architecture | Hexagonal (ports and adapters), DDD, enforced by ArchUnit | Clean architecture (domain / application / adapters) |
| AI libraries | Spring AI, LangChain4j, DJL, Tribuo, ONNX Runtime | PyTorch, scikit-learn, XGBoost/LightGBM, Hugging Face, LangGraph |
| Testing | JUnit 5, Mockito, Spring web slices, Testcontainers, ArchUnit | pytest, coverage gate, RAGAS / DeepEval for LLM output |
| Quality | Compiler lint, JaCoCo coverage | Ruff, mypy (strict) |
| Observability | Micrometer, Prometheus, OpenTelemetry | Structured logs, MLflow, Evidently (drift) |
| Packaging | Distroless, non-root container | Slim, non-root container |

## Design patterns used across the series

- **Creational:** Factory, Abstract Factory, Builder
- **Structural:** Adapter, Facade, Decorator, Proxy
- **Behavioral:** Strategy, Chain of Responsibility, Observer / Pub-Sub, Template Method, Command, State, Mediator, Memento
- **Enterprise and distributed:** Repository, Unit of Work, CQRS, Event Sourcing, Saga, Outbox, Circuit Breaker, Retry, Bulkhead, API Gateway, Backend-for-Frontend, Sidecar
- **ML-specific:** Feature Store, Model Registry, Shadow and Canary deployment, Champion/Challenger, Human-in-the-Loop

## Security prerequisites (blocking)

1. Threat model (STRIDE), plus the OWASP Top 10 for LLM Applications for LLM, RAG and agent projects
2. OAuth2/OIDC with JWT, role and scope-based access, deny by default
3. Secrets only from the environment or a vault; `.env.example` only; secret scanning and push protection on
4. Supply chain: Dependabot, CodeQL, dependency review, pip-audit, minimal images, SBOM and signed releases at v1.0
5. Data protection: masking in logs, TLS, public or synthetic data only
6. API hardening: validation, size limits, rate limits, security headers, no leaked internals
7. LLM-specific: prompt-injection defences, output validation, PII redaction, tool allow-lists, token budgets
8. Repo policy: SECURITY.md, branch protection, required reviews and checks

## CI/CD

Every pull request runs lint, type checks, tests with coverage, CodeQL, dependency review and
the documentation build. Releases follow Semantic Versioning with Conventional Commits.

## Documentation

README, MkDocs tutorial (zero to deployed), C4 diagrams, ADRs, OpenAPI, model and data
cards, CONTRIBUTING and Code of Conduct, Apache-2.0 license.
