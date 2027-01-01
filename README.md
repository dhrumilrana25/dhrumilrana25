[![Dhrumil Rana, AI Founding Engineer at NovaChatAI. I built the platform from scratch and run it in production.](profile.png)](https://dhrumilrana25.github.io/)

[**Portfolio**](https://dhrumilrana25.github.io/)  ·  [**3D demo**](https://dhrumilrana25.github.io/reply.html)  ·  [**Résumé**](https://dhrumilrana25.github.io/Dhrumil_Rana_Resume.pdf)  ·  [**LinkedIn**](https://www.linkedin.com/in/dhrumil-rana-265316232/)  ·  [**Contact**](mailto:dhrumilrana25@gmail.com)

I’m the **AI Founding Engineer at NovaChatAI**. I built our messaging platform for creators from scratch and lead engineering. We grew from zero to a **$1M+ annualized revenue run rate**. I own the architecture from the first incoming message to the delivery receipt, including the dashboard people use to review replies.

## [Inside an AI reply ↗](https://dhrumilrana25.github.io/reply.html)

A customer says “Call me Ari.” The database saves the new name, but the next reply still says “Hi, Sam.” What went wrong?

I built a [3D experiment](https://dhrumilrana25.github.io/reply.html#memory/300) to show how a correct update can arrive too late. Turn the orange dial, try the three keys, or change the timing beside the model. The examples use fictional messages.

| Try a failure | What to look for | Read the code |
| --- | --- | --- |
| [Move the reply deadline](https://dhrumilrana25.github.io/reply.html#memory/300) | At 30 seconds only one design knows about Ari. | [Timing model](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/experiment.js) |
| [Undo a reviewed edit](https://dhrumilrana25.github.io/reply.html#approval/1) | Undoing a change restores the words. The previous approval stays invalid. | [Revision tests](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/tests/experiment.test.js) |
| [Delay the receipt](https://dhrumilrana25.github.io/reply.html#delivery/65) | A message may already be in the inbox when a worker times out. | [Delivery workflow](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/workflow.js) |

I recovered **9,000+ stalled jobs** and added receipt checks before retries. [Walk through a recovery](https://dhrumilrana25.github.io/lab.html#delivery) or [compare two retrieval strategies](https://dhrumilrana25.github.io/lab.html#replay) with 7,020 synthetic records.

## Two decisions I measured in production

- **[Which conversation goes first?](https://dhrumilrana25.github.io/#timing)** I prioritized active conversations and changed how workers retrieve history. Median memory processing fell from **534 to 10.7 seconds**. Across the same 388 conversations on consecutive days, the share of updates that missed the next reply fell from **56.5% to 3.5%**.
- **[What can the model reuse?](https://dhrumilrana25.github.io/#caching)** I moved stable instructions ahead of changing context. Across 393 lookups, cached input rose from **24.75% to 86.74%**. Adjusting for input size, estimated cost per follow-up lookup fell **70.3%**.

## [Five decisions you can test](https://dhrumilrana25.github.io/#projects)

| Project | Try it | Evidence |
| --- | --- | --- |
| [**Agentic Cleanse**](https://dhrumilrana25.github.io/cleanse.html) | Approve a cleanup, then change the request. A missing order quantity stays blank. | [Workflow tests](https://github.com/dhrumilrana25/Agentic-Cleanse/blob/main/test_cleaning.py) · [Streamlit](https://dhrumil-cleanse.streamlit.app/) |
| [**Social link prediction**](https://dhrumilrana25.github.io/graph.html) | Compare two pairs with zero shared neighbors. The classifier scored 0.8872 ROC AUC on 3,465 test pairs. | [Notebook](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine/blob/main/twitter_optimised.ipynb) · [Paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf) |
| [**Lusor for Android**](https://dhrumilrana25.github.io/lusor.html) | The response to a tap goes missing. How do you know if the second 2 landed? | [Merged PR #116](https://github.com/lusor-ai/lusor/pull/116) |
| [**Aegis Federate**](https://dhrumilrana25.github.io/aegis.html) | Give one client more examples. Watch a shared model parameter move toward that client’s value. | [Client](https://github.com/dhrumilrana25/Aegis-Federate/blob/main/edge_nodes/client.py) · [Server](https://github.com/dhrumilrana25/Aegis-Federate/blob/main/secure_aggregator/server.py) |
| [**IoT traffic analysis**](https://dhrumilrana25.github.io/traffic.html) | The smaller tree caught 180 more malicious connections and raised 31 more false alarms on one test split. | [Confusion matrices](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics/blob/main/Project1.ipynb) |

## Before NovaChatAI

At **Databricks** I built APIs and incremental data pipelines. At **Accenture** I worked on search and ticket routing. I earned my M.S. in Data Science at the University of Texas at Arlington.

Based in **Arlington, Texas**. Open to applied AI and backend engineering roles, including relocation. [Get in touch](mailto:dhrumilrana25@gmail.com).

[More ML projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) · [Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial)
