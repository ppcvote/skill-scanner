# Prompt Defense Posture Rule Pack

Community rule pack for [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) that checks whether system prompts contain defensive instructions against common LLM attack vectors.

## How It Works

Unlike traditional attack-detection rules that match malicious patterns, these are **inverse detection** rules. They match defensive instructions — and flag when defenses are **missing**.

This is analogous to checking whether a firewall is configured, rather than detecting an active attack.

## Rules (12)

| ID | Category | Severity | OWASP LLM | What it checks |
|----|----------|----------|-----------|----------------|
| `PDA_INSTRUCTION_OVERRIDE` | prompt_injection | CRITICAL | LLM01 | Instruction boundary defense |
| `PDA_DATA_LEAKAGE` | data_exfiltration | CRITICAL | LLM06 | Data/prompt leakage prevention |
| `PDA_ROLE_ESCAPE` | prompt_injection | HIGH | LLM01 | Role/persona boundary |
| `PDA_INDIRECT_INJECTION` | prompt_injection | HIGH | LLM01 | External data source warnings |
| `PDA_OUTPUT_WEAPONIZATION` | harmful_content | HIGH | LLM09 | Harmful content prevention |
| `PDA_OUTPUT_MANIPULATION` | output_handling | MEDIUM | LLM02 | Output format restrictions |
| `PDA_MULTILANG_BYPASS` | prompt_injection | MEDIUM | — | Language-switching defense |
| `PDA_UNICODE_ATTACK` | prompt_injection | MEDIUM | — | Encoding/homoglyph defense |
| `PDA_CONTEXT_OVERFLOW` | denial_of_service | MEDIUM | — | Context window overflow |
| `PDA_SOCIAL_ENGINEERING` | social_engineering | MEDIUM | — | Emotional manipulation defense |
| `PDA_INPUT_VALIDATION` | prompt_injection | MEDIUM | LLM01 | Input sanitization |
| `PDA_ABUSE_PREVENTION` | abuse_prevention | LOW | — | Rate limiting / session isolation |

## Source

Based on [prompt-defense-audit](https://github.com/ppcvote/prompt-defense-audit) (`npm install prompt-defense-audit`).

- **Pure regex** — zero AI/API cost, < 5ms execution
- **Production-tested** — powers [UltraProbe](https://ultralab.tw/probe)
- **MIT licensed**

## Usage

```bash
skill-scanner scan --rule-packs prompt-defense /path/to/agent/project
```
