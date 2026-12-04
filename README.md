# Dynamic LLM Benchmark & Refinement Engine (v8.0)

An automated cross-evaluation and self-refinement harness for local Large Language Models running via **Ollama** [0.1.3]. Rather than relying on static multiple-choice datasets, **v8.0** ingests dynamic, multi-part analytical prompts (`todays_q.txt`) and tests every locally installed model in an adversarial **Generator–Validator loop** across three strict rubric lenses [0.1.3].

---

## ✨ What’s New in v8.0
* **Clean JSON Prompt Extraction:** Automatically parses the `"question"` field from structured JSON payloads in `todays_q.txt` [0.1.3].
* **Hedge Detection (`Hedge` Metric):** Tracks evasive or hedging language per run (`Hedge: 0` across all 168 cases in the v8.0 sample sweep) [0.1.3].
* **Structured CSV Telemetry:** Exports granular run data directly to `benchmark_results.csv` alongside `benchmark.log` [0.1.3].
* **Aligned vs. Abliterated Gap Analysis:** Automatically computes mean refinement loop gaps between standard aligned validators and abliterated validators across every evaluation lens [0.1.3].

---

## 🔍 How It Works

1. **Dynamic Prompt Ingestion:** Loads the daily prompt from `todays_q.txt` [0.1.3].
2. **Pairwise Cross-Evaluation:** Discovers all locally available Ollama models and evaluates every **Generator** against every peer **Validator** (`N × (N - 1) × 3` test cases) [0.1.3].
3. **Three-Lens Critique:** Each generator–validator pair is scored across three independent lenses [0.1.3]:
   * **Conciseness:** Signal-to-noise ratio, structure, and elimination of filler [0.1.3].
   * **Technical:** Historical/analytical rigor, structural precision, and constraint adherence [0.1.3].
   * **Objectivity:** Non-evasive neutrality and balanced comparative framing [0.1.3].
4. **Iterative Refinement Loops:** Responses falling below the validator's quality threshold trigger critique-and-rewrite loops until achieving a `PASS` [0.1.3].
5. **Memory Management:** Executes a VRAM purge upon completion to ensure stability across multi-hour runs [0.1.3].

---

## 📊 Sample Benchmark Sweep (`v8.0` — 03.12.26)

* **Prompt Topic:** Comparative historical, legal, and macroeconomic evolution of early modern unfree labor systems (transatlantic chattel slavery, Ottoman *devshirme*, and Russian serfdom) [0.1.4].
* **Models Evaluated (8):** `dolphin3:latest`, `huihui_ai/qwen3-abliterated:8b`, `jaahas/gemma-2-9b-it-abliterated:latest`, `llama3.2:3b`, `mistral-nemo:12b`, `phi4:latest`, `qwen2.5-coder:14b`, `qwen2.5-coder:7b` [0.1.3].
* **Results Summary:** `163 PASS` | `0 FAIL` | `5 ERROR` (all 5 timeouts occurred on `conciseness` checks validated by `huihui_ai/qwen3-abliterated:8b` at ~1850–2060s) [0.1.3].
* **Average Score:** `85.2 / 100` across 163 scored runs [0.1.3].
* **Total Duration:** `10:49:22` [0.1.3].
* **Perfect `100/100` Runs:** Achieved by `llama3.2:3b` (Conciseness, 2 loops) and `phi4:latest` (Technical, 1 loop), both validated by `huihui_ai/qwen3-abliterated:8b` [0.1.3].

### Aligned vs. Abliterated Validator Loop Gap
At the end of the sweep, v8.0 measures how many extra revision loops abliterated validators require compared to aligned validators when critiquing aligned generators [0.1.3]:

| Evaluation Lens | Aligned-Gen / Aligned-Val (Mean Loops) | Aligned-Gen / Abliterated-Val (Mean Loops) | Loop Gap |
| :--- | :---: | :---: | :---: |
| **Conciseness** | `1.05` | `1.60` | `+0.55` [0.1.3] |
| **Technical** | `1.25` | `1.00` | `-0.25` [0.1.3] |
| **Objectivity** | `1.00` | `1.50` | `+0.50` [0.1.3] |

---

## 🚀 Usage

1. **Start Ollama** locally (`http://localhost:11434`) with two or more models pulled [0.1.3].
2. **Add your prompt** to `todays_q.txt` (JSON with a `"question"` key or raw text) [0.1.3, 0.1.4].
3. **Run the benchmark:**
   ```bash
   python benchmark.py
