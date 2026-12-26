# 5.1. Service Catalog

## 1. Services by Category

The *Support* column comes from each family's manifest `support:` block. Tiers are `stable`, `experimental`, `community` and `unsupported`; selectable is not the same as validated. A family is `stable` only with cited qualification evidence at a release tag.

### 1.1. agents

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [airflow](Service-Airflow) | Apache Airflow (DAG orchestrator) | experimental | all, data-eng | AIRFLOW_SOURCE | disabled | container, disabled | supabase, litellm, redis |
| [celery](Service-Celery) | Celery + Flower (async jobs) | experimental | all, gen-ai-eng, gen-ai-rag | CELERY_SOURCE | disabled | container, disabled | redis, backend, supabase, litellm |
| [hermes](Service-Hermes) | Hermes (programmable AI agent) | experimental | all, gen-ai-eng | HERMES_SOURCE, HERMES_INIT_SOURCE | container | container, localhost, disabled | litellm |
| [lightrag](Service-Lightrag) | LightRAG (graph-augmented RAG server) | experimental | all, gen-ai-rag | LIGHTRAG_SOURCE | disabled | container, localhost, disabled | litellm |
| [mcp-servers](Service-Mcp-Servers) | Curated MCP Servers | experimental | all, gen-ai-eng, gen-ai-rag | MCP_SERVERS_SOURCE | disabled | container, disabled | supabase, neo4j, searxng |
| [n8n](Service-N8n) | n8n (workflow automation) | experimental | all, gen-ai-eng, gen-ai-rag | N8N_SOURCE, N8N_INIT_SOURCE | container | container, disabled | supabase, redis, litellm |
| [openclaw](Service-Openclaw) | OpenClaw (AI agent gateway) | experimental | all, gen-ai-eng | OPENCLAW_SOURCE, OPENCLAW_INIT_SOURCE | disabled, container | disabled, container, localhost | litellm |
| [trueforge](Service-Trueforge) | TrueForge (agent runtime: MCP + approvals + schedules) | experimental | all, gen-ai-eng | TRUEFORGE_SOURCE | disabled | container, disabled | supabase, redis, litellm |

### 1.2. aggregate

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [doc-processor](Service-Doc-Processor) | doc-processor | n/a | all, gen-ai-creative, gen-ai-rag | - | - | - | - |
| [multi2vec-clip](Service-Multi2vec-Clip) | multi2vec-clip | n/a | all, gen-ai-creative | - | - | - | - |
| [stt-provider](Service-Stt-Provider) | stt-provider | n/a | all, gen-ai-creative, gen-ai-eng | - | - | - | - |

### 1.3. apps

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [backend](Service-Backend) | Backend API (FastAPI) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | BACKEND_SOURCE | container | container | supabase, redis, litellm |
| [jenkins](Service-Jenkins) | Jenkins (Maven Spark app builder) | experimental | all, data-eng | JENKINS_SOURCE | disabled | container, disabled | minio |
| [jupyterhub](Service-Jupyterhub) | JupyterHub (DS/ML + LLM notebooks) | experimental | all, data-eng, gen-ai-eng, ml-eng, trading | JUPYTERHUB_SOURCE | container | container, disabled | supabase, redis, litellm |
| [label-studio](Service-Label-Studio) | Label Studio (dataset review + annotation) | experimental | all, ml-eng | LABEL_STUDIO_SOURCE | disabled | container, disabled | supabase, minio |
| [llm-graph-builder](Service-Llm-Graph-Builder) | Neo4j LLM Graph Builder | experimental | all, gen-ai-rag | LLM_GRAPH_BUILDER_SOURCE | disabled | container, disabled | neo4j, litellm, kong |
| [local-deep-researcher](Service-Local-Deep-Researcher) | Local Deep Researcher (LangGraph research agent) | experimental | all, gen-ai-eng, gen-ai-rag | LOCAL_DEEP_RESEARCHER_SOURCE | container | container, disabled | searxng, litellm |
| [mlflow](Service-Mlflow) | MLflow (experiment tracking + artifacts) | experimental | all, ml-eng, trading | MLFLOW_SOURCE | disabled | container, disabled | supabase, minio |
| [open-webui](Service-Open-Webui) | Open WebUI (chat interface) | experimental | all, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng | OPEN_WEB_UI_SOURCE | container | container, disabled | supabase, redis, litellm |
| [verba](Service-Verba) | Verba (archived Weaviate RAG UI) | experimental | all, gen-ai-rag | VERBA_SOURCE | disabled | container, disabled | weaviate, litellm, kong |
| [zeppelin](Service-Zeppelin) | Apache Zeppelin (Spark-first notebook) | experimental | all, data-eng, ml-eng | ZEPPELIN_SOURCE | disabled | container, disabled | spark, minio |

