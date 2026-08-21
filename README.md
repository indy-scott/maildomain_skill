# Google Workspace Mail Domain Health Claude Skill

A Claude-compatible `SKILL.md` for diagnosing Google Workspace and Gmail email-domain health, including:

- Delivery, bounce, block, complaint, spam, reputation, and open-rate distinctions
- SPF, DKIM, DMARC, alignment, TLS, PTR, and message-format checks
- Google Postmaster Tools setup, dashboards, privacy/low-volume caveats, and API use
- Google bulk-sender requirements and RFC 8058 one-click unsubscribe
- Bounce-rate and deliverability remediation playbooks
- Safety rails for DNS changes, credentials, privacy, and DMARC enforcement
- A hard-limit versus operating-heuristic distinction for cold-outreach send rates
- Permission-based email marketing, list hygiene, segmentation, and measurement guidance

## Install for Claude Code

Copy or symlink the skill into the Claude skills directory used by your installation, for example:

```bash
mkdir -p ~/.claude/skills/google-workspace-mail-domain-health
cp SKILL.md ~/.claude/skills/google-workspace-mail-domain-health/SKILL.md
```

The exact Claude installation path can vary. This source directory remains the canonical copy.

## Source quality

Google documentation is authoritative for Google requirements, Postmaster Tools behavior, and API details. Third-party Claude skills and MCP projects were reviewed only for workflow and structure ideas.

## Validation

The skill is Markdown with YAML frontmatter. Validate the frontmatter and required sections with:

```bash
python - <<'PY'
from pathlib import Path
p = Path('SKILL.md')
s = p.read_text()
assert s.startswith('---\n')
assert 'name: google-workspace-mail-domain-health' in s
for heading in ['## Scope and important distinction', '## Postmaster Tools: setup and interpretation', '## Bounce and delivery analysis', '## Sources']:
    assert heading in s
print('SKILL.md validation passed')
PY
```

## Important scope note

Postmaster Tools data applies to messages sent to personal Gmail accounts, not all Google Workspace inbound or intra-domain traffic.

## Last research pass

2026-08-20. Recheck Google sender guidelines, Postmaster Tools dashboards, API documentation, and provider policies before relying on thresholds or endpoints in future operational work.

## License

MIT

<!-- No secrets, OAuth tokens, or domain-specific credentials belong in this repository. -->

<!-- Sources:
https://support.google.com/mail/answer/81126
https://support.google.com/mail/answer/14229414
https://support.google.com/a/answer/9981691
https://developers.google.com/gmail/postmaster
https://developers.google.com/gmail/postmaster/reference/rest
-->
