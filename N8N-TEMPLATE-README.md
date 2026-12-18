# n8n + Ollama + Groq + Hugging Face + Google Sheets | AI Data Quality & Dual-Judge LLM Evaluation Gatekeeper

[![n8n](https://img.shields.io/badge/n8n-v3.4.5%2B-EA4B71?logo=n8n&logoColor=white)](./workflow.json)
[![Ollama](https://img.shields.io/badge/Ollama-llama3.2-111827?logo=ollama&logoColor=white)](https://ollama.com/library/llama3.2)
[![Groq](https://img.shields.io/badge/Groq-llama--3.3--70b-F55036)](https://console.groq.com/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Qwen2.5--7B-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Adjudication%20Queue-34A853?logo=googlesheets&logoColor=white)](./workflow.json)
[![YouTube](https://img.shields.io/badge/YouTube-Walkthrough-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=9DPwBAoQouw)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](#license)

**A production-ready n8n workflow for dual-judge LLM evaluation (Groq + Ollama + optional Hugging Face), weighted rubric scoring, inter-judge agreement & 10-class error taxonomy routing, Google Sheets adjudication queuing, and closed-loop human calibration.**

Built on the open-source [AI-Data-Quality-LLM-Evaluation-Benchmark](https://github.com/Enterprise-AI-Solutions/AI-Data-Quality-LLM-Evaluation-Benchmark) and designed for **n8n v3.4.5+** with **1-click zero-credential testing** (`dry_run_mode: true` by default).

- **YouTube Walkthrough:** [Watch Full Demo (6 min)](https://www.youtube.com/watch?v=9DPwBAoQouw)

---

## Why This Template Is Unique

Existing LLM evaluation templates in the n8n library focus on **single-model hallucination checks** (e.g., `bespoke-minicheck`) or **raw latency/token speed benchmarks** into spreadsheets. This template fills the production QA gap by combining:

1. **Dual-Judge Inter-Evaluator Agreement:** Evaluates every candidate response independently with **Judge 1 (Groq Cloud — `llama-3.3-70b-versatile`)** and **Judge 2 (Ollama Local — `llama3.2`)**, plus an **Optional 3rd Tie-Breaker Judge (Hugging Face Inference API — `Qwen/Qwen2.5-7B-Instruct`)**.
2. **Weighted 4-Axis Rubric (`1–5` scale):**
   - **Accuracy:** `35%`
   - **Relevance:** `25%`
   - **Completeness:** `20%`
   - **Instruction Following:** `20%`
3. **10-Class Error Taxonomy Classification:** Categorizes failures into `none`, `factual_error`, `hallucinated_entity`, `unsupported_claim`, `incomplete_answer`, `instruction_violation`, `ambiguous_prompt`, `stale_context`, `reasoning_gap`, or `formatting_error`.
4. **Confidence & Agreement Gatekeeping:** Automatically passes high-agreement outputs (`mean_score >= 3.5` and `judge_delta <= 1.0`), flags critical errors (`factual_error`, `hallucinated_entity`, `unsupported_claim`), and routes low-confidence or split-decision cases to a **Google Sheets Adjudication Queue**.
5. **Closed-Loop Human Calibration:** A second webhook (`Human Adjudication Webhook`) computes judge-vs-human label agreement and golden calibration JSONL (`Compute Judge vs Human Diff`). *(For the post-approval Paid/Pro Notion Marketplace edition, see [NOTION-TEMPLATE-GUIDE.md](./NOTION-TEMPLATE-GUIDE.md).)*

---

## Quick Start (1-Click Execution — No API Keys Required)

Out of the box, `Cluster 1 -> Set Configuration Fields` has `dry_run_mode: true`, and external integrations (`Optional: Hugging Face Judge`, `Optional: Log to Google Sheets`) are disabled.

1. Import `workflow.json` into n8n (`v3.4.5+`).
2. Click **Execute workflow** (triggers `Cluster 1 -> When Manually Triggered`).
3. `Cluster 1 -> Prepare & Split Eval Cases` loads 3 built-in benchmark cases (`LLM-001` factual error, `LLM-002` clean pass, `LLM-003` unsupported claim).
4. `Cluster 2 -> If Live Judges Enabled` routes to `Simulated Dual-Judge Baseline`, which produces realistic Groq & Ollama scores so you can inspect the full agreement, taxonomy, and routing logic across **Clusters 3 & 4** immediately.

---

## Architecture & Cluster Breakdown

### Cluster 1 — Intake, Configuration & Eval Case Prep
- **`When Manually Triggered`**: Runs the 3 built-in benchmark evaluation cases (`LLM-001`, `LLM-002`, `LLM-003`).
- **`When Webhook Triggered`**: `POST /llm-eval-intake` (`responseMode: onReceived`) accepts live JSON payloads (`{ "cases": [...] }` or a single case object with `case_id`, `prompt`, `context`, `candidate_response`, `reference_answer`).
- **`Set Configuration Fields`**: Central control panel:
  - `dry_run_mode` (`true` by default)
  - `min_pass_score` (`3.5`)
  - `max_judge_delta` (`1.0`)
  - `groq_api_key`, `groq_model` (`llama-3.3-70b-versatile`)
  - `ollama_url` (`http://host.docker.internal:11434`), `ollama_model` (`llama3.2`)
  - `hf_token`, `hf_model` (`Qwen/Qwen2.5-7B-Instruct`)
- **`Prepare & Split Eval Cases`**: Normalizes incoming webhook payloads or falls back to the 3 benchmark cases.

### Cluster 2 — Dual-Judge Evaluation (Groq + Ollama + Optional Hugging Face)
- **`If Live Judges Enabled`**: Branches on `dry_run_mode === false`.
- **`Judge 1: Groq Cloud`**: Calls Groq OpenAI-compatible chat completions (`https://api.groq.com/openai/v1/chat/completions`) with strict JSON rubric instructions.
- **`Judge 2: Ollama Local`**: Calls local Ollama (`{{ $json.ollama_url }}/api/chat`) for zero-cost private evaluation.
- **`Optional: Hugging Face Judge`** *(disabled by default)*: Calls Hugging Face Router (`https://router.huggingface.co/v1/chat/completions`) as an optional 3rd tie-breaker judge.
- **`Merge Live Judge Outputs`**: Combines Groq and Ollama responses by index.
- **`Simulated Dual-Judge Baseline`**: Generates deterministic dual-judge baseline scores when `dry_run_mode` is `true`.

### Cluster 3 — Disagreement, Taxonomy, Gate & Google Sheets Queue
- **`Compute Agreement & Taxonomy`**: Calculates weighted scores (`0.35 * accuracy + 0.25 * relevance + 0.20 * completeness + 0.20 * instruction_following`), `mean_score`, `judge_delta`, `agreement_status` (`high_agreement` vs. `split_decision`), and `needs_adjudication`.
- **`If Adjudication Needed`**: Routes cases needing human review (`needs_adjudication === true`) to `Set Adjudication Queue Data` and clean cases to `If Critical Error`.
- **`If Critical Error`**: Checks if `primary_error` is `factual_error`, `hallucinated_entity`, or `unsupported_claim` to route to `Format Critical Error Alert` or `Set Auto-Passed Output`.
- **`Set Adjudication Queue Data`**: Formats fields (`case_id`, `mean_score`, `judge_delta`, `primary_error`, `agreement_status`, `status`) for review.
- **`Optional: Log to Google Sheets`** *(disabled by default)*: Appends flagged items to your Google Sheet adjudication queue. Enable and attach your Google Sheets OAuth2 credential + Document/Sheet ID when ready.
- **`Set Auto-Passed Output`**: Emits clean, high-agreement responses (`auto_passed`).
- **`Format Critical Error Alert`**: Emits structured alert payloads (`critical_error_alert`) ready for Slack, Teams, or email notification nodes.

### Cluster 4 — Human Adjudication & Golden Dataset Calibration
- **`Human Adjudication Webhook`**: `POST /llm-eval-adjudicate` (`responseMode: lastNode`) receives human reviewer verdicts (`case_id`, `judge_1_error`, `human_verified_error`, `human_score`, `human_notes`, `prompt`, `candidate_response`).
- **`Compute Judge vs Human Diff`**: Computes `judge_agreed_with_human` and outputs a structured `golden_eval_record` ready for your dataset store (or Notion in the Pro edition—see [NOTION-TEMPLATE-GUIDE.md](./NOTION-TEMPLATE-GUIDE.md)).

### Cluster 5 — Error Handling
- **`When Error Occurs`**: Global workflow error trigger.
- **`Set Error Alert Data`**: Captures `workflow_name`, `execution_id`, `failed_node`, and `error_message` for safe observability.

---

## Testing Webhooks (PowerShell)

### 1. Test Intake Webhook (`Cluster 1 -> When Webhook Triggered`)
Click **Listen for test event** on `When Webhook Triggered` (or activate the workflow and swap `webhook-test` for `webhook`):

```powershell
$body = @{
  cases = @(
    @{
      case_id = "LLM-TEST-101"
      prompt = "Summarize Q3 SLA uptime."
      context = "Q3 SLA uptime was 99.94% across EU-West."
      candidate_response = "Q3 SLA uptime was 100% globally."
      reference_answer = "Q3 SLA uptime was 99.94% in EU-West."
    }
  )
} | ConvertTo-Json -Depth 5

Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/llm-eval-intake" -Method Post -ContentType "application/json" -Body $body
```

### 2. Test Human Adjudication Webhook (`Cluster 4 -> Human Adjudication Webhook`)

```powershell
$adj = @{
  case_id = "LLM-001"
  prompt = "What is the refund window for annual enterprise contracts?"
  candidate_response = "Customers can cancel within 30 days for a full refund."
  human_error_label = "factual_error"
  human_score = 1.75
  judge_error_label = "factual_error"
  judge_score = 1.90
  reviewer_notes = "Confirmed 14-day window in SLA Section 4.2."
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/llm-eval-adjudicate" -Method Post -ContentType "application/json" -Body $adj
```

---

## Enabling Live Judges (Groq, Ollama & Hugging Face)

1. Open `Cluster 1 -> Set Configuration Fields`:
   - Set `dry_run_mode` to `false`.
   - Paste your **Groq API Key** into `groq_api_key`.
   - Ensure **Ollama** is running locally (`ollama pull llama3.2`) and reachable at `ollama_url` (`http://host.docker.internal:11434` for Docker n8n, or `http://localhost:11434` for native npm n8n).
2. *(Optional)* Enable `Cluster 2 -> Optional: Hugging Face Judge`, paste your Hugging Face token into `hf_token`, and connect its output to `Merge Live Judge Outputs` if you want 3-way tie-breaking.

---

## About the Author

Built by **Tahir Shad** — Solutions Architect with 15+ years of enterprise architecture experience across Manufacturing, Maintenance, CRM, and ERP systems, now building production Agentic AI, RAG evaluation, and human-in-the-loop QA workflows.

- GitHub Benchmark Repo: [AI-Data-Quality-LLM-Evaluation-Benchmark](https://github.com/Enterprise-AI-Solutions/AI-Data-Quality-LLM-Evaluation-Benchmark)
- Companion Notion Database Guide: [NOTION-TEMPLATE-GUIDE.md](./NOTION-TEMPLATE-GUIDE.md)

*Please support, share feedback, and star the GitHub repository if you find this workflow helpful—suggestions for future templates are always welcome!*

## License

MIT License
