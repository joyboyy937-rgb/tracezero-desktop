# TraceZero v1.1.0 — Air-Gapped Loopback & Audit Log Specification

TraceZero is engineered for NDA-bound, Fintech, HealthTech, and air-gapped Windows environments where zero source code may leave the local workstation.

## 1. Hardcoded Loopback Inference (`127.0.0.1:11434`) & Zero Shell Access
- All local LLM inference calls bind strictly to `http://127.0.0.1:11434` (local Ollama daemon).
- **Zero Shell / Terminal Execution:** The LLM is strictly text-in / diff-out with zero bash, PowerShell, or file-deletion tool bindings. Candidate fixes run inside an isolated, step-guarded in-memory `sys.settrace` sandbox and never modify workspace files without explicit user approval.
- **Bring Your Own Model (`Qwen3` / `DeepSeek`):** Edit `tracezero.json` (`"model": "qwen3-coder"`, `"qwen3:8b"`, `"deepseek-coder-v2"`, or `"qwen2.5-coder:1.5b"` for 8 GB CPU-only laptops) to route TraceZero's AST + 3-attempt Reflexion verifier to any locally installed Ollama model.

## 2. Verifiable Local Audit Log (`.tracezero/audit.log`)
Every debugging session appends an immutable timestamped record to `.tracezero/audit.log` in your workspace:
```text
[2026-12-01 11:36:00] HOST=127.0.0.1:11434 | EGRESS=0_BYTES | FILE=auth.py | ATTEMPTS=1/3 | STATUS=VERIFIED_CLEAN
```

## 3. Independent Verification Steps (Windows)
1. Enable **Windows Airplane Mode** (`Win + A`) or disconnect Ethernet/Wi-Fi.
2. Run a bug fix in TraceZero—the 3-Attempt Reflexion + AST/bytecode verifier completes locally with `EGRESS=0_BYTES` logged to `.tracezero/audit.log`.
