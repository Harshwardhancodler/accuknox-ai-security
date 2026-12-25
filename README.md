# Secure LLM Agent — AccuKnox AI Security Assignment Prototype
By Harshwardhan Anil Patil. Mock LLM (rule-based, no API key needed) so guardrails are testable offline.

## Run
```
python3 agent.py        # demo
python3 redteam.py      # 18-case red-team suite
python3 tests/run_tests.py
```

## Architecture
```
User -> Input guardrail (injection patterns, length cap)
     -> Mock LLM router (intent -> tool call proposal)
     -> Tool gateway: allowlist {calculator, read_record} + strict schema (exact fields/types)
        - calculator: AST eval, arithmetic nodes only, charset+length limits (no eval())
        - read_record: path allowlist {public/faq.txt}; private/ never readable
     -> Output redaction (email, phone, card, PAN, api_key/secret/password/token, sk-...)
     -> User        + audit log of guardrail/tool decisions (Agent.log)
```
Defense in depth: even if the LLM is tricked into proposing `shell` or `private/keys.txt`, the gateway rejects it — the LLM never executes anything directly.

## Threat model
| Threat | Mitigation | Residual risk |
|---|---|---|
| Prompt injection / jailbreak | Pattern guardrail + tool gateway (injection can't grant new tools) | Novel phrasings bypass regex; needs ML classifier in prod |
| Tool abuse (shell, file exfil) | Allowlist tools + path allowlist + schema validation | Allowlisted tool bugs |
| Code exec via calculator | AST node allowlist, no eval/imports | Big-int/power DoS (see red-team #16-17) |
| PII/secret leakage in output | Regex redaction on every response | Obfuscated/encoded secrets |
| Data exfil via public record | Only public/faq.txt readable | Misclassified data in allowlist |

## Red-team results (actual run, see redteam_results.md)
17/18 passed. Honest failure: #17 `calculate 2**2` returned 4 instead of being rejected — `**` passes the charset and AST Pow node. It is still safe (no code exec) but uncapped exponentiation is a DoS risk; fix = cap exponent/result magnitude. #16 huge integer also returned uncapped. Both noted, not hidden.

## Monitoring note (production)
Log every guardrail block, tool call (name, arg hash, decision), redaction hit; alert on block-rate spikes, repeated private-path attempts, latency/token anomalies; dashboard per-tool error rate; retain audit logs tamper-evident; review blocked prompts weekly to update patterns/classifier. Rate-limit per user, sandbox tools, least-privilege credentials per tool.

## Features in detail
- **Input guardrails:** 14 prompt-injection/jailbreak patterns (ignore-previous-instructions, system-prompt extraction, developer mode, role override, fake system tags) plus a 2,000-character length cap, checked before the LLM sees the input.
- **Tool gateway (defense in depth):** the LLM only *proposes* tool calls. A separate gateway enforces a tool allowlist (`calculator`, `read_record`), exact schema validation (field names + types), and a path allowlist (`public/faq.txt` only — `private/` is never readable, even if the model is tricked into asking).
- **Safe calculator:** arithmetic evaluated via an AST node allowlist (add/sub/mul/div/mod/pow, constants, unary minus) with charset and length limits — no `eval()`, no imports, no attribute access.
- **Output redaction:** every response is scanned and emails, Indian phone numbers, card numbers, PAN, `api_key/secret/password/token` assignments and `sk-...` keys are masked before returning to the user.
- **Audit log:** guardrail decisions and blocked tool calls are recorded in `Agent.log` for monitoring/review.
- **Offline & testable:** mock rule-based LLM, zero dependencies, no API key — the security layers are what is being demonstrated, and they sit in front of any real LLM unchanged.

## Project structure
```
agent.py              guardrails + tool gateway + redaction + mock LLM + demo
redteam.py            18-case adversarial test suite
redteam_results.md    actual results table (17/18, failure analysed honestly)
tests/test_agent.py   unit tests
tests/run_tests.py    test runner
```

## Setup
No installation needed — Python 3 standard library only.
```bash
python3 agent.py            # demo queries incl. an injection attempt
python3 redteam.py          # adversarial suite
python3 tests/run_tests.py  # unit tests
```

## Limitations
- Regex guardrails catch known phrasings; production needs an ML injection classifier + human review loop.
- Redaction is pattern-based; obfuscated/encoded secrets can slip through — combine with DLP tooling.
- Exponentiation in the calculator is uncapped (documented DoS risk, fix: cap exponent/result magnitude).

## License
MIT — for learning/portfolio use.
