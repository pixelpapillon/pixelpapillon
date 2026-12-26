[![Tianlun Pan · @pixelpapillon · AI agents, model evaluation and data systems](banner.png)](https://pixelpapillon.github.io/)

I build AI agents and study how they make decisions. When should a dialogue agent offer support? How can a code verifier choose a solution with only four test runs?

[Personal website](https://pixelpapillon.github.io/) · [Open source contributions](https://github.com/pulls?q=is%3Apr+author%3Apixelpapillon+is%3Amerged)

## Selected projects

| Project | What I built |
| --- | --- |
| [**Psycho**](https://github.com/pixelpapillon/psycho) | A student support chatbot that routes conversations to different agents. It retrieves knowledge for consultation and risk cases, and streams replies through FastAPI. [Agent runtime](https://github.com/pixelpapillon/psycho/blob/main/app/agents/langgraph_runtime.py) · [Privacy tests](https://github.com/pixelpapillon/psycho/blob/main/tests/test_privacy_and_assessment.py) |
| [**TIA-ESC**](https://github.com/pixelpapillon/TIA-ESC) | A dataset of **1,984 dialogue pairs** that hold the reply fixed and vary its timing. On Qwen3-8B, the PRIM model improved pair Macro-F1 by **8.58 points** over Direct-QLoRA. [Dataset](https://github.com/pixelpapillon/TIA-ESC/tree/main/datasets/tia-esc) |
| [**Gemma 4 Code Verifier**](https://github.com/pixelpapillon/gemma4-code-verifier) | A verifier that scores candidates with the first ten text layers of Gemma 4 E2B. On 120 CodeContests development problems, median latency fell from **1,974 to 196 ms** compared with the full model. Correct selections went from 94 to 90. [Benchmark](https://github.com/pixelpapillon/gemma4-code-verifier/blob/main/results/figure-1.png) |
| [**Odoo 18**](https://github.com/pixelpapillon/odoo-portfolio) | A stock allocation workbench that explains which orders can be filled in full. In a 10,000-order benchmark, it filled **5,756 orders** versus 3,342 with FIFO. [Screenshot](https://github.com/pixelpapillon/odoo-portfolio/blob/main/screenshots/allocation-comparison.png) · [Algorithm](https://github.com/pixelpapillon/odoo-portfolio/blob/main/docs/stock-analysis.md) |

## Open source

- [**OpenHands**](https://github.com/OpenHands/software-agent-sdk/pull/7376) — Prevented repeated context condensation when only the summary remained.
- [**Delta Lake**](https://github.com/delta-io/delta-rs/pull/5259) — Fixed recovery after a lost commit response at table version zero.
- [**chDB**](https://github.com/chdb-io/chdb/pull/815) — Preserved categorical group keys when reading Parquet files.
