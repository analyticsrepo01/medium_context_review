# Paper Review: Letting Models Manage Their Own Context — Where We Stand (NVIDIA, arXiv:2611.34147v1)

> **A detailed, visual practitioner’s guide and breakdown of NVIDIA’s November 2026 study on model-driven context management in NOOA—covering tight-budget accuracy gains, wildly divergent model personalities, "Context Anxiety," and Suffix KV Cache Reuse in SGLang.**

This repository hosts the **Medium-ready illustrated paper review ([`index.html`](index.html))**, featuring **8 custom high-resolution editorial diagrams and quantitative charts** grounded directly in the empirical results of [arXiv:2611.34147v1](https://arxiv.org/html/2611.34147v1).

![Harness-Driven vs Model-Driven Context Control](assets/images/visual_01_harness_vs_model_hook.png)

---

## Key Highlights Reviewed

* **Nearly 3× Tight-Budget Accuracy Gain:** On OfficeQA Pro v2 at a 32K context budget, **GPT-6.1 Sol** jumps from **21% → 56%** using NOOA’s reversible `collapse()` + tag-archive context API, while **Kimi K3** beats the harness baseline (**43% vs. 41%**) with **41% fewer cumulative input tokens (36M vs. 62M)**.
* **Wild Behavioral Divergence Across Models:** Given identical tools and prompts, adoption spans **53% (DeepSeek V4 Pro)**, **45% (Kimi K3)**, and **42% (GPT-6.1 Sol)** down to just **4% (Claude Opus 5.5)**—which instead wraps up and returns an answer in **88%** of first-warning episodes at 64K!
* **The "Context Anxiety" Discovery:** Removing the "wait until 85%" timing instruction causes premature panic compaction (Kimi drops **84% → 29%** at 128K; DeepSeek **83% → 40%** at 256K; Opus **16%** at 128K), costing **~8 accuracy points** at large budgets.
* **The Hidden KV Cache Trap & Suffix Cache Reuse Fix:** Mid-prompt edits invalidate unchanged suffixes under standard prefix caching. Pairing NOOA with **Suffix KV Cache Reuse** in **SGLang** (`Qwen3.6-27B`, 32K) cuts prefill compute by **up to 15.1% per request** on document-heavy tasks with **zero measurable accuracy loss**.

![Tight-Budget Accuracy & API Adoption](assets/charts/chart_01_tight_budget_breakthrough.png)

![Context Anxiety & Suffix KV Reuse Savings](assets/charts/chart_03_anxiety_and_kv_reuse.png)

---

## 1-Click Import into Medium (via GitHub Pages)

1. Push this folder to a GitHub repository and enable **Settings → Pages** (`Deploy from a branch` → `main` → `/ (root)`).
2. Wait ~60 seconds for your GitHub Pages URL to go live.
3. Paste the live GitHub Pages URL into **[https://medium.com/p/import](https://medium.com/p/import)** — Medium imports the full article, code block, callout cards, and all **8 high-resolution visuals + captions** automatically.

![The New Co-Design Frontier for Autonomous Agents](assets/images/visual_05_codesign_frontier_verdict.png)
