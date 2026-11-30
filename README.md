# Virtual SRE / AIOps Platform (LLMOps)

This repository implements a **Virtual Site Reliability Engineer (SRE)** and **AIOps Platform**. It connects an LLM agent (Llama 3.3 via Groq) directly to a simulated observability stack (Prometheus and Loki) and a local Vector Database (PostgreSQL with `pgvector`) containing SRE runbooks.

The agent diagnoses infrastructure anomalies by executing tools to inspect logs and metrics, correlating the findings with the internal knowledge base and proposing a mitigation. Every tool is read-only: the agent can observe and recommend, never change the system (see `docs/adr/0004-agent-tools-are-read-only-by-design.md`).

---

## 🏗️ Architecture & Component Stack

1. **AI SRE Agent (FastAPI)**: Serves as the brain, with five read-only tools — `query_prometheus_metrics`, `query_loki_logs`, `search_sre_manual`, `query_git_history`, `query_aws_health` — and reasons about incidents using Llama 3.3.
2. **Vector DB (PostgreSQL + pgvector)**: Stores vectorized SRE manuals and runbooks. Uses local `sentence-transformers` for embedding generation.
3. **Observability Stack**:
   - **Prometheus**: Collects resource metrics.
   - **Loki**: Stores application logs.
   - **Grafana**: Visualizes the incident with pre-configured dashboards.
4. **Mock Generator**: A background service (`mock_generator.py`) that continuously simulates a production crisis (OOMKilled events and CPU spikes) to feed Grafana and Loki.

### Architecture Diagram

```mermaid
graph TD
    User([👨‍💻 SRE Engineer]) -->|Asks Question| API(FastAPI: AIOps Agent)
    
    subgraph Core AI
        API -->|1. LLM Reasoning| Groq(Groq: Llama 3.3)
        API -->|2. Generate Embeddings| ST[SentenceTransformers]
    end
    
    subgraph Observability
        API -->|Query Metrics| Prom(Prometheus)
        API -->|Query Logs| Loki(Loki)
        Prom --- Grafana(Grafana)
        Loki --- Grafana
    end
    
    subgraph Knowledge Base
        ST -->|Vector Search| PG[(PostgreSQL + pgvector)]
        Docs[docs/*.md] -->|make seed| PG
    end
    
    subgraph External Mocks
        API -->|Check Commits| Git[GitHub / CI-CD]
        API -->|Check Outages| AWS[AWS Health Dashboard]
    end
    
    Mock(Mock Generator) -->|Pushes Spikes| Prom
    Mock -->|Pushes Errors| Loki
```

---

## ⚡ Quick Start: Running the Simulation

Follow these steps to run the complete environment locally or on another machine.

### 1. Prerequisites
- Docker and Docker Compose installed.
- A **Groq API Key** (Get one for free at [console.groq.com](https://console.groq.com/)).

### 2. Configuration (`.env`)
Create a `.env` file in the root of the repository and add your Groq API Key:

```env
GROQ_API_KEY=gsk_your_groq_api_key_here
```
*(Note: `.env` is ignored by git to keep your credentials safe).*

### 3. Spin Up the Stack
Run the following command to build the containers and launch the services:

```bash
make up
```

This starts all services:
- FastAPI API: `http://localhost:8000`
- Grafana: `http://localhost:3000` (User/Password: `admin` / `admin`)
- Prometheus: `http://localhost:9090`
- Loki: `http://localhost:3100`

### 4. Feed the Vector Knowledge Base (Seeding)
Once the containers are running and healthy, seed the database with the SRE runbook:

```bash
make seed
```

---

## 🔬 How to Simulate the Incident & Test the Agent

The background `mock-generator` container continuously runs a 2-minute cycle simulating an incident:
- **Normal state**: CPU usage is low (20%), logs show typical heartbeat lines.
- **Crisis state**: CPU spikes to 98%, throwing `OOMKilled` errors in the logs.
- **Recovery state**: The new pod encounters startup probe delays while loading weights, triggering `startupProbe failed: connection refused` before returning to normal.

### Step 1: Open the Grafana Dashboard
Access **http://localhost:3000** (default credentials: `admin` / `admin`).
Open the **AIOps / SRE Incident Dashboard** to see the CPU spikes crossing the threshold in real time, and the container restart logs populated in the Loki log viewer.

### Step 2: Query the Virtual SRE Agent
Go to the FastAPI interactive docs at **http://localhost:8000/docs** or use `curl` to ask the agent:

```bash
curl -X POST "http://localhost:8000/ask" \
     -H "Content-Type: application/json" \
     -d '{"question": "Why did the FastAPI application become slow or unresponsive in the last few minutes? Check metrics and logs."}'
```

#### What happens under the hood?
1. The model receives the question with the tool schemas attached.
2. It decides which tools to call. In one round it can request several at once — typically `query_prometheus_metrics` and `query_loki_logs`, then `search_sre_manual` when it needs the runbook.
3. Each tool runs locally against Prometheus, Loki or pgvector, and its output is appended to the conversation as a tool message.
4. The model writes the diagnosis from those results. The loop is deliberately one round deep: it cannot chain a second query, which keeps latency and cost bounded (and is recorded as a limitation in ADR 0001).

---

## 📁 Repository Structure

- `app/main.py`: Main FastAPI application, system prompts, and tool handlers.
- `mock_generator.py`: Generates the CPU metrics and pushes log streams to Loki.
- `docs/*.md`: The SRE runbooks and manuals that `make seed` ingests into the vector store.
- `grafana/`: Auto-provisioning configs for data sources and dashboards.
- `prometheus.yml`: Config file targeting the mock-generator exporter.
- `k8s/k8s-platform-manifests.yaml`: Reference Kubernetes deployment (Deployment, Service, HPA, PDB).
- `terraform/`: the AWS-side variant — VPC, subnets, IAM roles, an RDS `pgvector` instance and an ECS Fargate service behind an ALB (the Kubernetes manifest is the EKS counterpart, not something this Terraform creates).
- `docs/adr/`: Architecture decisions and the trade-offs behind them.
- `Dockerfile` & `docker-compose.yml`: Containerization and service orchestration.
- `Makefile`: Convenient commands for local development lifecycle.

---

## ☸️ Kubernetes Deployment (reference manifest)

`k8s/k8s-platform-manifests.yaml` is the deployment shape the application was designed for, not a
copy of the local compose file:

- **Two replicas with pod anti-affinity** and `maxUnavailable: 0`, so a rolling update never takes
  the API below its two replicas.
- **Startup probe with a 5-minute budget** because the embedding model is loaded at boot; a generic
  10-second readiness probe would restart the pod mid-download.
- **HPA on memory** (80% utilisation), since the model is the dominant consumer.
- **PodDisruptionBudget `minAvailable: 1`** so a node drain cannot evict both replicas.
- **Restricted security context**: non-root uid 10001 (the image's `agent_user`), read-only root
  filesystem, all capabilities dropped, `seccompProfile: RuntimeDefault`, and no service account
  token mounted. The only writable paths are the embedding cache and `/tmp`, both `emptyDir`.
- **Explicit image tag** (`:1.0.0`) rather than `:latest`, so a rollback is a tag change.

The image reference and the database hostname are placeholders; replace them with the ECR
repository you publish to and the endpoint from `terraform/output.tf`.


---

## 📄 License

MIT — see [LICENSE](LICENSE).
