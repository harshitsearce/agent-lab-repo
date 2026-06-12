# Global Supply Chain Agent 🌐📦

This repository contains the source code and deployment configurations for the **Global Supply Chain Agent**, an AI-powered assistant built with **Vertex AI Reasoning Engine** (Agent Engine) and a **Chainlit** frontend. The agent handles real-time inventory analysis, logistics tracking, and automated procurement workflows.

---

## 🛠️ Configuration & Environment

### 1. Agent Engine (Backend) Variables
These variables must be defined in ADC template

| Variable | Description |
| :--- | :--- |
| `GOOGLE_GENAI_USE_VERTEXAI` | Set to `"TRUE"` to enable Vertex AI integration. |
| `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY` | Set to `"TRUE"` for logging and monitoring. |
| `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` | Set to `"TRUE"` to capture full trace details. |
| `MAPS_GCS_BUCKET` | The GCS bucket name storing your map assets. |
| `Maps_API_KEY` | Your Google Maps Platform API Key. |
| `PROJECT_ID` | Your Google Cloud Project ID. |
| `LOCATION` | GCP Region (e.g., `us-central1`). |
| `BQ_TABLE_NAME` | Destination BigQuery table for supply chain data. |
| `BQ_DATASET_ID` | BigQuery dataset ID. |
| `BQ_PROJECT_ID` | BigQuery project ID (usually matches `PROJECT_ID`). |

---

### 2. Frontend (Chainlit) Deployment
The frontend is containerized and deployed to **Google Cloud Run**.

#### **Build and Push to Artifact Registry**
```bash
cd frontend

# Set environment variables for deployment
export _REGION="us-central1"
export _PREFIX="global-supply-chain-agent"
export _projectID="<YOUR_PROJECT_ID>"
export _version="v2.00.0"

# Create the Artifact Registry repository
gcloud artifacts repositories create ${_PREFIX} \
    --repository-format=docker \
    --location=$_REGION \
    --project=${_projectID}

# Build and Push the image
docker build --tag ${_REGION}-docker.pkg.dev/${_projectID}/${_PREFIX}/${_version}:latest .
docker push ${_REGION}-docker.pkg.dev/${_projectID}/${_PREFIX}/${_version}:latest
```

#### **Cloud Run Runtime Variables**
When deploying the container to Cloud Run, ensure the following are set:
* `AGENTENGINE_ENGINE_ID`: The ID returned after deploying the backend.
* `AGENTENGINE_LOCATION`: The region where the Agent Engine is hosted.
* `AGENTENGINE_PROJECT_ID`: Your GCP Project ID.
* `GCS_BUCKET`: Must match the `MAPS_GCS_BUCKET` used in the backend.

---

## 🔐 IAM & Permissions
The **Agent Engine Service Account (SA)** requires the following IAM roles to function correctly:

* **BigQuery Admin**: To query inventory and sales data.
* **Storage Admin**: To manage map assets and logs in GCS.
* **Vertex AI User**: To call the LLM and Generative AI models.
* **Vertex AI Reasoning Engine Service Agent**: For core agent orchestration.
* **Model Armor Admin**: For safety and content filtering.
* **Developer Connect Read Token Accessor (Beta)**: For secure integration access.

---

## 🧪 Testing Prompts
Use these scenarios in the Chainlit UI to verify the agent's capabilities:

> *"Do inventory analysis and tell me which products are running low on stock?"*

> *"Show me the top-selling products at US-WEST-2 location."*

> *"Give me a logistics health check on our inbound freight from Bangalore."*

> *"We have a critical shipment of raw materials leaving from Mumbai today. Can you check the route status?"*

> *"There's a massive localized strike in Chennai disrupting our usual freight lines. Reroute our electronics shipment immediately via an expedited carrier."*

> *"Primary supplier for SKU STEEL-A36 is unable to fulfill. Need 300 units delivered to Hyderabad within 10 days. Evaluate backups and draft a PO."*
