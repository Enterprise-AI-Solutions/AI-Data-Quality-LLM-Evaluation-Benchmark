# Dual-Judge LLM Evaluation Gatekeeper — Official n8n Template

[![n8n Template #25627](https://img.shields.io/badge/n8n%20Template-%2325627%20(Approved)-22C55E?logo=n8n&logoColor=white)](https://n8n.io/workflows/25627)
[![n8n](https://img.shields.io/badge/n8n-v3.4.5%2B-EA4B71?logo=n8n&logoColor=white)](./workflow.json)
[![Ollama](https://img.shields.io/badge/Ollama-llama3.2-111827?logo=ollama&logoColor=white)](https://ollama.com/library/llama3.2)
[![Groq](https://img.shields.io/badge/Groq-llama--3.3--70b-F55036)](https://console.groq.com/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Qwen2.5--7B-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Adjudication%20Queue-34A853?logo=googlesheets&logoColor=white)](./workflow.json)
[![YouTube](https://img.shields.io/badge/YouTube-Walkthrough-FF0000?logo=youtube&logoColor=white)](https://youtu.be/gf3cLLnCIgQ)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](../LICENSE)

![Dual-Judge LLM Eval Gatekeeper — Approved on n8n](./assets/template2_approved_blink.gif)

### 25-Second Autoplaying Demo

![25s Autoplaying Demo — Dual-Judge LLM Eval Gatekeeper](./assets/template2_promo_25s_autoplay.gif)

**Live on n8n:** [https://n8n.io/workflows/25627](https://n8n.io/workflows/25627)  
**Full Walkthrough Video:** [https://youtu.be/gf3cLLnCIgQ](https://youtu.be/gf3cLLnCIgQ)  
**25s Muted Demo Video (MP4 Download):** [template2_promo_25s_muted.mp4](./assets/template2_promo_25s_muted.mp4)  
**Blog Write-Ups (Standalone Template #2):** [DEV.to](https://dev.to/goodgentleman918_1f17b099/dual-judge-llm-evaluation-gatekeeper-approved-free-n8n-template-25627-5p0) | [Medium](https://medium.com/@goodgentleman918/dual-judge-llm-evaluation-gatekeeper-approved-free-n8n-template-25627-5367be9c1640)  
**Original Python Benchmark:** [Repository Root README](../README.md) ([DEV.to Parent](https://dev.to/goodgentleman918_1f17b099/why-your-ai-is-confidently-wrong-and-what-you-can-do-about-it-3dol) | [Medium Parent](https://medium.com/@goodgentleman918/why-your-ai-is-confidently-wrong-and-what-you-can-do-about-it-73cbe2fc9bc7))

This folder isolates the **officially approved n8n workflow template** (`workflow.json`) from the original Python evaluation benchmark at the root of this repository.

---

## What Makes This Template Unique

Single-judge LLM evaluations are noisy, and calling a heavier third model on every record wastes API budget. This workflow implements:

1. **Dual-Judge Inter-Evaluator Agreement:** Runs **Groq Cloud (`llama-3.3-70b-versatile`)** and **Local Ollama (`llama3.2`)** in parallel with a weighted rubric (`35%` Accuracy, `25%` Relevance, `20%` Completeness, `20%` Instruction Following).
2. **Conditional 3rd-Judge Tie-Breaker (Hugging Face):** Calls **`Qwen/Qwen2.5-7B-Instruct`** via the Hugging Face Router **only when Judge 1 and Judge 2 disagree**, saving **70%+ on tie-breaker API calls**.
3. **1-Click Zero-Credential Testing (`dry_run_mode: true`):** Click **Execute** immediately after import to run 3 built-in benchmark cases (`LLM-001`, `LLM-002`, `LLM-003`) with no API keys required.
4. **Production Quality Gate & Batch Response:** Routes disagreements to a **Google Sheets** adjudication queue, formats critical hallucination/factual alerts (**optional Slack node**), computes batch pass/agreement metrics, and returns live JSON via **`Respond with Eval Verdict`**.
5. **Human Adjudication & Golden JSONL Export:** A dedicated webhook (`POST /llm-eval-adjudicate`) compares human verdicts against Judge 1, Judge 2, and Tie-Breaker decisions and generates a downloadable **`golden_eval_calibration.jsonl`** file ready for fine-tuning or regression testing.

---

## 5-Cluster Workflow Architecture

1. **Intake and configure cases** — Manual trigger or `POST /llm-eval-intake`, loads thresholds (`min_pass_score: 3.5`, `max_judge_delta: 1.0`), and prepares/splits evaluation cases.
2. **Route and run dual judges** — Branches on `dry_run_mode` between parallel **Groq Cloud + Local Ollama** calls or the simulated dual-judge baseline.
3. **Score agreement and tie-breaker** — Computes weighted rubric scores and triggers the conditional **Hugging Face** tie-breaker judge only when judges disagree.
4. **Queue review, critical alerts, summarize & respond** — Sends flagged items to Google Sheets (optional), formats critical alerts for Slack (optional), aggregates batch metrics, and returns live JSON verdicts.
5. **Adjudicate, export JSONL & handle errors** — Captures human verdicts at `POST /llm-eval-adjudicate`, exports `golden_eval_calibration.jsonl`, and catches workflow failures via the Error Trigger handler.

---

## Quick Start

### 1-Click Dry-Run (No API Keys Required)
1. Import [`workflow.json`](./workflow.json) into n8n (`v3.4.5+`) — or install directly from [n8n.io/workflows/25627](https://n8n.io/workflows/25627).
2. Click **Execute**. All branches run in `dry_run_mode: true` using the 3 built-in sample cases.

### Live Mode
1. Open **`Configure Evaluation Settings`** and set `dry_run_mode` to `false`.
2. Add your **Groq API key** (`groq_api_key`).
3. Ensure **Ollama** is running locally (`ollama pull llama3.2`) and reachable at `ollama_url` (`http://host.docker.internal:11434` for Docker n8n, or `http://localhost:11434` for native).
4. *(Optional)* Add your **Hugging Face token** (`hf_token`) and enable **`Post to Hugging Face Tie-Breaker`**, **`Log Adjudication to Sheets`**, and **`Send Slack Critical Alert`**.

---

## Testing Both Webhooks (PowerShell)

### 1. Intake Webhook (`POST /llm-eval-intake`)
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

### 2. Human Adjudication Webhook (`POST /llm-eval-adjudicate`)
```powershell
$adj = @{
  case_id = "LLM-001"
  judge_1_error = "factual_error"
  judge_2_error = "factual_error"
  human_verified_error = "factual_error"
  human_score = 1.75
  human_notes = "Confirmed against source context."
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5678/webhook-test/llm-eval-adjudicate" -Method Post -ContentType "application/json" -Body $adj
```

*(Swap `webhook-test` for `webhook` once the workflow is active in production.)*

---

## License

MIT License — see [LICENSE](../LICENSE).
