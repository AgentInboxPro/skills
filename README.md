# AgentInboxPro Skills

Free AI agent skills from [AgentInboxPro](https://agentinbox.pro). Give your agent a domain, a website, and email.

## Skills Index

| Skill | What it does | Install / Source |
| --- | --- | --- |
| [Weekly AI Usage Projection](skills/weekly-ai-usage-projection/SKILL.md) | Charts weekly usage for any AI plan with a weekly limit, then projects dead time or extra room with the UP v3 formula. | [`skills/weekly-ai-usage-projection/SKILL.md`](skills/weekly-ai-usage-projection/SKILL.md) |

## How to use a skill

Copy `skills/<skill-name>/SKILL.md` into your agent's skills folder, or point the agent at that file and ask it to follow the skill. Each skill is self-contained. Instructions live in `SKILL.md`, and example images (when a skill has them) live in `assets/` next to it.

To add a skill later, add one row to the index and one `<details>` block under Skill Previews. Leave new blocks collapsed.

## Skill Previews

<details open>
<summary><strong>Weekly AI Usage Projection</strong></summary>

Two-panel weekly charts. The left panel is usage since the last reset. The right panel is the whole week budget: even pace, safe pace, and red dead time, blue extra room, or a note that projection starts after 24 hours of data.

**Grok Bot.** 77.0% used, 22h extra.

![Grok Bot weekly usage chart: 77.0% used, 22h extra](skills/weekly-ai-usage-projection/assets/grok-bot-usage.png)

**Claude.** 51.0% used, 1.2d extra.

![Claude weekly usage chart: 51.0% used, 1.2d extra](skills/weekly-ai-usage-projection/assets/claude-usage.png)

**Claude, dead time.** 26.0% used a day in at 25.3%/day, which runs out Friday and leaves 3.1d dead time before reset.

![Claude weekly usage chart: 26.0% used, 3.1d dead time](skills/weekly-ai-usage-projection/assets/claude-dead-time-usage.png)

**ChatGPT / Codex.** 2.0% used, under the 24h projection gate.

![ChatGPT/Codex weekly usage chart: 2.0% used, under-24h projection gate](skills/weekly-ai-usage-projection/assets/chatgpt-codex-usage.png)

</details>
