[![Dhrumil Rana · Founding Engineer at NovaChatAI](cover.svg)](https://dhrumilrana25.github.io/)

**[Portfolio](https://dhrumilrana25.github.io/) &nbsp; / &nbsp; [Résumé](https://dhrumilrana25.github.io/Dhrumil_Resume.pdf) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/dhrumil-rana-265316232/) &nbsp; / &nbsp; [Email](mailto:dhrumilrana25@gmail.com)**

## I’m Dhrumil, Founding Engineer at [NovaChatAI](https://www.novachat.io/).

I build the systems behind conversational AI. If someone corrects a detail, the next reply should reflect it. If a worker loses its connection mid-send, a retry should never send the same message twice.

### Production results

- **97 seconds → 123 milliseconds** on a PostgreSQL monitoring query after I indexed event timestamps. One baseline compared with the mean of three follow-up runs.
- **9,000+ queued jobs recovered** after I traced stalled replies across the scheduler, workers and database.
- **2–3 seconds saved** on affected dashboard actions by moving blocking work into background jobs.

[See the measurements and sample sizes →](https://dhrumilrana25.github.io/#results)

### What I built

| System | Engineering decisions | Stack |
| --- | --- | --- |
| [**Conversation memory**](https://dhrumilrana25.github.io/#memory) | Find relevant facts, check the original messages and honor corrections and requests to forget. Keep each person’s memories separate. | Python, embeddings, Pinecone, PostgreSQL |
| [**MCP server**](https://dhrumilrana25.github.io/#mcp) | Give AI clients access to conversations and analytics through the Model Context Protocol. Check account permissions and require human approval before sending. | Python MCP SDK, OAuth, FastAPI |
| [**Message delivery**](https://dhrumilrana25.github.io/#delivery) | Schedule background work, preserve message order and check for delivery receipts before retrying a job. | Redis, PostgreSQL, Railway |

I also build the dashboards teams use to review conversations, manage automations and track payments with **Next.js, TypeScript, React and Tailwind CSS**.

[**Explore the interactive models →**](https://dhrumilrana25.github.io/#work) &nbsp; [Full stack →](https://dhrumilrana25.github.io/#stack)

## Selected projects

| Project | Question I explored |
| --- | --- |
| [**Agentic Cleanse**](https://github.com/dhrumilrana25/Agentic-Cleanse) | Describe a CSV cleanup, inspect the pandas steps and approve a validated plan. [Try it on four sample orders](https://dhrumil-cleanse.streamlit.app/). |
| [**Aegis Federate**](https://github.com/dhrumilrana25/Aegis-Federate) | Can two clients train one model without pooling their records? A Flower simulation combines tabular data and time series. |
| [**Social link prediction**](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine) | Can random walks help score connections in a sparse graph? The classifier reached **0.8872 ROC AUC** on 3,465 test pairs. [Paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf) |
| [**IoT malware detection**](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics) | How much signal survives with just two features? A decision tree reached **95.38% accuracy** on a balanced split of one network capture. |

I also keep [five machine learning projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) and [seven Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial) for anyone learning by building.

## Background

Before NovaChatAI, I built Python and PostgreSQL features at **Odoo** and automated data processing at **Silent Infotech**. I earned my **M.S. in Data Science** at the University of Texas at Arlington in 2026.

**Open to AI systems, backend and machine learning roles.** [Get in touch →](mailto:dhrumilrana25@gmail.com)
