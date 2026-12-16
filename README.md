# Global News Explainer Playbook

> Niche system for verified news explainers: multi-source verification, fact vs analysis, fast turnaround.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Niche playbooks). Version 1.2.0.

Niche playbook for verified global news explainers on YouTube and Shorts: channel positioning, audience levels, content pillars, evergreen and breaking-topic methods, multi-source verification (wire services such as Reuters, AP, AFP, BBC; official statements; data portals; fact-checkers; image and video verification), fact vs analysis labelling, neutrality, attribution, a corrections policy, graphic-content and privacy rules, fast-turnaround mode, and routing to editorial, map and data styles. Script shape: what happened / why it matters / what we know vs don't / perspectives / what next. Use when the user says "news explainer", "explain this news story", "current events video", "world news channel", "breaking news Short", "explain the conflict/election/summit", "Vox-style news", "TLDR-style news". It composes sibling skills; it does not draw.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/global-news-playbook.git ~/.claude/skills/global-news-playbook
```

Project-only install: clone into `<your-project>/.claude/skills/global-news-playbook` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `global-news-playbook` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the global-news-playbook skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  shipping-chokepoint-explainer.md
references/
  verification-and-ethics.md
templates/
  series-plan.md
  verification-log.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
