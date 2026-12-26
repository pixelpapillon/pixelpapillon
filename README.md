# Tianlun Pan

I’m an undergraduate at **Xi’an Jiaotong-Liverpool University (XJTLU)**. My current research is in **video anomaly detection (VAD)**. I’m interested in what makes an event stand out and how we can tell whether a model noticed it for the right reason.

I’m also learning **AI infrastructure**, especially how models are served. If you work in this area, I’d love to hear what you’re building and trade notes.

**I’m looking for internships and research opportunities.** I’m particularly interested in AI agents and backend engineering, and I’m open to other engineering roles and research collaborations.

[Email me](mailto:mistletoepray@gmail.com) · [Personal website](https://pixelpapillon.github.io/)

## Publication

**VividTalker: A Modular Framework for Expressive 3D Talking Avatars with Controllable Gaze and Blink**<br>
ICASSP 2026 · Fourth author · [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11464801)

## Selected projects

- [**TIA-ESC**](https://github.com/pixelpapillon/TIA-ESC) — The same words can land differently a few turns later. I built a dataset of **1,984 dialogue pairs** to study when a supportive response becomes appropriate. On Qwen3-8B, PRIM gained **8.58 points in pair Macro-F1** over Direct-QLoRA. [Dataset](https://github.com/pixelpapillon/TIA-ESC/tree/main/datasets/tia-esc)
- [**Psycho**](https://github.com/pixelpapillon/psycho) — I built a student support chatbot with Python, FastAPI and LangGraph. It searches a knowledge base for guidance or risk assessment and skips retrieval during casual conversation. [Agent runtime](https://github.com/pixelpapillon/psycho/blob/main/app/agents/langgraph_runtime.py) · [Privacy tests](https://github.com/pixelpapillon/psycho/blob/main/tests/test_privacy_and_assessment.py)
- [**Gemma 4 Code Verifier**](https://github.com/pixelpapillon/gemma4-code-verifier) — If I can run only four checks, which candidate programs should I test? Using the first ten layers of Gemma 4 E2B cut median latency from **1,974 to 196 ms** on 120 CodeContests development problems. It selected 90 correct solutions, compared with 94 for the full model. [Benchmark](https://github.com/pixelpapillon/gemma4-code-verifier/blob/main/results/figure-1.png)

## Open source

I like to trace a bug back to the smallest example that still breaks. These five fixes have been merged upstream.

- **OpenHands** · [#7376](https://github.com/OpenHands/software-agent-sdk/pull/7376) — Stopped an agent from repeatedly compressing the same summary.
- **delta-rs** · [#5259](https://github.com/delta-io/delta-rs/pull/5259) — Prevented a duplicate commit when the first write succeeded but its response was lost.
- **chDB** · [#815](https://github.com/chdb-io/chdb/pull/815) — Preserved category order and index type when grouping Parquet data.
- **hcom** · [#205](https://github.com/aannoo/hcom/pull/205) — Made the CLI return valid JSON even when the list of stopped agents is empty.
- **Sage** · [#401](https://github.com/ZHangZHengEric/Sage/pull/401) — Removed duplicate test cases from the desktop report when it reuses an earlier evaluation.

---

> “You better believe I’m trying.”<br>
> — Adele, [*I Drink Wine*](https://www.elle.com/culture/music/a38247339/adele-i-drink-wine-lyrics/)
