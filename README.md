[![Dhrumil Rana · AI Founding Engineer at NovaChatAI](cover.svg)](https://dhrumilrana25.github.io/)

**[Portfolio](https://dhrumilrana25.github.io/) &nbsp; / &nbsp; [Résumé](https://dhrumilrana25.github.io/Dhrumil_Rana_Resume.pdf) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/dhrumil-rana-265316232/) &nbsp; / &nbsp; [Email](mailto:dhrumilrana25@gmail.com)**

## I build memory and review tools for AI agents.

I’m Dhrumil, **AI Founding Engineer at NovaChatAI**. I build the Python workers that update conversation memory, the MCP server that checks permissions and the Next.js dashboard where people approve replies. I previously worked at **Databricks** and **Accenture**. I’m based in Arlington, Texas, and open to AI and backend roles.

### A memory update can succeed and still be too late

If a customer says “Call me Ari” and the very next reply says “Hi, Sam,” a successful database write tells only half the story. I started measuring whether the update finished **before the next reply**.

I prioritized active conversations and filtered out stale records before fetching their source messages. Median processing time fell from **8m 54s to 10.7s**. Across the same 388 conversations on consecutive days, late updates fell from **56.5% to 3.5%**. [See the counts and how I measured them](https://dhrumilrana25.github.io/#timing).

[**Run the retrieval demo →**](https://dhrumilrana25.github.io/#replay) &nbsp; [Read the code](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/retrieval.js) &nbsp; [Check the tests](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/tests/retrieval.test.js)

Try **Forget name** with 25,000 fictional records. Both approaches scan the history. Filtering first checks just 128 source messages, returns the same ordered preferences and leaves both names out of the greeting.

### Three engineering decisions you can test

| Try it | What to watch for |
| --- | --- |
| [Edit an approved reply](https://dhrumilrana25.github.io/#mcp) | Even if you undo the edit, the new revision needs fresh approval. |
| [Delay a receipt](https://dhrumilrana25.github.io/#delivery) | A timeout leaves the send unresolved. The worker waits for evidence before retrying. |
| [Compare two prompts](https://dhrumilrana25.github.io/#quality) | A cheaper prompt left an old city eligible for recall. I stopped that change in staging. |

### Selected work

| Project | What I built |
| --- | --- |
| [**Agentic Cleanse**](https://github.com/dhrumilrana25/Agentic-Cleanse) | A plain English request becomes a reviewable pandas plan. Change the input file and approval expires. [Try the demo](https://dhrumil-cleanse.streamlit.app/). |
| [**Social link prediction**](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine) | A graph classifier that reached **0.8872 ROC AUC** on 3,465 test pairs. [Read the paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf). |
| [**Aegis Federate**](https://github.com/dhrumilrana25/Aegis-Federate) | Two clients train a shared model with Flower and PyTorch while keeping their records local. |
| [**Lusor contribution**](https://github.com/lusor-ai/lusor/pull/116) | Tested how an Android agent recovers from an uncertain tap. [Try both outcomes](https://dhrumilrana25.github.io/#lusor). |

### Experience

- **[NovaChatAI](https://dhrumilrana25.github.io/#novachatai)** · AI Founding Engineer · Apr 2026 to present. Recovered [9,000+ stalled jobs](https://dhrumilrana25.github.io/#queue) and reduced estimated cost per follow-up lookup by [70.3%](https://dhrumilrana25.github.io/#caching) after adjusting for input size.
- **[Databricks](https://dhrumilrana25.github.io/#databricks)** · Software Engineer · Jan to Mar 2026. Built FastAPI endpoints, incremental PySpark pipelines and model releases with MLflow.
- **[Accenture](https://dhrumilrana25.github.io/#accenture)** · Software Engineer · Apr 2022 to Nov 2024. Automated routing for 6,000 tickets a month with Java, Spring Boot and Kafka. Misrouting fell 20% across two teams.

**M.S. in Data Science** · University of Texas at Arlington · Jul 2026

[More machine learning projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) · [Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial) · [IoT analysis](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics)
