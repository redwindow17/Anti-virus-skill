# Anti-Virus Agent Skill

A reusable Agent Skill for Windows threat triage and security checks.

## What this skill does

This skill guides an AI agent to inspect a Windows machine for common compromise indicators:

- Suspicious running processes and remote access tools
- Active established network connections
- Startup and persistence locations (startup commands and scheduled tasks)
- Local user account anomalies and hosts file tampering
- Recent high-risk files in Downloads and Temp folders

## File included

- `anti-virus-skill.instructions.md`: Main skill instruction file.

## How to use

1. Add the skill file to your agent's skills/instructions folder.
2. Ask your agent to run a security triage prompt, for example:
   - "Check my system for suspicious files, applications, and potential hacking indicators."
3. Review findings under:
   - High Risk
   - Suspicious
   - Informational
   - Recommended Actions

## Safety notes

- This skill is a triage helper, not a full antivirus engine.
- Always validate suspicious findings before deleting files or uninstalling apps.
- If confirmed compromise is found, disconnect from network and run enterprise-grade AV/EDR scans.
