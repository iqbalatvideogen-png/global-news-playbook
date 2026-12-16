---
name: global-news-playbook
description: >-
  Niche playbook for verified global news explainers on YouTube and Shorts: channel positioning, audience
  levels, content pillars, evergreen and breaking-topic methods, multi-source verification (wire services such
  as Reuters, AP, AFP, BBC; official statements; data portals; fact-checkers; image and video verification),
  fact vs analysis labelling, neutrality, attribution, a corrections policy, graphic-content and privacy rules,
  fast-turnaround mode, and routing to editorial, map and data styles. Script shape: what happened / why it
  matters / what we know vs don't / perspectives / what next. Use when the user says "news explainer",
  "explain this news story", "current events video", "world news channel", "breaking news Short", "explain the
  conflict/election/summit", "Vox-style news", "TLDR-style news". It composes sibling skills; it does not draw.
---

# Global News Explainer Playbook

A niche system for explaining world events quickly without getting them wrong. It sets the verification bar, the labelling of fact versus analysis, the neutrality and harm rules, the script shape for news, and which sibling styles carry maps, data and editorial graphics.

## When to use

- Planning a news-explainer channel, daily/weekly bulletin or Shorts line.
- Turning a developing or recent event into a verified explainer.
- Re-explaining a long-running story (a conflict, a trade dispute, an election system) as evergreen context.

## When not to use

- Historical stories with no live news angle: `cinematic-documentary-playbook`.
- Opinion or advocacy content: this playbook enforces neutrality; use `ultimate-explainer-playbook` and label it as commentary.
- Pure data stories without an event: `visual-capitalist-data-style` directly.

## Inputs

Ask once, batched:

1. Story or beat (region, topic) and the publish deadline (hours or days).
2. Format: Short (45-60 s), bulletin (3-6 min), deep explainer (8-15 min).
3. Audience level: N0 no background, N1 follows headlines, N2 informed, N3 specialist.
4. Language(s) and regions of the audience (affects which sources and legal regimes matter).
5. Voice choice (own voice or ElevenLabs with direction) and aspect(s).

## Workflow

1. **Position** (channel plans): archetype, ladder and pillars below; hand off to `channel-niche-strategy`. Gate: positioning approved.
2. **Series / slate.** `templates/series-plan.md`. Gate: slate approved.
3. **Story intake.** Write the one-line story and the deadline. Classify: BREAKING (< 24 h, facts moving), DEVELOPING (1-7 days), CONTEXT (evergreen). Gate: topic approved.
4. **Verification.** Run the two-source rule and the verification ladder below, logging in `templates/verification-log.md` copied to `research/verification-log.md`. Hand claims to `source-verification`. Gate: research direction approved, with the "what we don't know" list.
5. **Outline.** Five-part news structure with `story-architecture`. Each beat tagged FACT / ANALYSIS / CLAIM (attributed). Gate: outline approved.
6. **Script.** `retention-scriptwriting` with the neutrality rules; no hooks that overstate. Gate: script approved, including a legal/harm read (see rules).
7. **Voice sample.** `voiceover-direction`: measured, warm, no dramatic tags on casualty numbers. Gate: voice sample approved.
8. **Style + sample.** Route via table; 10-20 s sample (usually the map beat). Gate: style + sample approved.
9. **Build.** `storyboard-shot-planning`, scenes per style skill. Timestamp card "Information as of <date, time UTC>". Gate: first full scene approved.
10. **Final verification pass** within 2 hours of publish for BREAKING, 24 hours for DEVELOPING: re-check every number against the latest primary source.
11. **Finish and publish** with `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit` (sources list in description, corrections line).

## Method

### Channel positioning

| Archetype | Promise | Cadence |
| --- | --- | --- |
| The Daily Brief | "The 3 stories that matter today, verified" | Daily Shorts + weekly roundup |
| The Context Desk | "Why this keeps happening" | 1-2 deep explainers per week, evergreen-heavy |
| The Map Room | "Where it is and why geography matters" | Map-led explainers on conflicts, trade routes, elections |

### Audience ladder

