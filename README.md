## Tianlun Pan

I build AI agents and study how they make decisions. [Personal website](https://pixelpapillon.github.io/)

### Selected projects

- [**Psycho**](https://github.com/pixelpapillon/psycho) — A student support chatbot with LangGraph agents, selective retrieval and streaming replies. [Agent runtime](https://github.com/pixelpapillon/psycho/blob/main/app/agents/langgraph_runtime.py) · [Privacy tests](https://github.com/pixelpapillon/psycho/blob/main/tests/test_privacy_and_assessment.py)
- [**TIA-ESC**](https://github.com/pixelpapillon/TIA-ESC) — **1,984 dialogue pairs** for studying when to offer support. PRIM gained **8.58 Macro-F1 points** over Direct-QLoRA on Qwen3-8B. [Dataset](https://github.com/pixelpapillon/TIA-ESC/tree/main/datasets/tia-esc)
- [**Gemma 4 Code Verifier**](https://github.com/pixelpapillon/gemma4-code-verifier) — Using ten layers of Gemma 4 E2B cut median latency from **1,974 to 196 ms** on 120 CodeContests dev problems. Correct selections fell from 94 to 90. [Benchmark](https://github.com/pixelpapillon/gemma4-code-verifier/blob/main/results/figure-1.png)
### Open source contributions

- **delta-rs** · [#5259](https://github.com/delta-io/delta-rs/pull/5259) — Fixed a retry that could create a second commit when the first write succeeded but its response was lost.
- **chDB** · [#815](https://github.com/chdb-io/chdb/pull/815) — Preserved category order and index type when grouping Parquet data by a categorical column.
- **OpenHands** · [#7376](https://github.com/OpenHands/software-agent-sdk/pull/7376) — Stopped the agent from repeatedly compressing the same conversation summary under a tight token budget.
- **hcom** · [#205](https://github.com/aannoo/hcom/pull/205) — Made `hcom list --stopped --json` return JSON even for empty results.
- **Sage** · [#401](https://github.com/ZHangZHengEric/Sage/pull/401) — Removed duplicate test cases from the desktop report when it reuses an earlier evaluation.
