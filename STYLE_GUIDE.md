# UK Emergency Guides — Plain English Style Guide

These rules keep every guide fast to scan, easy to follow under stress, and consistent across the repository. They draw on three canonical UK standards:

- **GOV.UK Content Design & Style Guide** — active voice, front-loading, short sentences, British English, sentence case headings.
- **NHS Service Manual — Content Style Guide** — reading age of 9 to 11, plain English before clinical terms, clear action lists, accessible formatting.
- **Plain English Campaign & UK emergency comms principles** — action first, concrete thresholds, zero filler.

---

## 1. Titles & Summaries

- **Titles**: Use 2 to 5 everyday words. Avoid subtitles, colons, and technical jargon.
  - Good: `First Aid & CPR`, `House Fire & Smoke`, `Power Cuts`, `Safe Drinking Water`.
  - Avoid: `Top Life-Saving First Aid Protocols`, `Marauding Terror Attack & Catastrophic Bleeding`.
- **Summaries**: Write one short, concrete, plain-English sentence in the `summary` frontmatter field.

## 2. Voice, Tone & Vocabulary

- **Active voice and imperative verbs first**: Tell the reader what to do directly.
  - Good: `Turn off the gas at the meter.`
  - Avoid: `The gas should be turned off at the meter.`
- **Speak directly**: Use `you` and `your`.
- **Short sentences**: Aim for 20 words or fewer. Keep one idea per sentence.
- **Reading age 9 to 11**: Use everyday British English (`centre`, `litre`, `metre`, `diarrhoea`, `torch`, `stopcock`, `lift`, `A&E`, `GP`).
- **Explain unavoidable terms**: Put the plain-English term first, followed by the medical or technical term in brackets if needed (for example, `low blood sugar (hypoglycaemia)` or `fuse box (consumer unit)`).
- **Zero filler**: Cut phrases like `please note`, `it is important to`, `ensure that`, `in the event of`, and `should you need to`.
- **Calm, factual tone**: Give clear instructions without metaphors, exclamation marks (except quoted shouts like `"FIRE!"`), or unnecessary politeness.

## 3. Zero UX Speak

- Never use the words `card` or `cards` in headings, body copy, or callouts.
- When linking to another guide, use `See also`, `Related information`, or the topic name directly:
  - Good: `See [[first-aid-lifesaving|First Aid & CPR]].`
  - Avoid: `See the First Aid card.`

## 4. Structure Under Stress

- **Front-load critical actions**: Put life-saving steps and fatal `Do not` warnings at the top of each guide and section.
- **Use numbered lists for steps in order**: Start each step with a capital letter and an action verb.
- **Use bulleted lists for signs, checklists, or options**: Keep bullets short and scannable.
- **Use short tables for thresholds and comparisons**: Ideal for hold times, radio frequencies, or `Do / Never do` rules.
- **Give concrete numbers and thresholds**: Use digits (`5 minutes`, `20 minutes`, `15 cm`, `10 metres`, `2 drops per litre`, `under 1 year`).
- **Sentence case for body headings**: Capitalise only the first word, proper nouns, and standard acronyms (`## 1. Before water enters your home`, `## 3. Adult, child and baby CPR`).

## 5. Formatting, Links & Emergency Numbers

- **Bold all UK emergency numbers** in body text so the site builder auto-links them to `tel:`:
  - `**999**`, `**112**`, `**111**`, `**105**`, `**101**`, `**116 123**`, `**0800 111 999**`, `**0345 988 1188**`, `**0300 2000 100**`, `**0800 80 70 60**`, `**0800 789 321**`.
- **Use bold sparingly**: Highlight key verbs, warnings (`**Do not**`), and thresholds. Never bold whole paragraphs.
- **Avoid italics for emphasis**: Reserve italics only for quoted speech or Latin names (such as *Cryptosporidium*).
- **Keep wikilinks valid**: Use `[[filename|Guide Title]]` or `[[filename#heading-slug|Section]]`. Update anchor slugs whenever a linked heading changes.

## 6. Frontmatter & Safety Integrity

- Keep all filenames (`*.md`), YAML frontmatter keys, `priority` values, and search `keywords` intact.
- Never drop clinical rules, UK emergency numbers, age/dose limits, or safety warnings during copy edits.