### 1.4. data

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [iceberg-rest](Service-Iceberg-Rest) | Apache Iceberg REST Catalog | experimental | all, data-eng | ICEBERG_REST_SOURCE | disabled | container, disabled | minio, supabase |
| [minio](Service-Minio) | MinIO (S3-compatible object storage) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | MINIO_SOURCE, MINIO_INIT_SOURCE | container | container, disabled | supabase |
| [neo4j](Service-Neo4j) | Neo4j (graph database) | experimental | all, data-eng, gen-ai-eng, gen-ai-rag | NEO4J_GRAPH_DB_SOURCE | container | container, localhost, disabled | supabase |
| [redis](Service-Redis) | Redis (cache & queue) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | REDIS_SOURCE | container | container | supabase |
| [redpanda](Service-Redpanda) | Redpanda (Kafka API streaming) | experimental | all, data-eng | REDPANDA_SOURCE | disabled | container, disabled | - |
| [spark](Service-Spark) | Apache Spark (standalone cluster) | experimental | all, data-eng, ml-eng | SPARK_SOURCE | disabled | container, disabled | minio |
| [supabase](Service-Supabase) | Supabase (db, auth, api, storage, realtime, studio, meta) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | SUPABASE_DB_SOURCE, SUPABASE_DB_INIT_SOURCE, SUPABASE_META_SOURCE, SUPABASE_STORAGE_SOURCE, SUPABASE_AUTH_SOURCE, SUPABASE_API_SOURCE, SUPABASE_REALTIME_SOURCE, SUPABASE_STUDIO_SOURCE | container | container, disabled | - |
| [supavisor](Service-Supavisor) | Supavisor (Postgres transaction pooler) | experimental | all, data-eng, gen-ai-eng, gen-ai-rag, ml-eng | SUPAVISOR_SOURCE | disabled | container, disabled | supabase |
| [trino](Service-Trino) | Trino | experimental | all, data-eng | TRINO_SOURCE | disabled | container, disabled | minio, iceberg-rest |
| [weaviate](Service-Weaviate) | Weaviate (vector database) | experimental | all, data-eng, gen-ai-creative, gen-ai-rag | WEAVIATE_SOURCE, WEAVIATE_INIT_SOURCE, MULTI2VEC_CLIP_SOURCE | container, container-cpu | container, localhost, disabled, container-cpu, container-gpu | supabase, litellm |

### 1.5. infra

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [backup](Service-Backup) | Backup / restore (Postgres + consistent database snapshots -&gt; S3) | experimental | all, data-eng, ml-eng, trading | BACKUP_SOURCE | disabled | container, disabled | supabase |
| [cloudflared](Service-Cloudflared) | Cloudflare Tunnel (public edge) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | CLOUDFLARED_SOURCE | disabled | container, disabled | kong |
| [globals](Service-Globals) | Globals (project + branding) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | - | - | - | - |
| [grafana](Service-Grafana) | Grafana (observability UI + alerting) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | GRAFANA_SOURCE | disabled | container, disabled | prometheus, supabase, kong, ray |
| [kong](Service-Kong) | Kong (API gateway) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | KONG_API_GATEWAY_SOURCE | container | container | supabase, redis |
| [langfuse](Service-Langfuse) | Langfuse (LLM traces + evals) | experimental | all, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | LANGFUSE_SOURCE | disabled | container, disabled | supabase, redis, minio, litellm, kong, ray |
| [loki](Service-Loki) | Loki (queryable log store) | experimental | all, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng | LOKI_SOURCE | disabled | container, disabled | kong, ray |
| [otel-collector](Service-Otel-Collector) | OpenTelemetry Collector (telemetry ingest) | experimental | all, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng | OTEL_COLLECTOR_SOURCE | disabled | container, disabled | tempo, loki |
| [prometheus](Service-Prometheus) | Prometheus (metrics scraper + TSDB) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | PROMETHEUS_SOURCE | disabled | container, disabled | supabase, redis, kong, ray |
| [ray](Service-Ray) | Ray (distributed compute substrate) | experimental | all, ml-eng | RAY_SOURCE | disabled | ray-container-cpu, ray-container-gpu, disabled | supabase, redis |
| [tempo](Service-Tempo) | Tempo (distributed trace store) | experimental | all, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng | TEMPO_SOURCE | disabled | container, disabled | kong, ray |