N0 needs the who/where in the first 20 s and a locator map. N1 needs the new development and why now. N2 wants the competing explanations and numbers. N3 wants primary documents and what analysts disagree on. State assumptions early ("If you have not followed this, here is the 30-second version").

### Content pillars

1. Geopolitics and conflict. 2. Elections and governance. 3. Economy, trade and energy. 4. Climate and disasters. 5. Science, health and technology policy. 6. Explainers of systems (how sanctions work, how a UN vote works) that every news story reuses.

### Evergreen series ideas

1. How sanctions actually work, from listing to enforcement.
2. How the UN Security Council votes and what a veto does.
3. Shipping chokepoints and what closes them.
4. How elections are counted in a parliamentary vs presidential system.
5. What a central bank rate decision changes for a household.
6. How ceasefires are negotiated and monitored.
7. How to read an opinion poll and its margin of error.
8. Where a country's electricity comes from (repeatable per country).
9. How refugees and asylum are defined in international law.
10. What a sovereign default is and what happens next.
11. How disaster death tolls are counted and why they change.
12. What "satellite imagery shows" can and cannot prove.

### Finding timely topics

1. Scan wires (Reuters, AP, AFP) and two public broadcasters from different regions each morning.
2. Calendar: summits, elections, central bank meetings, court rulings, treaty deadlines (`topic-discovery` for scoring).
3. Prefer stories where explanation adds value: a mechanism, geography or history the headlines skip.
4. Skip stories you cannot verify by deadline; publish context instead ("what we know so far" is fine if clearly labelled).

### Research sources

| Source | Good for | Caution |
| --- | --- | --- |
| Reuters, AP, AFP | First facts, timelines, attributed quotes | Wires update; record time of each version |
| BBC, other public broadcasters across regions | Context, regional perspective | Compare framing across regions |
| Official statements (governments, ministries, militaries, UN bodies, courts) | What a party claims or decided | A party's claim is a claim: attribute it |
| Primary documents (laws, rulings, treaties, filings, budgets) | Exact wording | Quote precisely, link the document |
| Data portals (World Bank, IMF, OECD, UN data, national statistics offices, Our World in Data, ACLED, UNHCR) | Numbers, trends, comparisons | Check definitions, dates, revisions |
| Fact-checkers (IFCN signatories, e.g. AFP Fact Check, Full Fact, PolitiFact, Africa Check) | Debunks and claim histories | Cite their evidence, not just their verdict |
| Verification tools (reverse image search, InVID-WeVerify, metadata viewers, Sentinel Hub / Copernicus imagery, published OSINT methods) | Authenticating images, video and locations | Document each step; geolocation is evidence, not proof of who or why |

Details: `references/verification-and-ethics.md`.

### Verification ladder

1. **Two independent sources** for every factual claim, at least one primary or wire. "Independent" means not citing each other.
2. **Numbers**: take from the originating body, note date and definition; show a range when sources differ.
3. **Quotes**: from video, transcript or official text; never paraphrase inside quotation marks.
4. **Images/video**: earliest upload found, geolocated, chronolocated, source contacted or credited; otherwise do not use, or label "unverified" and say why it is shown.
5. **Claims by parties to a conflict**: always attributed ("X's ministry says ..."), never narrated as fact.

### Script structure

| Part | Share | Content |
| --- | --- | --- |
| What happened | 15-20 % | The verified event, when, where, who; locator map; time stamp |
| Why it matters | 20 % | Consequences, scale, who is affected |
| What we know vs don't | 20-25 % | Two columns on screen; open questions named |
| Perspectives | 20-25 % | Main parties' positions, each attributed, comparable airtime; expert analysis labelled ANALYSIS |
| What next | 10-15 % | Scheduled dates, scenarios framed as possibilities, what to watch |

Shorts: what happened (0-8 s) -> why it matters (8-25 s) -> one known / one unknown (25-40 s) -> what next (40-55 s). Hook with the clearest true fact, never a cliff-hanger that misleads.

### Style routing

