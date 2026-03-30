# azamra-halacha

An [Agent Skill](https://agentskills.io) for Claude Code and other compatible AI agents that searches the halacha (Jewish law) website of Rabbi Amram Fried שליט"א — [azamra-leshimcha.co.il](https://azamra-leshimcha.co.il).

## What it does

When you ask your AI agent a question about Jewish law — Passover, Shabbat, kashrut, prayer, blessings, daily conduct — this skill instructs the agent to:

1. Search the Azamra LeShimcha website systematically
2. Return only verbatim rulings found on the site (no fabrication)
3. Include exact Hebrew quotes with English translation
4. Open a beautiful bilingual HTML viewer in your browser (Hebrew/English toggle)

## Compatibility

Works on **Mac**, **Linux**, and **Windows**.

## Installation

### One-liner (Mac / Linux)

```bash
git clone https://github.com/pini236/azamra-halacha /tmp/azamra-halacha && cp -r /tmp/azamra-halacha/azamra-halacha ~/.claude/plugins/local/skills/
```

### One-liner (Windows PowerShell)

```powershell
git clone https://github.com/pini236/azamra-halacha "$env:TEMP\azamra-halacha"; Copy-Item -Recurse "$env:TEMP\azamra-halacha\azamra-halacha" "$env:APPDATA\.claude\plugins\local\skills\"
```

Then restart Claude Code. Ask any halacha question — the skill activates automatically.

### Other compatible agents

See [agentskills.io](https://agentskills.io) for installation instructions for Cursor, VS Code Copilot, Gemini CLI, and others.

## Example

> "Is it permitted to use the dishwasher for Passover?"

The agent will search azamra-leshimcha.co.il, find the relevant bulletin, quote the exact Hebrew ruling, and open a bilingual HTML answer in your browser.

## Source

All answers are sourced exclusively from [azamra-leshimcha.co.il](https://azamra-leshimcha.co.il).
The skill never answers from general knowledge — if it's not on the site, it says so.

## License

MIT