### 1.6. llm

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [cloud-providers](Service-Cloud-Providers) | Cloud LLM providers (OpenAI, Anthropic, OpenRouter) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | CLOUD_OPENAI_SOURCE, CLOUD_ANTHROPIC_SOURCE, CLOUD_OPENROUTER_SOURCE | disabled | enabled, disabled | litellm |
| [litellm](Service-Litellm) | LiteLLM gateway (LLM router) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | LITELLM_SOURCE | container | container | supabase, redis |
| [local-llm-attach](Service-Local-Llm-Attach) | Local LLM (attach to a host server) | experimental | all, gen-ai-eng | LOCAL_LLM_ATTACH_SOURCE | disabled | localhost, disabled | litellm, ollama |
| [ollama](Service-Ollama) | Ollama (local LLM engine) | experimental | all, data-eng, gen-ai-creative, gen-ai-eng, gen-ai-rag, ml-eng, trading | LLM_PROVIDER_SOURCE | ollama-container-cpu | ollama-container-cpu, ollama-container-gpu, ollama-localhost, none | supabase, litellm |
| [tei-reranker](Service-Tei-Reranker) | TEI Reranker (mxbai-rerank-base-v1) | experimental | all, gen-ai-rag, ml-eng | TEI_RERANKER_SOURCE | disabled | container-cpu, container-gpu, localhost, disabled | - |
| [vllm-metal](Service-Vllm-Metal) | vLLM (Metal) — managed Apple-silicon LLM server | experimental | all, gen-ai-eng | VLLM_METAL_SOURCE | disabled | managed-localhost, disabled | litellm |

### 1.7. media

| Service | Title | Support | Tracks | SOURCE | Default | Values | Start order |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [asset-baker](Service-Asset-Baker) | Asset Baker (Blender HP→LP bake) | experimental | all, gen-ai-creative | ASSET_BAKER_SOURCE | disabled | container-cpu, disabled | minio |
| [asset-worker](Service-Asset-Worker) | Asset Worker (glTF post-processing) | experimental | all, gen-ai-creative | ASSET_WORKER_SOURCE | disabled | container, disabled | minio |
| [blender-mcp](Service-Blender-Mcp) | Blender MCP | experimental | all, gen-ai-creative | BLENDER_MCP_SOURCE | disabled | localhost, managed-localhost, managed-localhost-official, disabled | - |
| [chatterbox](Service-Chatterbox) | Chatterbox (voice-cloning TTS, GPU) | experimental | all, gen-ai-creative, gen-ai-eng | - | - | - | tts-provider |
| [comfyui](Service-Comfyui) | ComfyUI (image generation) | experimental | all, gen-ai-creative, gen-ai-eng | COMFYUI_SOURCE, COMFYUI_INIT_SOURCE | container-cpu, container | container-cpu, container-gpu, localhost, managed-localhost-mps, disabled, container | supabase, litellm, ollama |
| [crawl4ai](Service-Crawl4ai) | Crawl4AI (JS-capable web extraction) | experimental | all, gen-ai-rag | CRAWL4AI_SOURCE | disabled | container, disabled | - |
| [docling](Service-Docling) | Docling (document processor) | experimental | all, gen-ai-creative, gen-ai-rag | DOC_PROCESSOR_SOURCE | disabled | disabled, docling-localhost, docling-container-gpu | - |
| [docling-lightrag-adapter](Service-Docling-Lightrag-Adapter) | Docling LightRAG adapter | experimental | all | - | - | - | - |
| [fal](Service-Fal) | FAL Cloud Media | experimental | all, gen-ai-creative | FAL_SOURCE | disabled | enabled, disabled | - |
| [parakeet](Service-Parakeet) | Parakeet (NVIDIA STT engine) | experimental | all, gen-ai-creative, gen-ai-eng | STT_PROVIDER_SOURCE | speaches-container-cpu | speaches-container-cpu, speaches-container-gpu, parakeet-container-gpu, parakeet-localhost, whisper-cpp-localhost, disabled | litellm |
| [searxng](Service-Searxng) | SearXNG (privacy metasearch) | experimental | all, gen-ai-eng, gen-ai-rag | SEARXNG_SOURCE | container | container, disabled | redis |
| [speaches](Service-Speaches) | Speaches (unified TTS + STT) | experimental | all, gen-ai-creative, gen-ai-eng | - | - | - | parakeet, tts-provider |
| [speech-gate](Service-Speech-Gate) | Speech gate (voice-activity check) | experimental | all, gen-ai-creative, gen-ai-eng | SPEECH_GATE_SOURCE | container | container, disabled | speaches |
| [tika](Service-Tika) | Apache Tika (fallback extractor) | experimental | all, gen-ai-eng, gen-ai-rag | TIKA_SOURCE | disabled | container, tika-localhost, disabled | - |
| [tts-provider](Service-Tts-Provider) | TTS provider (text-to-speech engine selector) | experimental | all, gen-ai-creative, gen-ai-eng | TTS_PROVIDER_SOURCE | speaches-container-cpu | speaches-container-cpu, speaches-container-gpu, chatterbox-container-gpu, chatterbox-localhost, disabled | litellm |
