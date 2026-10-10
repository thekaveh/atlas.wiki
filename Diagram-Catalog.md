# 9.4. Diagram Catalog

## 1. Generated Diagram Index

Generated catalog of split Atlas architecture perspectives.

| Diagram | Purpose |
| --- | --- |
| [Atlas Platform Overview](Architecture-Platform) | User entrypoints, Kong, apps, agents, LLM core, data stores, and cloud-provider boundaries. |
| [Bootstrapper Lifecycle](Architecture-Bootstrapper) | How start.sh flows through env loading, migrations, manifest synthesis, track filtering, Kong generation, compose assembly, and launch logs. |
| [SOURCE Configuration Model](Architecture-Source-Model) | Container, localhost, disabled, none, cloud-provider and managed-vLLM enablement, and adaptive-service behavior. |
| [Track Selection Matrix](Architecture-Tracks) | How Atlas tracks map to service families and force-disable out-of-track services. |
| [Network And Routing Topology](Architecture-Routing) | Host ports, Kong aliases, direct service ports, backend-network-only services, and localhost-mode boundaries. |
| [Data And RAG Flow](Architecture-Rag) | Ingestion, document processing, object storage, vector and graph stores, backend APIs, Open WebUI, and tool/MCP-adjacent flows. |
| [LLM Provider Flow](Architecture-Llm) | Ollama, managed vLLM Metal, LiteLLM, cloud passthroughs, Open WebUI, backend, MCP/tool access, and trace hooks. |
| [Data Engineering Lakehouse Flow](Architecture-Lakehouse) | MinIO, Iceberg REST, Supabase Postgres, Spark, JupyterHub, Zeppelin, Airflow, Trino, and Redpanda. |
| [Observability Flow](Architecture-Observability) | Prometheus, Grafana, Langfuse, OpenTelemetry Collector, Tempo, Loki, and service instrumentation boundaries. |
| [Security, Auth, And Secrets Boundary](Architecture-Security) | Route-specific Kong controls, backend identity validation, application-enforced plugin keys, runtime secrets, and explicitly public or operator-trusted surfaces. |
| [Service Admission Workflow](Architecture-Admission) | Manifest, compose fragment, topology row, env assembler, docs regeneration, diagrams, tests, and CI drift gates. |
