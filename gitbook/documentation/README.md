# OboeLib Technical Reference: French Conservatoire Fingering, Trill Mechanics & Reed Standards

OboeLib documents all 36 chromatic fingerings from Bb3 (233.08 Hz) to A6 (1760.00 Hz) on the French Conservatoire system (*Système 6 bis*), eight dedicated orchestral trill mechanisms, and millimeter-level American long-scrape versus European short-scrape oboe reed profiles. All data is freely accessible without registration or paywalls.

## Why Static Raster Charts Fail Practicing Oboists

Traditional woodwind fingering charts distribute key combinations as flattened bitmaps or scanned PDF back-pages. That format breaks down on three practical tasks that Conservatory students and orchestral oboists face daily:

1. **Register transition rules are omitted.** On the oboe, the left-hand index key changes behavior across three distinct acoustic states: fully sealed (`Bb3–C5`), rolled half-hole (`Db5`, `D5`, `Eb5`), and vented via dedicated 1st, 2nd, or 3rd octave mechanisms (`E5–A6`). Static dots rarely clarify whether the player should roll downward or lift the finger.
2. **Contextual alternate routing is invisible.** Choosing between Regular F, Left-Hand F, and Forked F on `F4` and `F5` depends strictly on the adjacent pitches (`D`, `Eb`, or `Db`), not on preference alone. Sliding the right ring finger between `Eb` and `F` creates audible mechanical blips above moderate tempos.
3. **Trill levers require independent finger notation.** A written trill between `C5` and `D5` or `C#5` and `D5` does not repeat the standard half-hole fingering; it holds an anchor grip and oscillates dedicated upper-joint side levers (`Tr1` or `Tr2`).

## Core Reference Modules

Every technical specification in this documentation maps directly to an interactive browser module on [OboeLib](https://oboelib.com):

| Reference Module | Scope & Acoustic Coverage | Live Interactive Tool |
| :--- | :--- | :--- |
| **36-Note Fingering Matrix** | Chromatic `Bb3` (233.08 Hz) through `A6` (1760.00 Hz), half-hole states, 3 octave keys, Regular/Left/Forked F alternates | [oboe fingering chart](https://oboelib.com/fingering) |
| **Orchestral Trill Workbench** | 8 semitone and whole-tone Conservatoire trills (`Tr1`, `Tr2`, Side `Bb`, articulated `RH 1`, pinky `Eb`/`G#`) | [oboe trill chart](https://oboelib.com/trill-chart) |
| **Reed Scrape Morphology** | Tabuteau American long scrape (`10.5 mm`, seamless) vs. European short scrape (`6.8 mm`, stepped shoulder) | [American vs. European oboe reed scrape guide](https://oboelib.com/schools/american-vs-european) |
| **5-Zone Reed Clinic** | Tip, heart, spine, back, and `47 mm` staple diagnostics across French, German, and North American tuning norms | [OboeLib Reed Doctor](https://oboelib.com/reed-doctor) |

## Regional Concert Pitch & Acoustic Conventions

Oboe reed geometry and key venting interact closely with orchestral concert pitch standards:

- **North America (US / Canada):** Symphonic orchestras standardize on `A4 = 440 Hz`, paired predominantly with the American long-scrape reed (`10.0–11.5 mm` scrape length, bark removed forward of the tie thread) and a deep double-lip embouchure cushion.
- **Central Europe (Germany / Austria / France):** Orchestras typically tune to `A4 = 442–443 Hz`, favoring the European short-scrape profile (`6.8–7.8 mm` scrape length with a defined 90-degree shoulder step retaining natural cane bark for structural stiffness).
- **East Asia (Japan / Mainland China):** Major symphony orchestras and national wind ensembles standardize on `A4 = 442 Hz` (with school wind bands ranging `440–442 Hz`), using European or hybrid short-scrape setups.

## Machine-Readable Interface & Open Specifications

In addition to browser-based SVG key visualizers and printable A4 reference sheets, OboeLib exposes a stateless, read-only Model Context Protocol (`MCP`) server (streamable HTTP at `/api/mcp`) and an open-source CLI (`npx oboelib-cli`) covering fingering lookup, Left-F versus Forked-F decision routing, trill lever queries, and reed response diagnostics.

## Structure of This Reference

- **[36-Note Chromatic Register Mechanics (Bb3–A6)](fingering-register-mechanics.md)** — Register impedance zones, half-hole aperture control, 1st/2nd/3rd octave vent boundaries, and the Left-F vs. Forked-F rulebook.
- **[Conservatoire Trill Mechanics & Dedicated Levers](conservatoire-trill-mechanics.md)** — Complete lever mapping, shaking-finger assignments, and articulation notes for eight orchestral trills.
- **[American Long Scrape vs. European Short Scrape](american-vs-european-reed-scrapes.md)** — Micrometer thickness tables across Tip, Heart, Spine, and Back plus historical Conservatoire milestones from Guillaume Triébert to François Lorée and Georges Gillet.

> **Editorial Note:** Reference specifications are curated for educational study and rehearsal verification. Because individual instruments (F.Lorée, Marigaux, Buffet Crampon, Yamaha) vary in bridge regulation and bore aging, always confirm altissimo and harmonic fingerings with a calibrated concert tuner (`440 Hz` or `442 Hz`) on your own reed and staple.
