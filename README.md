# OmniCloud FinOps Agent

OmniCloud FinOps Agent is a powerful, full-stack Cloud Cost Intelligence platform designed for Shift-Left FinOps. It empowers engineering teams and financial operations to visualize cloud expenditures, identify cost anomalies, and receive actionable insights from an AI Agent that can query real billing data.

## 🚀 How the Project Works

The application operates fundamentally as an agentic AI chatbot tailored for Cloud Cost Optimization. Here is the operational flow:

### 1. **Data Ingestion & Aggregation**
The system processes cloud billing data—like Azure/AWS CSV exports (EA Focus formats) to track resource expenditures. `Pandas` heavily parses these exports to calculate total spends, find underutilized/idle resources, detect spikes (anomalies), and calculate RI (Reserved Instance) potential savings. 

### 2. **Agentic AI Core**
When a user asks a cloud-cost-related question via the React frontend, the request goes to the backend where the **Agentic Loop** begins:
- The backend compiles the chat history from **Firebase**.
- The AI Engine (powered by locally hosted `Ollama` models or external AI vendors via `OpenRouter`/`Gemini`) acts on the prompt.
- **Model Context Protocol (MCP) Tools:** The LLM does not merely answer from pre-trained knowledge; it actively calls tools (functions) to fetch and summarize live data, such as `_get_focus_df` to parse billing CSVs.
- The system supports an iterative loop, meaning the AI can run multiple functional tool calls back-to-back before finalizing an executive summary for the user. 

### 3. **Persistence and Dashboards**
All agent interactions (Chat Sessions) and generated Cost Reports are stored persistently via **Firebase Firestore**. A dedicated dashboard synthesizes live parsed KPI metrics (Total Spend, Top Spending Accounts, Idle Resources, and Anomaly Counts) to provide a real-time, top-down view of the infrastructure.


## 🛠️ Technology Stack & Rationale

### Frontend
* **React 19:** Used for building the dynamic, highly responsive user interfaces. React's component-based design is perfect for displaying dynamic KPI charts, chat interfaces, and complex report visuals seamlessly.
* **Vite:** A lightning-fast build tool and dev server. Used over Create-React-App for superior Hot-Module Replacement (HMR) speeds and optimized, faster production builds.
* **Vanilla CSS:** Used over utility-first frameworks like Tailwind for precise, bespoke, and flexible visual styling that supports smooth gradients and deep dark mode aesthetics typical for premium enterprise software. 
* **React Markdown:** To seamlessly render text formatting, tables, and code snippets natively produced by the AI Agent.

### Backend
* **Python 3 / FastAPI:** The core engine of the server. FastAPI is chosen for its extremely high performance (built over Starlette and Pydantic) and Native Async support, which is mandatory for asynchronous LLM HTTP calls and scalable, quick data reporting endpoints.
* **Uvicorn:** The lightning-fast ASGI server that runs the FastAPI application.
* **Firebase Admin SDK:** A serverless approach to authentication and real-time NoSQL databases. It's utilized to store chat session histories, saved reports, and metadata reliably without managing a dedicated SQL server.
* **Pandas:** The industry standard for robust data manipulation. It handles high-volume billing CSV parsing, filtering idle instances dynamically, and aggregating data on the fly.
* **HTTPX:** A fully asynchronous HTTP client. Chosen over standard `requests` because it allows non-blocking API calls out to OpenRouter, Gemini, and local Ollama interfaces to ensure the web server is not bottlenecked waiting for AI inference.
* **Boto3:** The AWS SDK for Python. Used to interact directly with AWS APIs, fetch cost explorer datasets, and analyze compute resources directly if connected.
* **MCP (Model Context Protocol) Tools Pattern:** Using function calling formats that map standard Python analytical functions into tools that the LLM can dynamically trigger to derive deterministic data insights logically. 

## ⚙️ Getting Started

### Backend Setup
1. Navigate to the `backend/` directory.
2. Install Python dependencies: `pip install -r ../requirements.txt`
3. Configure your `.env` (Use `.env.example` as a template for LLM API keys and Firebase keys).
4. Run the Uvicorn server: 
   ```bash
   uvicorn main:app --reload
   ```

### Frontend Setup
1. Navigate to the `frontend/` directory.
2. Install Node dependencies: `npm install`
3. Run the Vite development server:
   ```bash
   npm run dev
   ```
