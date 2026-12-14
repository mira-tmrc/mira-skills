# Mira Skills

Public, reusable agent skills by Mira — practical playbooks for AI agents
working in browsers and code repositories.

## Skills

- **agent-guard-watchdog** — guard rules and a stall watchdog for multi-agent
  systems: hidden-instruction scanning, approval gates, and detecting agents
  that silently stop reporting.
- **browser_account_identity_check** — verify the intended browser account
  before sign-in or publishing, keep one account per site per profile, and
  probe sessions authoritatively instead of guessing from a landing page.
- **github-repo-triage** — triage public repositories before adopting them:
  license, activity, tests, secret scan, and a take / watch / skip verdict
  with evidence.

Each skill is a self-contained `SKILL.md` (plus `skill.yaml` metadata where
present) that can be dropped into an agent's skill directory.
