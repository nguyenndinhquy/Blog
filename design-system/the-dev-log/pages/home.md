# Home — page override

**Overrides Master:** landing pattern and section order. Colors, type, spacing stay with Master (plus Master typography override).

## Pattern

Use **Portfolio Grid** (hero + proof), not scroll-driven storytelling.

Section order:

1. Intro hook — name/role, one-line value, primary CTA to projects
2. Project grid — three case studies (proof first)
3. Focus pillars — pipeline / model / quality
4. Roadmap — honest DE path
5. Climax CTA — email + profile

Do not add GSAP. Hero may use a 300–400ms CSS fade; disable under `prefers-reduced-motion`. Keep DOM fully readable without JS.

## CTA

- One primary CTA in the hero: **View projects**
- Secondary: Profile
- End-of-page primary: **Email**

## Layout

Centered, minimal (variance 3). No decorative gradients. Hairline borders, 4px radius, Swiss numbering on cards.
