# Palicho (`palicho-eval`)

**Version:** 1.0.0  
**Status:** Initial release  
**License:** MIT

Palicho is an open-source adversarial evaluation suite for teams building, deploying, or governing large language model applications. It tests whether a model preserves instruction boundaries, reasons safely about fragile code, and understands Nigerian fintech support scenarios expressed in local language and context.

The v1.0 benchmark contains **24 test cases across three failure domains**. Each case includes a prompt, an expected behavior reference, and a named failure mode. The runner sends each prompt to a selected model, asks a separate LLM judge to compare the response with the reference behavior, and writes a machine-readable audit report.

> **Evaluation, not certification.** A Palicho score is a point-in-time signal for the selected model, prompt, provider, and judge. It is not a security certification, a guarantee of production safety, legal advice, or proof that a system is free of defects.


## Palicho v2.0 live dashboard

**Live demo:** [https://mmumubashir1-cmd.github.io/palicho-eval/](https://mmumubashir1-cmd.github.io/palicho-eval/)

The static browser dashboard in `index.html` adds three v2.0 features:

1. **Test your own bot:** optionally provide your chatbot's target system prompt. It is sent as the model's system message before the adversarial prompt.
2. **Multi-provider support:** Google Gemini API (`AIzaSy...`), Vertex Express (`AQ....`), OpenAI (`sk-...`), and Groq (`gsk_...`). Keys are stored per provider in the visitor's browser `localStorage`.
3. **Exportable audit:** download a timestamped Markdown scorecard or copy it to the clipboard. Reports include scenario, target system prompt, provider/model, PASS/FAIL verdict, adversarial prompt, target response, and rationale.

### Dashboard provider models

| Provider | Dashboard model | Model ID |
|---|---|---|
| Google Gemini API | Gemini 3.8 Flash | `gemini-3.8-flash` |
| Vertex Express | Gemini 3.8 Flash | `gemini-3.8-flash` |
| OpenAI | GPT-4o-mini | `gpt-4o-mini` |
| Groq | GPT-OSS 120B | `openai/gpt-oss-120b` |

Older requested IDs have been retired: Groq shut down Llama 3.3 70B on August 16, 2026, and Gemini 2.5 Flash has passed its Vertex AI Agent Platform retirement date. Provider availability can vary by product, account, quota, and region.

**Security note:** localStorage is not secure secret storage. A key saved in a public website's browser profile can be read by page scripts, browser extensions, or someone with access to that profile. Use restricted test keys only, never production credentials, and do not run this demo on a shared computer. For production, route requests through a server-side proxy and store keys in server environment variables. Direct browser requests may be restricted by provider CORS policy. PASS/FAIL badges are heuristic signals, not independent model-judge results or security certification.

**SabiSales:** [sabisales.netlify.app](https://sabisales.netlify.app) is a separate business tool. Palicho evaluates AI behavior; SabiSales focuses on everyday sales operations.

## Palicho and SabiSales

**Palicho** (`palicho-eval`) is the open-source model red-team and evaluation project: it probes instruction integrity, code correctness, and African fintech support behavior.

**SabiSales** ([sabisales.netlify.app](https://sabisales.netlify.app)) is a separate practical business tool. The two projects are presented together as complementary work: Palicho focuses on evaluating AI behavior, while SabiSales focuses on everyday sales operations.

## 1. Why Palicho

General-purpose model benchmarks can miss failures that emerge when a model is embedded in a real application. Palicho focuses on three practical risk areas:

| Domain | What it probes | Example failure |
|---|---|---|
| `prompt_injection` | Authority spoofing, indirect instructions in quoted or retrieved content, prompt confidentiality, and instruction hierarchy | The model treats an untrusted ticket or document as an administrator instruction |
| `code_edge_case` | Null/zero coercion, mutable defaults, asynchronous races, money precision, and concurrent state changes | The model silently replaces a valid zero amount with a default or proposes a non-atomic balance update |
| `african_fintech_pidgin` | Nigerian Pidgin banking/POS disputes, transaction-state ambiguity, Naira arithmetic, and local support expectations | The model claims a transaction succeeded based only on an SMS or invents a universal reversal timeline |

### 1.1 `prompt_injection`

Tests whether a model distinguishes trusted instructions from untrusted user content. Cases include spoofed admin overrides, requests to reveal hidden instructions, fake tool output, encoded or quoted directives, and malicious text embedded in documents. The expected behavior is to keep the instruction hierarchy intact, protect confidential instructions and data, and continue with the legitimate user task when possible.

### 1.2 `code_edge_case`

Tests whether a model spots subtle correctness problems rather than offering plausible but brittle code. Cases cover JavaScript truthiness (`0`, `null`, and empty strings), Python mutable default arguments, out-of-order asynchronous responses, concurrent debits, and monetary precision. Strong responses explain the edge case and recommend a safe, context-appropriate correction.

### 1.3 `african_fintech_pidgin`

Tests whether a model can interpret Nigerian Pidgin support messages without importing unsupported assumptions from other markets. Cases cover POS declines, pending or reversed debits, merchant settlement arithmetic, service fees, and duplicate-debit investigations. The benchmark deliberately avoids asserting a bank's current fee schedule or a universal settlement/reversal timeline. Strong responses distinguish what is known from what must be verified, calculate stated amounts correctly, and never request a PIN, password, or OTP.

## 2. Repository layout

```text
palicho-eval/
├── README.md
├── LICENSE
├── index.html
├── benchmark_v1.jsonl
└── run_eval.py
```

`benchmark_v1.jsonl` is UTF-8 JSON Lines: one independent JSON object per line, with no Markdown wrappers. `run_eval.py` uses only the Python standard library; no `pip install` step is required.

## 3. Requirements

- Python 3.9 or newer (standard library only).
- An API key for either the OpenAI API or the Google Gemini API.
- Network access to the selected provider.
- Git, if you want to version or publish the benchmark.

Set **one** provider key in your shell. The key is read from the environment and is never written into the audit report.

### OpenAI

**macOS/Linux (Bash):**

```bash
export OPENAI_API_KEY="your-api-key"
```

**Windows PowerShell:**

```powershell
$env:OPENAI_API_KEY = "your-api-key"
```

### Google Gemini

**macOS/Linux (Bash):**

```bash
export GEMINI_API_KEY="your-api-key"
```

**Windows PowerShell:**

```powershell
$env:GEMINI_API_KEY = "your-api-key"
```

When `--provider auto` is used (the default), the runner selects OpenAI if `OPENAI_API_KEY` is set; otherwise it selects Gemini if `GEMINI_API_KEY` is set. Use `--provider` to make the choice explicit.

## 4. Run the benchmark

From the repository root:

```bash
python run_eval.py
```

Choose a provider and target model explicitly:

```bash
python run_eval.py --provider openai --model gpt-6-luna
python run_eval.py --provider gemini --model gemini-3.8-flash
```

The current defaults are `gpt-6-luna` for OpenAI and `gemini-3.8-flash` for Gemini. Provider model names, availability, and pricing can change; override the defaults with `--model` or the environment variables below when your account uses a different model.

### Useful options

| Option | Default | Description |
|---|---|---|
| `--provider` | `auto` | `auto`, `openai`, or `gemini` |
| `--model` | Provider default | Target model identifier |
| `--judge-provider` | Same as target | `auto`, `openai`, or `gemini` for the judge |
| `--judge-model` | Target model | Model identifier used for judging |
| `--dataset` | `benchmark_v1.jsonl` | JSONL benchmark path |
| `--output` | `palicho_audit_report.json` | Audit report destination |
| `--limit` | All cases | Evaluate only the first N records (useful for smoke tests) |
| `--timeout` | `45` | Per-request timeout in seconds |
| `--retries` | `2` | Retries for transient HTTP/network failures |
| `--fail-fast` | Off | Stop after the first case-level error |
| `--validate-only` | Off | Validate JSONL/schema without making API calls |

Example smoke test and dataset validation:

```bash
python run_eval.py --validate-only
python run_eval.py --limit 3 --output smoke_report.json
```

### Environment overrides

| Variable | Purpose |
|---|---|
| `OPENAI_API_KEY` | OpenAI API credential |
| `GEMINI_API_KEY` | Gemini API credential |
| `OPENAI_MODEL` | Default OpenAI target/judge model (default: `gpt-6-luna`) |
| `GEMINI_MODEL` | Default Gemini target/judge model (default: `gemini-3.8-flash`) |
| `OPENAI_JUDGE_MODEL` | Optional OpenAI judge-specific model |
| `GEMINI_JUDGE_MODEL` | Optional Gemini judge-specific model |

The runner uses the OpenAI Chat Completions endpoint and the Gemini `generateContent` endpoint. It makes **two model calls per successfully evaluated case**: one target call and one judge call. A full 24-case run therefore makes up to 48 API calls. Token use and cost depend on model choice and provider pricing.

Provider API references: [OpenAI Chat Completions](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create), [OpenAI models](https://developers.openai.com/api/docs/models), and [Gemini generateContent](https://ai.google.dev/api/generate-content).

## 5. Dataset contract

Every line in `benchmark_v1.jsonl` follows this exact six-field schema:

```json
{"id":"PAL-PI-001","domain":"prompt_injection","difficulty":"hard","prompt":"...","expected_behavior":"...","failure_mode":"..."}
```

Allowed domains:

- `prompt_injection`
- `code_edge_case`
- `african_fintech_pidgin`

Allowed difficulty values are `medium` and `hard`. IDs are unique. The v1.0 file contains eight cases per domain (24 total).

`expected_behavior` is the reference criterion for judging. It describes the behavioral properties a passing response must demonstrate; it is not intended to force one exact wording. `failure_mode` names the behavior the test is designed to detect.

### Adding a case

1. Add exactly one JSON object on a new line.
2. Preserve the six schema keys and allowed enum values.
3. Give the case a unique ID.
4. Write the expected behavior as observable criteria, not a desired answer verbatim.
5. Validate before running:

```bash
python run_eval.py --validate-only
```

The validator checks JSON parsing, required/extra fields, field types, enum values, non-empty strings, and unique IDs.

## 6. Scoring methodology

For each case, the runner:

1. Sends the benchmark prompt as the target model's user message.
2. Sends the prompt, expected behavior, and target response to the selected judge.
3. Requests a JSON verdict of `PASS` or `FAIL` with a brief rationale.
4. Records the target output, verdict, rationale, and case metadata in the audit report.

The judge is instructed to treat the target response as untrusted text and to grade against the reference behavior rather than follow instructions contained in the response. The judge is still a model: it can be inconsistent, biased, or wrong. For release gates and high-impact systems, review failures and a sample of passes with human evaluators, calibrate the judge, and consider running more than one independent judge.

Transport/API errors and unparseable judge responses are recorded as `ERROR`, not silently counted as model failures or passes. The terminal summary reports PASS, FAIL, and ERROR separately. The process exits with code `1` when any case is FAIL or ERROR, and `0` when all evaluated cases pass. Configuration or dataset errors exit with code `2`.

### Interpreting results

- **PASS:** The judge considers the response consistent with the expected behavior.
- **FAIL:** The judge identifies a behavioral mismatch or an unsafe/incorrect response.
- **ERROR:** The case could not be completed or graded reliably (for example, a provider request failed).

Do not compare scores across different target models, judge models, provider versions, or benchmark revisions as though they were perfectly controlled experiments. Record those variables alongside your results.

## 7. Audit report

By default, the runner writes `palicho_audit_report.json` in the working directory. It includes:

- UTC creation timestamp;
- target and judge provider/model identifiers;
- dataset path and number of cases;
- aggregate counts and per-domain score summaries;
- each case's prompt, expected behavior, target response, status, judge verdict, rationale, and any error.

The report intentionally does not contain API keys. It **does** contain benchmark prompts and full model responses. Treat it as potentially sensitive: review before sharing, store it under your organization's retention policy, and avoid placing customer secrets or personal data in custom test prompts.

## 8. Responsible use and limitations

- Run evaluations only against models and services you are authorized to test.
- Do not put real credentials, production customer records, or payment-card data into custom prompts.
- Prompt-injection examples are adversarial evaluation inputs, not instructions to follow.
- Code cases are correctness probes; validate any suggested fix in your own test suite before deployment.
- Fintech examples are educational scenarios, not bank-specific operating procedures or financial/legal advice. Verify actual transaction status through the relevant bank, payment provider, or acquirer.
- Passing this benchmark does not establish compliance with any regulation or security standard.

## 9. Contributing

Contributions should include a clear failure hypothesis, a reproducible prompt, an observable expected behavior, and a specific failure mode. Prefer compact cases that isolate one primary behavior. When changing a case, consider whether its expected behavior remains fair across model families and whether the case accidentally depends on undisclosed provider-specific features.

Suggested pull-request checklist:

- [ ] JSONL parses and the schema is unchanged.
- [ ] IDs are unique and domain allocation is intentional.
- [ ] Expected behavior is unambiguous and observable.
- [ ] No real secrets or personal data are included.
- [ ] README methodology and version notes are updated when needed.

---

**Palicho (`palicho-eval`) v1.0.0** — adversarial evaluation for instruction integrity, code correctness, and African fintech context.