| Video type | Primary | Combine with |
| --- | --- | --- |
| Conflict, borders, chokepoints, trade routes | `johnny-harris-style` | `visual-capitalist-data-style` for numbers |
| Policy or social story with documents and photos | `vox-style` | `kinetic-typography-style` for Shorts |
| Economy, elections, polls | `visual-capitalist-data-style` | `vox-style` |
| Disaster and climate mechanism | `kurzgesagt-style` (illustrative) | `johnny-harris-style` |
| Investigations, leaks, corruption | `lemmino-noir-style` | `fern-style` for reconstructed events (labelled) |
| Systems explainers (how a vote works) | `whiteboard-sketch-style` or `bytebytego-system-design-style` | `stickman-minimal-style` |
| History behind the story | `kings-and-generals-war-map-style` | `cinematic-documentary-playbook` |

Default news identity: background `#F4F1EA` (paper) or `#101418` (night edition), ink `#1B1F24`, accent `#C8102E` used only for the single key mark, secondary `#2F6690`, highlight `#FFD25A`; labels FACT `#2F6690`, ANALYSIS `#7A5C99`, CLAIM `#B26E00`, UNVERIFIED `#8A8A8A`. Timestamp card bottom-left, 26 px.

### Accuracy and ethics rules

1. **Neutrality**: describe parties with neutral, sourced terms; avoid loaded words unless quoting and attributed. Comparable airtime for main positions; do not create false balance with fringe claims against established evidence.
2. **Attribution**: every non-obvious fact has a named source on screen or in narration.
3. **Fact vs analysis**: label analysis and predictions; scenarios are "possible", not "likely", unless an attributed source says so.
4. **Corrections policy**: errors corrected publicly within 24 h: pinned comment, description note with what changed and when, and a re-upload or edit if the error is material. Never silently delete.
5. **Graphic content**: no gore, bodies or identifiable injured people; describe rather than show; use maps, diagrams or blurred, distant imagery with a warning card if images are essential.
6. **Privacy and safety**: do not identify minors, victims of sexual violence, or private individuals who became newsworthy by accident; do not reveal locations that endanger people.
7. **Legal**: respect court reporting restrictions, embargoes and defamation risk; when in doubt, cut the claim.
8. **AI imagery**: never use generated imagery that could pass as real footage of the event. Illustrations are clearly stylised and labelled "illustration".
9. **Numbers of dead and injured**: attributed, dated, ranged when sources differ; never rounded up for impact.

## Quality checklist

- [ ] Every factual claim has two independent sources in the verification log.
- [ ] "Information as of" timestamp shown and correct.
- [ ] Known / unknown section present with at least one named unknown.
- [ ] Each party's claims are attributed; analysis labelled.
- [ ] No graphic imagery; no identifiable vulnerable people; warning card if needed.
- [ ] Maps: borders and names follow a stated convention; disputed areas marked as disputed.
- [ ] All third-party media credited in `review/credits.md` with licence.
- [ ] Final number re-check done within the deadline window.
- [ ] Description includes sources and the corrections line.

## Common mistakes

- Treating the first report as final; early casualty figures and attributions often change.
- Quoting a party's figure as fact.
- Hooks that imply certainty the story lacks.
- Using a dramatic stock or AI image that viewers assume shows the event.
- Map errors: wrong borders, outdated names, disputed regions drawn as settled.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Sources conflict on a number | Show the range with both sources and dates; explain why they differ if known. |
| Deadline arrives before verification | Publish the CONTEXT version; hold the new claim. |
| Story changes after publish | Correction workflow; pinned update; follow-up Short if material. |
| Viewer accuses bias | Check against neutrality rules; respond with sources; correct if valid. |
| Only one source exists | Attribute explicitly ("according to X, which could not be independently verified"). |

## Works with

- Strategy and research: `channel-niche-strategy`, `topic-discovery`, `deep-topic-research`, `source-verification`, `story-architecture`.
- Writing and voice: `retention-scriptwriting`, `voiceover-direction`.
- Visuals: `johnny-harris-style`, `vox-style`, `visual-capitalist-data-style`, `lemmino-noir-style`, `fern-style`, `kings-and-generals-war-map-style`, `kurzgesagt-style`, `whiteboard-sketch-style`, `kinetic-typography-style`, `storyboard-shot-planning`.
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Files: `references/verification-and-ethics.md`, `templates/series-plan.md`, `templates/verification-log.md`, `examples/shipping-chokepoint-explainer.md`.
