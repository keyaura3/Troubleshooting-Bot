# SmartTS — Troubleshooting Bot

A private, locally hosted **RAG + Text-to-SQL chatbot** that helps technicians troubleshoot by asking questions in plain English and getting answers grounded in real data from the company's SQL Server databases.

Built from scratch over 3 months during my Summer 2024 internship at **Collins Aerospace**, by me and one other intern, written without AI coding assistants.

> **Note on code:** This project was built for Collins Aerospace, so the source code is proprietary and could not be published. This repo documents the project's architecture, design, and results.

---

## Highlights

- Improved technician productivity by **15% for experienced users** and **45% for novices**.
- Demoed to stakeholders, showing a potential **$1 million in savings**.
- Ran entirely on local, open-source models (Meta Llama 3.1 via Ollama), so company data stayed in-house.
- Owned the project end to end: timeline, data cleaning, SQL integration, and cloud deployment planning.
- Collected feedback from technicians and other users and made design decisions based on their needs.

## What Made This Hard

![SmartTS Architecture, annotated](images/smartts-architecture-annotated.png)

The overall pattern (retrieval-augmented text-to-SQL) is well known. The difficulty was in building it end to end, on real enterprise data, with a two-person intern team in 3 months and no AI coding help (this was mid-2024).

1. **Messy enterprise data.** The bot had to answer questions across 13 production SQL Server databases (troubleshooting, warranty, purchasing, test equipment and more). That meant cleaning data and learning each schema well enough for an LLM to query it correctly.
2. **Fully local LLM.** Meta's Llama 3.1, served locally with Ollama, so company data stayed in-house. A local model is less capable than a hosted one, so prompting and accuracy took more work.
3. **Accurate text-to-SQL.** A Qdrant vector store holds example questions paired with known-good SQL. Each new question is matched to the closest example, which guides the LLM toward a correct query.
4. **Full-stack app.** A React / Next.js chat front end and a Flask back end connecting the UI, vector store, LLM and database.
5. **Real users, real data.** Built for technicians on the shop floor working from test stand and workflow data, with measured productivity gains.

## Tech Stack

| Layer | Technologies |
|---|---|
| LLM | Meta Llama 3.1 and Llama 3.1 Instruct, served locally with **Ollama** |
| Retrieval | **Qdrant** vector database, few-shot prompting with example SQL queries |
| Data | **SQL Server** (multiple manufacturing and engineering databases), Databricks |
| Back end | **Python**, **Flask** |
| Front end | **React** (Next.js), Plotly.js |
| Deployment | Docker, AWS |

---

## How It Works

1. An employee types a question into the chat UI (**React** / Next.js).
2. The message goes to the back end (**Flask**).
3. The message is embedded with **Qdrant**.
4. A similarity search compares it to a table of few-shot examples (question → SQL query).
5. The closest example is sent to the LLM (**Llama 3.1**) along with the user's question.
6. The LLM uses that example to write an accurate SQL query for the new question.
7. The generated query runs against **SQL Server**.
8. The LLM combines the query results with the original question to write a response.
9. The data-driven response goes back through the back end (**Flask**).
10. The answer appears in the UI (**React** / Next.js).

Pairing retrieval of example queries with text-to-SQL keeps answers grounded in the actual data instead of the model's guesses.

---

## Architecture

### SmartTS Architecture (as built)

How technician and employee data flows from test stands and workflows into SQL Server, and how the chatbot pipeline sits on top of it. The prototype ran on a single local machine.

![SmartTS Architecture](images/smartts-architecture.png)

### The Future of SmartTS on the Cloud

The proposed next step: move the databases, LLM, and vector store to the cloud so every employee can reach the chatbot through a URL.

![The Future of SmartTS on the Cloud](images/smartts-cloud-future.png)

### Troubleshooting Bot on the Cloud (simplified)

A high-level view of the chatbot pipeline on its own.

![Troubleshooting Bot on the Cloud](images/tsbot-cloud-architecture.png)

---

## Files

| File | Description |
|---|---|
| [`docs/smartts-architecture.pdf`](docs/smartts-architecture.pdf) | Full system architecture (as built) |
| [`docs/smartts-cloud-future.pdf`](docs/smartts-cloud-future.pdf) | Proposed cloud architecture |
| [`docs/tsbot-cloud-architecture.pdf`](docs/tsbot-cloud-architecture.pdf) | Simplified chatbot pipeline |
