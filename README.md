[![Dhrumil Rana · Founding Engineer at NovaChatAI](cover.svg)](https://dhrumilrana25.github.io/)

**[Portfolio](https://dhrumilrana25.github.io/) &nbsp; / &nbsp; [Résumé](https://dhrumilrana25.github.io/Dhrumil_Rana_Resume.pdf) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/dhrumil-rana-265316232/) &nbsp; / &nbsp; [Email](mailto:dhrumilrana25@gmail.com)**

## I’m Dhrumil, Founding Engineer at NovaChatAI.

I build the software behind customer conversations, from Python workers that update memory to the Next.js dashboard where a team reviews a reply. Previously at **Databricks** and **Accenture**. I’m open to founding engineer, applied AI and backend roles.

### A correct answer can still arrive too late

If someone says “I go by Ari now” and the next reply calls them Sam, saving the correction five minutes later doesn’t help. I started measuring how often a memory update finished before the next reply.

I prioritized active conversations, kept updates in order and narrowed long history searches before checking source messages. Median processing time went from **8m 54s to 10.7s**. Across the same 388 conversations on consecutive days, the share of updates that missed the next reply fell from **56.5% to 3.5%**.

[See the measurements](https://dhrumilrana25.github.io/#timing) · [Correct a name in the simulator](https://dhrumilrana25.github.io/#memory) · [Try editing an approved MCP draft](https://dhrumilrana25.github.io/#mcp)

### What else I measured at NovaChatAI

| Question | What I did and what changed |
| --- | --- |
| [Can the model reuse more context?](https://dhrumilrana25.github.io/#caching) | I put stable profile data before changing history. Across 393 follow-up lookups, the cached share of input rose from **24.75% to 86.74%**. Estimated cost per lookup fell **70.3%** after adjusting for input size. |
| [Who bought again?](https://dhrumilrana25.github.io/#sales) | I matched payments to messages in a four-week cohort. **209 of 446 buyers** bought again within 24 hours. Those 458 purchases totaled **$9,243 in gross repeat sales** across AI and human conversations. |
| [Can we do less work per reply?](https://dhrumilrana25.github.io/#compute) | I cut median CPU time for preparing 128 memory candidates from **10.92 ms to 0.55 ms** in a local benchmark. All 328 test inputs kept the same selection, order and cutoff. |
| [When should a worker retry?](https://dhrumilrana25.github.io/#delivery) | I recovered **9,000+ stalled jobs** and built receipt checks for uncertain sends. If a provider already accepted a message, a retry could send a duplicate. |

**One change I stopped.** A compact prompt looked 11.4% cheaper in staging. In a correction test it left a customer’s old city eligible for recall. I kept the original format. [Walk through the decision](https://dhrumilrana25.github.io/#quality).

### Code you can try

| Project | What to look for |
| --- | --- |
| [**Lusor · PR #116**](https://github.com/lusor-ai/lusor/pull/116) | I tested how an Android agent recovers from an uncertain tap on a real phone. Both `12+2` and `12+22` end in 2. The agent checks the entire expression before retrying. [Simulate both outcomes](https://dhrumilrana25.github.io/#lusor). |
| [**Agentic Cleanse**](https://github.com/dhrumilrana25/Agentic-Cleanse) | Describe a CSV cleanup, inspect the pandas steps and approve a validated plan. [Try it on four sample orders](https://dhrumil-cleanse.streamlit.app/). |
| [**Aegis Federate**](https://github.com/dhrumilrana25/Aegis-Federate) | Two clients train a shared model with Flower and PyTorch while keeping their records local. |
| [**Social link prediction**](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine) | A graph classifier reached **0.8872 ROC AUC** on 3,465 test pairs. [Read the paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf). |
| [**IoT malware detection**](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics) | A decision tree reached **95.38% accuracy** using two features on a balanced split of one network capture. |

### Experience

- [**NovaChatAI**](https://dhrumilrana25.github.io/#novachatai) · Founding Engineer · Apr 2026 – Present. Conversation memory, MCP, delivery and purchase analytics with FastAPI, PostgreSQL, Redis and Next.js.
- [**Databricks**](https://dhrumilrana25.github.io/#databricks) · Software Engineer · Jan 2026 – Mar 2026. Built governed APIs, incremental PySpark pipelines and model releases with MLflow.
- [**Accenture**](https://dhrumilrana25.github.io/#accenture) · Software Engineer · Apr 2022 – Nov 2024. Automated routing for 6,000 monthly tickets with Spring Boot and Kafka. Cut misrouting by 20% across two teams.

**M.S. in Data Science** · University of Texas at Arlington · Jan 2025 – Jul 2026

[More machine learning projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) · [Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial) · [Get in touch](mailto:dhrumilrana25@gmail.com)
