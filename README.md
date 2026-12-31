[![Dhrumil Rana, AI Founding Engineer at NovaChatAI. I built the platform from scratch and run it in production.](profile.png)](https://dhrumilrana25.github.io/)

[**Portfolio**](https://dhrumilrana25.github.io/)  ·  [**Résumé**](https://dhrumilrana25.github.io/Dhrumil_Rana_Resume.pdf)  ·  [**LinkedIn**](https://www.linkedin.com/in/dhrumil-rana-265316232/)  ·  [**Contact**](mailto:dhrumilrana25@gmail.com)

I’m the **AI Founding Engineer at NovaChatAI**. I built the platform from scratch and lead engineering. We grew from zero to a **$1M+ annualized revenue run rate**. I own the architecture from the first incoming message to the delivery receipt, including the dashboard people use to review replies.

## What happens between “send” and “sent”?

A worker times out. The message may already be in the customer’s inbox. Would you retry?

I recovered **9,000+ stalled jobs** and added receipt checks before retries. A timeout alone can’t tell you whether a message arrived. In the [delivery demo](https://dhrumilrana25.github.io/#delivery), try delaying the receipt, then confirm delivery and watch the send count.

I built a [**systems lab**](https://dhrumilrana25.github.io/lab.html) so you can try these decisions yourself. The data is fictional and the examples run in your browser.

| Try a failure | What to look for | Read the code |
| --- | --- | --- |
| [Remove a source](https://dhrumilrana25.github.io/#replay) | Does an old name come back? Compare two retrieval strategies on 7,020 synthetic records. | [Retrieval tests](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/tests/retrieval.test.js) |
| [Edit an approved reply](https://dhrumilrana25.github.io/#mcp) | The prior approval belongs to an earlier revision, even if you undo the edit. | [State transitions](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/workflow.js) |
| [Delay a receipt](https://dhrumilrana25.github.io/#delivery) | See how new evidence resolves the uncertain send without a duplicate. | [Delivery tests](https://github.com/dhrumilrana25/dhrumilrana25.github.io/blob/main/tests/workflow.test.js) |

## Two decisions I measured in production

- **[Which conversation goes first?](https://dhrumilrana25.github.io/#timing)** I prioritized active conversations and changed how workers retrieve history. Median memory processing fell from **534 to 10.7 seconds**. Across the same 388 conversations on consecutive days, the share of updates that missed the next reply fell from **56.5% to 3.5%**.
- **[What can the model reuse?](https://dhrumilrana25.github.io/#caching)** I moved stable instructions ahead of changing context. Across 393 lookups, cached input rose from **24.75% to 86.74%**. Adjusting for input size, estimated cost per follow-up lookup fell **70.3%**.

## Selected public work

- **[Agentic Cleanse](https://github.com/dhrumilrana25/Agentic-Cleanse)** · Describe a CSV cleanup in plain English. Inspect what will change before approving the pandas operations. [Try it](https://dhrumil-cleanse.streamlit.app/).
- **[Social link prediction](https://github.com/dhrumilrana25/Twitter-Scale-Link-Prediction-Engine)** · Tested graph embeddings on 3,465 pairs and measured 0.8872 ROC AUC. [Read the paper](https://dhrumilrana25.github.io/Link_Prediction_Embeddings.pdf).
- **[Aegis Federate](https://github.com/dhrumilrana25/Aegis-Federate)** · Two clients train a shared PyTorch model while keeping their examples local.
- **[Lusor AI contribution](https://github.com/lusor-ai/lusor/pull/116)** · When should an Android agent repeat a tap? [Test both outcomes](https://dhrumilrana25.github.io/#lusor).

## Before NovaChatAI

At **Databricks** I built APIs and incremental data pipelines. At **Accenture** I worked on search and ticket routing. I earned my M.S. in Data Science at the University of Texas at Arlington.

Based in **Arlington, Texas**. Open to applied AI and backend engineering roles, including relocation. [Get in touch](mailto:dhrumilrana25@gmail.com).

[More ML projects](https://github.com/dhrumilrana25/Machine-Learning-Projects) · [Python notebooks](https://github.com/dhrumilrana25/Python-Libraries-Tutorial) · [IoT analysis](https://github.com/dhrumilrana25/IoT-Malware-Detection-Network-Analytics)
