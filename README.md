# 🤖 BigQuery Data Agent

An AI-powered data agent that allows users to ask natural-language questions about datasets stored in **Google BigQuery**. Instead of relying on a fixed database structure, the agent first discovers available datasets and schemas before generating SQL queries and retrieving relevant results.

## 🚀 Features

* 🔍 **Automatic Dataset Discovery** — Identifies available BigQuery datasets and tables.
* 🧩 **Schema Discovery** — Inspects table schemas before generating queries.
* 💬 **Natural Language Queries** — Ask questions about your data in plain English.
* 🧠 **AI-Powered SQL Generation** — Generates SQL queries based on the user's question and discovered schema.
* 📊 **Dynamic Data Analysis** — Works with evolving datasets, tables, and columns.
* ☁️ **Google Cloud Integration** — Built using Google Cloud services.
* 🚀 **Cloud Run Deployment** — Deployed as a scalable cloud application.

## 🏗️ Architecture

```text
User Question
      ↓
AI Data Agent
      ↓
Dataset Discovery
      ↓
Schema Discovery
      ↓
SQL Generation
      ↓
BigQuery
      ↓
Query Results
      ↓
Natural Language Response
```

## 🛠️ Tech Stack

* **Python**
* **Google ADK**
* **Google BigQuery**
* **Google Cloud**
* **Cloud Run**
* **Generative AI / LLM**
* **SQL**

## 💡 How It Works

1. The user asks a question in natural language.
2. The agent discovers the available BigQuery datasets and tables.
3. It retrieves the relevant table schemas.
4. The AI agent generates an appropriate SQL query.
5. The query is executed against BigQuery.
6. The results are processed and returned as an understandable response.

This workflow makes the agent more reliable because it does not assume a fixed database structure. It can adapt when new tables or columns are added to the datasets.

## ☁️ Live Deployment

The project is deployed on Google Cloud Run:

**https://bq-data-agent-921683012237.asia-south1.run.app**

## 📂 Project Structure

```text
.
├── agent.py
├── requirements.txt
└── README.md
```

> The project structure may evolve as additional features are added.

## 🔧 Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure Google Cloud

Make sure your Google Cloud project is configured and that the required BigQuery and AI permissions are available.

### 4. Run the Agent

Follow the project configuration and deployment instructions to start the agent locally or deploy it to Google Cloud Run.

## 🎯 Use Case

The BigQuery Data Agent is useful for organizations where datasets continuously evolve. Instead of manually inspecting database structures and writing SQL queries, users can interact with their data using natural language.

## 🌟 Why This Approach?

Traditional data applications often depend on predefined tables and columns. When the underlying data changes, queries and application logic may need to be updated.

This agent follows a **discover → understand → query → respond** workflow, allowing it to adapt to changing datasets and generate more reliable SQL queries.

## 📌 Future Improvements

* Add conversational memory
* Improve SQL validation and error handling
* Add query result visualizations
* Support multiple BigQuery projects
* Add authentication and role-based access
* Improve query optimization
* Add monitoring and evaluation for generated SQL

## 👩‍💻 Author

**Komal Pandey**

Built as a Google Cloud / Generative AI  exploring AI agents, BigQuery, and dynamic data analysis.
