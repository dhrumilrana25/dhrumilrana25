[![Dhrumil Rana · Founding Engineer at NovaChatAI](cover.svg)](https://dhrumilrana25.github.io/)

**[Portfolio](https://dhrumilrana25.github.io/) &nbsp; / &nbsp; [Résumé](https://dhrumilrana25.github.io/Dhrumil_Resume.pdf?v=20261223) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/dhrumil-rana-265316232/) &nbsp; / &nbsp; [Email](mailto:dhrumilrana25@gmail.com)**

## I’m Dhrumil, Founding Engineer at [NovaChatAI](https://www.novachat.io/).

I build conversational AI, from the Python services that retrieve a fact to the dashboard where a person approves a reply. I’m open to **AI systems and backend engineering roles at startups**.

### Experience

| Company and role | Dates | What I shipped |
| --- | --- | --- |
| [**NovaChatAI**](https://dhrumilrana25.github.io/#novachatai) · Founding Engineer | Apr 2026 – Present | Built conversation memory, an MCP server and message delivery workers. Restored processing for **9,000+ stalled jobs**. |
| [**Databricks**](https://dhrumilrana25.github.io/#databricks) · Software Engineer | Jan 2026 – Mar 2026 | Built FastAPI services for governed datasets, optimized PySpark pipelines on Delta Lake and managed three model versions with MLflow and Unity Catalog. |
| [**Accenture**](https://dhrumilrana25.github.io/#accenture) · Software Engineer | Apr 2022 – Nov 2024 | Automated routing for **6,000 tickets a month** with Spring Boot and Kafka. Cut misrouting by **20%** across two teams. Improved Recall@5 by **15%** on 500 queries with hybrid search in OpenSearch. |

### Inside NovaChatAI

I indexed event timestamps to take a PostgreSQL monitoring query from **97 seconds to 123 milliseconds**. That compares one baseline run with the mean of three subsequent runs. Moving blocking work into background jobs also saved **2–3 seconds** on affected dashboard actions.

[See the measurements](https://dhrumilrana25.github.io/#results) · [Try the three interactive examples](https://dhrumilrana25.github.io/#work)

| System | Engineering decisions | Stack |
| --- | --- | --- |
| [**Conversation memory**](https://dhrumilrana25.github.io/#memory) | Find relevant facts, check the original messages and honor corrections and requests to forget. Keep each person’s memories separate. | Python, embeddings, Pinecone, PostgreSQL |
| [**MCP server**](https://dhrumilrana25.github.io/#mcp) | Give AI clients access to conversations and analytics through the Model Context Protocol. Check account permissions and require human approval before sending. | Python MCP SDK, OAuth, FastAPI |
| [**Message delivery**](https://dhrumilrana25.github.io/#delivery) | Schedule background work, preserve message order and check for delivery receipts before retrying a job. | Redis, PostgreSQL, Railway |

I also build the dashboards teams use to review conversations, manage automations and track payments with **Next.js, TypeScript, React and Tailwind CSS**.

## Selected projects

| Project | What I tested |
| --- | --- |
| [**Agentic Cleanse**](https://github.com/dhrumilrana25/Agentic-Cleanse) | Describe a CSV cleanup, inspect the pandas steps and approve a validated plan. [Try it on four sample orders](https://dhrumil-cleanse.streamlit.app/). |
| [**Aegis Federate**](https://github.com/dhrumilrana25/Aegis-Federate) | Can two clients train one model without pooling their records? A Flower simulation combines tabular data and time series. |
| [**Social link prediction**](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine) | Can random walks help score connections in a sparse graph? The classifier reached **0.8872 ROC AUC** on 3,465 test pairs. [Paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf) |
| [**IoT malware detection**](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics) | How much signal survives with just two features? A decision tree reached **95.38% accuracy** on a balanced split of one network capture. |

I also keep [five machine learning projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) and [seven Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial) for anyone learning by building.

**M.S. in Data Science** · University of Texas at Arlington · Jan 2025 – Jul 2026

[View my résumé](https://dhrumilrana25.github.io/Dhrumil_Resume.pdf?v=20261223) · [dhrumilrana25@gmail.com](mailto:dhrumilrana25@gmail.com)
