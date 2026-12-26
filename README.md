# Tianlun Pan

*When does the same sentence become the right thing to say?*

I’m Tianlun. I build AI agents and study how they make decisions. I like working at the point where a question about language becomes an experiment I can run in Python.

**I’m looking for software engineering internships and research opportunities.** I’d love to work with a team exploring AI agents, dialogue systems, or model evaluation.

[Email me](mailto:mistletoepray@gmail.com) · [Personal website](https://pixelpapillon.github.io/)

## A question of timing

A few words of advice can land too early. Give someone another turn to speak, and the very same words might help.

In [**TIA-ESC**](https://github.com/pixelpapillon/TIA-ESC), I study that change across **1,984 pairs** of dialogue contexts. Each pair places the same reply at two points in one conversation. On Qwen3-8B, the PRIM model gained **8.58 points in pair Macro-F1** over Direct-QLoRA. [Explore the data](https://github.com/pixelpapillon/TIA-ESC/tree/main/datasets/tia-esc)

## From questions to code

- [**Psycho**](https://github.com/pixelpapillon/psycho) — I built a student support chatbot with Python, FastAPI and LangGraph. It searches a knowledge base for guidance or risk assessment and skips retrieval during casual conversation. [Agent runtime](https://github.com/pixelpapillon/psycho/blob/main/app/agents/langgraph_runtime.py) · [Privacy tests](https://github.com/pixelpapillon/psycho/blob/main/tests/test_privacy_and_assessment.py)
- [**Gemma 4 Code Verifier**](https://github.com/pixelpapillon/gemma4-code-verifier) — If I can run only four checks, which candidate programs should I test? Using the first ten layers of Gemma 4 E2B cut median latency from **1,974 to 196 ms** on 120 CodeContests development problems. It selected 90 correct solutions, compared with 94 for the full model. [Benchmark](https://github.com/pixelpapillon/gemma4-code-verifier/blob/main/results/figure-1.png)

## Open source

I like to trace a bug back to the smallest example that still breaks. These five fixes have been merged upstream.

- **OpenHands** · [#7376](https://github.com/OpenHands/software-agent-sdk/pull/7376) — Stopped an agent from repeatedly compressing the same summary.
- **delta-rs** · [#5259](https://github.com/delta-io/delta-rs/pull/5259) — Prevented a duplicate commit when the first write succeeded but its response was lost.
- **chDB** · [#815](https://github.com/chdb-io/chdb/pull/815) — Preserved category order and index type when grouping Parquet data.
- **hcom** · [#205](https://github.com/aannoo/hcom/pull/205) — Made the CLI return valid JSON even when the list of stopped agents is empty.
- **Sage** · [#401](https://github.com/ZHangZHengEric/Sage/pull/401) — Removed duplicate test cases from the desktop report when it reuses an earlier evaluation.
