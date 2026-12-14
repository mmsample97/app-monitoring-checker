# App Monitoring Checker

Check a live app for monitoring gaps, in plain words: would anyone know it is down, could anyone find why it broke, and could anyone bring it back?

Give Claude one live app, what it does, and who uses it, plus the evidence you have: uptime checks, alert settings, log samples, backup settings, or screenshots of your dashboards. Claude checks 20 monitoring items in 3 groups and marks each one Checked, Missing, or Not confirmed, with the evidence shown. If something cannot be verified, the report says so instead of guessing. It ends with a fix draft for owner review, never a live change by itself.

## The 3 groups

- **DETECT, 8 items:** uptime monitoring, health checks, error tracking, alerts that reach a phone, synthetic checks, SSL and domain expiry, resource alerts, and alert noise.
- **DIAGNOSE, 6 items:** structured logs, central logging, metrics dashboard, slow query log, deploy markers, and third party monitors.
- **RECOVER, 6 items:** one click rollback, feature flags, runbook, status page, backup restore test, and post mortem.

The monitoring bar is simple: someone knows within minutes, the alert reaches a phone, the cause is findable in one place, the last good version comes back fast, users are told on a status page, backups are tested, and every outage ends with a written lesson.

## Example prompts

1. "Check my app with app-monitoring-checker. It is a booking app for a small clinic, built with an AI agent, live for two months. Here is what we have set up so far."
2. "Our store app went down last night and nobody knew until morning. Run the monitoring check and tell me what to fix first."
3. "I am handing this app to a client on Friday. Check the monitoring and give me the gaps list in plain words."

## How to use it

1. Install the plugin.
2. Give Claude the app, what it does, and who uses it.
3. Paste the evidence you have. Short excerpts are enough.
4. Read the check, then the gaps, then the fix draft. Approve the first change before anything goes live.

Never paste real passwords, API keys, tokens, or customer records. Replace secrets with the word REDACTED, and paste only short log excerpts, not full logs.

## Read-only limits

- It checks and reports. It does not set up a monitor, change an alert, test a live app, or deploy anything without separate owner approval.
- It will not mark an item Checked without evidence pasted in the message.
- It will not invent a tool name, price, link, stat, partner, or result.
- A fix draft is not a promise of zero downtime, more users, or more money.

## Data handling

This plugin is instructions only. It collects no data, stores no data, and sends nothing to any outside service. It uses only what you share in your Claude conversation.

## Files

- `skills/app-monitoring-checker/SKILL.md` - the full skill: instructions, monitoring bar, 20 items in 3 groups, and fix draft format.
- `SKILL.md` - the same skill at the repository root, for AI agents that read a root skill file.

## Optional paid version

This free plugin gives the full monitoring check. A separate paid version adds a ready monitoring fix kit with templates, checklists, and a group by group fix guide:

- Agensi: https://www.agensi.io/skills/app-monitoring-checker
- PromptBase: https://promptbase.com/skill/appmonitoringchecker

## License

MIT - free to use and adapt. If you improve it, a credit is appreciated but not required.
