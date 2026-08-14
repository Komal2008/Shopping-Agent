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

#### 🧪 Testing & Sample Queries

The BigQuery Data Agent was tested using natural-language business queries across different analytical scenarios.

| Category                 | Sample Queries                                                                                                                                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 🔍 **Data Discovery**    | • What data do you have?<br>• What datasets are available?<br>• What tables are available?<br>• What columns are available?<br>• Can you explain the schema?<br>• What time period does the data cover?                                          |
| 🚲 **Station Analysis**  | • Which stations have the highest number of trips?<br>• What are the top 10 busiest stations?<br>• Which stations have the highest departures?<br>• Which stations have the highest arrivals?<br>• Which stations have the lowest activity?      |
| 🕐 **Time Analysis**     | • What are the busiest hours?<br>• When is bike traffic highest?<br>• What day has the highest number of trips?<br>• Are weekdays or weekends busier?<br>• Which stations are busiest in the morning/evening?                                    |
| 📍 **Location Analysis** | • Which neighborhoods have the highest bike traffic?<br>• Which areas have consistently high activity?<br>• Which stations are near major activity centers?<br>• Which areas are suitable for a coffee truck?                                    |
| ☕ **Business Analysis**  | • Which stations have the highest potential customer traffic?<br>• Which locations would maximize our customer base?<br>• What are the best 3 locations for coffee trucks?<br>• What data supports the recommendation?                           |
| 📊 **Comparison**        | • Compare the top 5 busiest stations.<br>• Compare weekday vs weekend traffic.<br>• Compare morning vs evening traffic.<br>• Which station has the most consistent traffic?                                                                      |
| 📈 **Trend Analysis**    | • How has station usage changed over time?<br>• Which stations have grown the most?<br>• Which stations have declining usage?<br>• Are there seasonal patterns?                                                                                  |
| 💰 **Decision Making**   | • If we can open one coffee truck, where should it go?<br>• If we can open three, which locations should we choose?<br>• What are the risks?<br>• What additional data would improve the recommendation?<br>• What is your final recommendation? |

### ⭐ Featured Demo Query

> **"We have a budget for 3 coffee trucks. We want to find the best city bike stations to place our coffee trucks. What data do you have?"**

This query demonstrates the agent's ability to **discover available data, understand the schema, analyze relevant information, and support data-driven business decisions.**

### 🎯 Testing Goals

| Test Area                  | What We Validate                                                  |
| -------------------------- | ----------------------------------------------------------------- |
| **Schema Discovery**       | Agent can identify available datasets, tables, and columns        |
| **Natural Language → SQL** | Agent can translate business questions into SQL queries           |
| **Data Analysis**          | Agent can aggregate, filter, compare, and analyze data            |
| **Trend Detection**        | Agent can identify patterns over time                             |
| **Business Insights**      | Agent can turn analytical results into actionable recommendations |
| **Dynamic Data Handling**  | Agent can adapt to available datasets and schema changes          |


## ☁️ Live Deployment

The project is deployed on Google Cloud Run:

**https://bq-data-agent-921683012237.asia-south1.run.app**

##Screeshots
<img width="1888" height="981" alt="image" src="https://github.com/user-attachments/assets/ee2fb9dc-462b-4f7d-8a60-a4565a484578" />

<img width="1897" height="936" alt="image" src="https://github.com/user-attachments/assets/f49ce78c-5d8f-45e0-93a1-b99c0d032be0" /> 

<img width="1889" height="772" alt="Screenshot 2026-08-14 172700" src="https://github.com/user-attachments/assets/a514f9a2-b790-4ee1-94c5-397e3f5904ab" />
<img width="1897" height="936" alt="image" src="https://github.com/user-attachments/assets/7a99e3bb-941e-4e9c-83b6-46efeaa61b83" />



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
