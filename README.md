# uk-emergency-cards

Canonical UK emergency action cards in Markdown with YAML frontmatter, designed for offline rendering with [offline-kit-builder](https://github.com/marcelkornblum/offline-kit-builder).

## Source Hierarchy & Single-Source Rule

Each topic has **one canonical card** to prevent conflicting instructions under stress, following UK official guidance:

1. **Counter Terrorism Policing / CitizenAID** (marauding attacks & catastrophic bleeding)
2. **NHS / St John Ambulance** (life-saving first aid & medical emergencies)
3. **GOV.UK Prepare / Food Standards Agency / UKHSA / Environment Agency / BBC** (utilities, food, water, weather, CBRN, broadcasts)
4. **World Health Organization (WHO)** (psychological first aid)

## Card Ordering

Cards carry an integer `priority` field ordered by **UK household likelihood first** (everyday utility outages and first aid at the top; low-likelihood high-impact incidents at the bottom), while preserving each card's `urgency` badge (`critical`, `high`, `standard`).

## Building

```bash
/path/to/offline-kit-builder/build_site.py \
  --source ./cards \
  --output ./dist \
  --mode cards
```

## Disclaimer

These cards are concise offline summaries of publicly available official UK guidance. They are provided for preparedness and educational use only and do not replace professional medical, emergency, or legal advice. Always call **999** in a life-threatening emergency.
