# News Verification and Ethics: Procedures

## A. Source hierarchy

1. Primary: the document, dataset, recording or official statement itself.
2. Wire and established newsrooms with public corrections policies.
3. Specialist outlets and academic experts (named, with affiliation).
4. Social media posts: leads only, until verified.

Record for each source: publisher, author, URL, publication time, time you accessed it, version or update note.

## B. Claim workflow

```
claim -> classify (FACT / CLAIM by party / ANALYSIS / PREDICTION)
      -> find originating source -> find independent confirmation
      -> record in verification log -> decide wording (assert / attribute / omit)
```

Wording rules:
- Assert only FACT with two independent sources.
- Attribute CLAIM: "<party> says", "<ministry> said in a statement on <date>".
- Label ANALYSIS with the analyst's name and role.
- PREDICTION only from named sources, framed as a possibility.

## C. Image and video verification steps

1. Provenance: reverse image search (several engines); find the earliest upload; note uploader and time.
2. Metadata: read if present, but treat it as easily altered.
3. Geolocation: match landmarks, road layout, terrain against maps and satellite imagery; record coordinates and the matched features.
4. Chronolocation: shadows, weather records, known events in frame.
5. Content: is it what the caption claims? Old footage recirculated is the most common error.
6. Permission and credit: contact the owner when possible; credit and licence in `review/credits.md`.
7. Decision: VERIFIED / PARTLY VERIFIED (state what) / UNVERIFIED (do not use, or use labelled with reason).

## D. Satellite imagery

- Free sources: Copernicus Sentinel (via official browsers), NASA Worldview, Landsat. Note resolution (10 m Sentinel-2 cannot show vehicles).
- Commercial imagery requires licence; credit exactly as the provider asks.
- Imagery shows change, not intent or responsibility.

## E. Numbers

- Keep the definition with the number (e.g. "displaced" vs "refugees", nominal vs real).
- Record the date of the figure, not only the date of the article.
- Show ranges where credible sources differ; never average different definitions.
- Per-capita and inflation adjustment: state base year and source.

## F. Maps

- State the border convention used (e.g. de facto control lines, internationally recognised boundaries) and mark disputed areas.
- Use the place-name convention of your house style and note alternates for disputed names.
- Control maps change daily: timestamp and source every control layer.

## G. Harm minimisation

- Graphic content: describe instead of show. If an image is essential for understanding, use a distant or blurred version with a 2 s warning card.
- Do not show identifiable faces of victims, detainees, minors or people at risk without informed consent; blur by default.
- Do not reveal precise locations of shelters or vulnerable people.
- Suicide, terrorism and mass-violence coverage: avoid naming perpetrators in titles, avoid method detail, add support resources when relevant.

## H. Legal checks (non-exhaustive, not legal advice)

- Defamation: allegations against named people need strong sourcing and the person's response or a note that they were contacted or did not respond.
- Active court cases: follow reporting restrictions in the relevant jurisdiction.
- Embargoes: respect them.
- Copyright: news footage is not free to use; rely on licensed, public-domain or fair-use analysis with care, and log decisions.

## I. Corrections log format

```
## Corrections
- <YYYY-MM-DD HH:MM UTC> At 03:12 we said <wrong>. The correct figure is <right> (source). Updated captions and pinned comment.
```

## J. Fast-turnaround mode (BREAKING)

- T+0-30 min: one-line story, list of confirmed facts only, list of unknowns.
- T+30-90 min: script from confirmed facts; map beat; timestamp card.
- T+90-120 min: final re-check, publish Short or bulletin labelled "What we know so far".
- Follow-up within 24-48 h with a CONTEXT explainer.
