## Tianlun Pan

I build AI agents and study how they make decisions. [Personal website](https://pixelpapillon.github.io/)

### Selected projects

- [**Psycho**](https://github.com/pixelpapillon/psycho) — A student support chatbot with LangGraph agents, selective retrieval and streaming replies. [Agent runtime](https://github.com/pixelpapillon/psycho/blob/main/app/agents/langgraph_runtime.py) · [Privacy tests](https://github.com/pixelpapillon/psycho/blob/main/tests/test_privacy_and_assessment.py)
- [**TIA-ESC**](https://github.com/pixelpapillon/TIA-ESC) — **1,984 dialogue pairs** for studying when to offer support. PRIM gained **8.58 Macro-F1 points** over Direct-QLoRA on Qwen3-8B. [Dataset](https://github.com/pixelpapillon/TIA-ESC/tree/main/datasets/tia-esc)
- [**Gemma 4 Code Verifier**](https://github.com/pixelpapillon/gemma4-code-verifier) — Using ten layers of Gemma 4 E2B cut median latency from **1,974 to 196 ms** on 120 CodeContests dev problems. Correct selections fell from 94 to 90. [Benchmark](https://github.com/pixelpapillon/gemma4-code-verifier/blob/main/results/figure-1.png)
- [**Odoo 18**](https://github.com/pixelpapillon/odoo-portfolio) — A stock allocation workbench that filled **5,756 of 10,000 orders** in full in a benchmark, compared with 3,342 using FIFO. [Screenshot](https://github.com/pixelpapillon/odoo-portfolio/blob/main/screenshots/allocation-comparison.png) · [Algorithm](https://github.com/pixelpapillon/odoo-portfolio/blob/main/docs/stock-analysis.md)

### Open source

- [OpenHands](https://github.com/OpenHands/software-agent-sdk/pull/7376) — Prevented repeated context condensation when only the summary remained.
- [Delta Lake](https://github.com/delta-io/delta-rs/pull/5259) — Fixed recovery after a lost commit response at table version zero.
- [chDB](https://github.com/chdb-io/chdb/pull/815) — Preserved categorical group keys when reading Parquet files.
