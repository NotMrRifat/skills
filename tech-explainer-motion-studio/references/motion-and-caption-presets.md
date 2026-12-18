# Motion & Caption Presets (`tech-motion-explainer`)

Default technical presets so agents do not improvise weak transitions, static cards, or inconsistent captions across runs.

---

## 1. Aspect Ratio & Canvas Specs

| Format | Resolution | FPS | Safe Margins (L / R / T / B) | Primary Use |
| :--- | :--- | :--- | :--- | :--- |
| **Reel / Shorts (9:16)** | `1080x1920` | `30` or `60` | `80px / 80px / 220px / 320px` | TikTok, Reels, Shorts (avoid bottom CTA & top handle overlap) |
| **Long-Form (16:9)** | `1920x1080` | `30` or `60` | `96px / 96px / 72px / 110px` | YouTube tutorials, software updates, deep reviews |

---

## 2. Visual Styles (Auto-Select Rules)

1. **Clean SaaS Motion**
   - Best for: Web apps, AI tools, pricing breakdowns (`Free` vs `Paid`), onboarding flows.
   - Mechanics: Soft layered cards, subtle drop shadows, spring-eased UI reveals, animated pricing badges, cursor click ripples.
2. **Dark Terminal / HUD**
   - Best for: Dev tools, CLI updates, API releases, GitHub changelogs, security notes.
   - Mechanics: Monospace syntax highlights, typing cursors, diff highlights (`+` / `-`), scanline/grid parallax, callout brackets.
3. **Isometric Tech Stack**
   - Best for: System architecture, integrations, multi-step pipelines, how data moves.
   - Mechanics: Depth-sorted layers, glowing data packets along Bezier paths, isometric camera push-ins.
4. **Split-Screen Explainer**
   - Best for: Before/after comparisons, live UI walkthroughs + spoken takeaways.
   - Mechanics: 65/35 or 70/30 dynamic split, synchronized highlight boxes, smooth focus handoff.

---

## 3. Motion Choreography Rules (Anti-Slideshow)

- **Camera Motion:** Every shot longer than 2.5s must have at least one subtle camera move (slow push-in `1.00 -> 1.07`, pan, or parallax drift).
- **Easing Curves:**
  - UI entrances: `cubic-bezier(0.22, 1, 0.36, 1)` or spring (`damping: 18, stiffness: 180`).
  - Exits / wipes: `cubic-bezier(0.4, 0, 1, 1)` (fast, clean).
- **Pacing Beats:**
  - Hook (0–3s): Immediate kinetic headline + high-contrast visual anchor.
  - Concept / Demo: Highlight the exact UI zone being spoken about; dim unrelated areas (`opacity: 0.45`).
  - Pricing (`Free` vs `Paid`): Side-by-side comparison cards with animated tier pill & limit callouts.
  - CTA / Comment Keyword: Clear badge showing the exact keyword (e.g., `TOOL`) + follow/save cue without blocking the final frame.
- **Micro-SFX Cues (Optional Layer):** Soft whoosh on panel slide, subtle tick on list reveal, crisp pop on badge lock (keep `-24dB` to `-18dB` below voiceover).

---

## 4. Caption Styles

| Preset | Behavior | Best For |
| :--- | :--- | :--- |
| **Kinetic Word-Pop** | 2–4 words per chunk; active word scales/highlights | 9:16 Reels/Shorts |
| **Highlight Box** | Phrase box with accent pill behind key tech terms | Tutorials & feature breakdowns |
| **Minimal Lower-Third** | Clean 1–2 line subtitle bar, high legibility | 16:9 Long-form & documentation |
| **None** | Captions off (burn-in skipped) | Raw UI/dev showcase |

### Caption Sync & Safety
- Keep audio loudness normalized around `-14 LUFS` (or `-16 LUFS` target) before aligning word timestamps.
- Break lines at natural Bangla/English phrase boundaries—never split a keyword or URL mid-token.
- Keep `Free` / `Paid` tags and CTA keywords in a distinct accent color.

---

## 5. Asset Acquisition Rules

- **Official Logos / Marks:** Always fetch real assets first (`SVG` or high-res `PNG` with transparent background). Never generate fake brand logos.
- **User Media:** Prioritize uploaded clips/screenshots; pad missing transitions with kinetic UI plates rather than stretching low-res stills.
- **Link & CTA Cards:** Render clean URL pills (shortened display text if long) and match the exact keyword requested in Phase 2/3.

---

## 6. Render Handover Defaults (Remotion / FFmpeg)

- **Audio Lock:** Treat the ElevenLabs audio track as the master clock; derive scene durations from actual audio segment boundaries.
- **FFmpeg Baseline (H.264 / AAC):**
  - Video: `libx264`, `-crf 18`, `-pix_fmt yuv420p`
  - Audio: `aac`, `-b:a 192k`, `-ar 48000`