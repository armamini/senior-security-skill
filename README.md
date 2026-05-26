# senior-security

A Claude Code **skill** that turns the agent into a Principal-level security engineer for application security, threat modeling, penetration testing, secure architecture, and cryptography work.

The skill is auto-loaded by Claude Code when the model detects a security-relevant task (designing auth flows, reviewing crypto, auditing for OWASP-class bugs, building a threat model, etc.) — no manual invocation required.

---

## What's in the box

```
senior-security/
├── SKILL.md                                  # Skill manifest (frontmatter + agent instructions)
├── scripts/
│   ├── threat_modeler.py                     # STRIDE-style threat model scaffolder
│   ├── security_auditor.py                   # Static audit / posture review
│   └── pentest_automator.py                  # Pentest workflow automation
└── references/
    ├── security_architecture_patterns.md     # Patterns + anti-patterns
    ├── penetration_testing_guide.md          # Pentest methodology
    └── cryptography_implementation.md        # Crypto primitives & misuse-resistant patterns
```

### `SKILL.md`
The contract Claude reads. The YAML frontmatter (`name`, `description`) is what Claude's skill-discovery layer matches against the user's prompt — the description deliberately enumerates trigger phrases ("designing security architecture", "conducting penetration tests", "implementing cryptography", "performing security audits") so the skill loads on intent, not keyword.

### `scripts/`
Executable Python helpers. Each script is a uniform `argparse` CLI with `--verbose`, `--json`, and `-o/--output` flags so the agent can pipe results back into the conversation deterministically. They are intentionally **scaffolds** — the orchestration is fixed; the analysis bodies are where you bolt in your own checks (Semgrep rules, Trivy scans, custom Nuclei templates, threat-model questionnaires, etc.).

| Script | Purpose |
|---|---|
| `threat_modeler.py` | Generate threat models against a target path / system description |
| `security_auditor.py` | Run a posture audit and emit findings |
| `pentest_automator.py` | Drive a repeatable pentest workflow |

### `references/`
Markdown the agent reads **on demand** rather than stuffing into the system prompt — keeps context lean. Treat these as your team's security playbook: fill them with the patterns, gotchas, and standards you actually want enforced.

---

## Installation

Drop the directory into Claude Code's skills path:

```bash
# Personal (all projects)
cp -r senior-security ~/.claude/skills/

# Or project-scoped
cp -r senior-security .claude/skills/
```

Claude Code will pick it up on next launch. Verify:

```bash
# Inside Claude Code
/skills
```

`senior-security` should appear in the list.

---

## Usage

Just describe the work. The skill activates automatically when intent matches.

```text
"Threat model this OAuth refresh-token flow."
"Audit the auth middleware in src/auth/ for IDOR and CSRF gaps."
"Implement AES-256-GCM envelope encryption for these KMS-wrapped DEKs."
"Run a pentest pass on the staging API and report exploitable findings."
```

To invoke a script directly:

```bash
python scripts/threat_modeler.py ./src --verbose --json -o threat-model.json
python scripts/security_auditor.py ./src --verbose
python scripts/pentest_automator.py <target> --verbose
```

---

## Extending the skill

The scripts ship as scaffolds on purpose. To make them production-grade:

1. **Replace `analyze()` in each script** with your real checks — call out to Semgrep, Bandit, Trufflehog, Trivy, Nuclei, ZAP, or your in-house rules. Keep the JSON output schema stable so the agent can reason over results.
2. **Flesh out `references/*.md`** with your org's actual standards (token lifetimes, allowed crypto primitives, header policies, etc.). The agent grounds its recommendations in these files.
3. **Tighten `SKILL.md`'s `description`** if you want narrower auto-activation, or broaden it to cover more domains.

---

## Design principles

- **Zero-trust by default.** Every script validates its target before touching it.
- **Deterministic I/O.** `--json` + `-o` everywhere so the agent never parses prose.
- **Lean context.** Heavy reference material lives in `references/` and is loaded only when the agent needs it.
- **No hidden state.** Scripts are pure CLI — no daemons, no global config, no surprise side effects.

---

## Inspiration

This skill's structure was inspired by [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills) — same skill-bundle pattern (manifest + scripts + references), reapplied to the security domain.

---

## License

MIT.
