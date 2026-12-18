# ElevenLabs Voiceover Guide (`tech-motion-explainer`)

Rules for generating clean, copy-paste-ready ElevenLabs scripts for Bangla-first tech explainers, software updates, tool reviews, and comment-to-DM CTAs.

---

## 1. Output Contract (Zero-Friction Paste)

The final voiceover block delivered to the user MUST be:
- **A single plain-text block** ready to copy and paste directly into ElevenLabs.
- **Free of production metadata:** no `Scene 1`, `সিন ১`, `Host:`, `VO:`, timestamps, markdown tables, or camera instructions.
- **Punctuation-driven:** use commas, em-dashes (`—`), ellipses (`...`), and short sentences to control breath and cadence alongside bracketed cues.

---

## 2. Approved Bracketed Vocal Tags

Use square brackets only for delivery/pacing cues. Keep tags sparse (roughly 1 every 1–3 sentences) so the model does not over-act or read tags inconsistently.

| Category | Exact Tags | When to Use |
| :--- | :--- | :--- |
| **Opening & Hooks** | `[hook]`, `[curious]`, `[energetic]`, `[urgent]` | First 0–5 seconds, surprising software updates, bold claims |
| **Explanation & Clarity** | `[clear]`, `[calm]`, `[informative]`, `[confident]` | Core walkthroughs, architecture notes, feature comparisons |
| **Emphasis & Contrast** | `[emphasis]`, `[matter-of-fact]`, `[skeptical]` | `Free` vs. `Paid` tiers, hidden limits, gotchas |
| **Pacing & Breath** | `[short pause]`, `[beat]`, `[slower]`, `[faster]` | Before revealing a tool name, switching sections, or tightening an outro |
| **Sign-Off & CTA** | `[upbeat]`, `[direct]`, `[warm]` | Comment-keyword prompts, follow/save reminders |

> **Fallback rule:** If a specific ElevenLabs voice ignores an expressive tag, keep the bracketed cue minimal (`[short pause]`, `[emphasis]`, `[clear]`) and rely on sentence length and punctuation.

---

## 3. Bangla + English Pronunciation & Code-Switching Rules

Tech videos in Bangladesh naturally mix Bangla grammar with English product names. Normalize tricky tokens before outputting the script:

1. **Product & Brand Names:** Keep official casing (`GitHub`, `Supabase`, `Claude`, `ChatGPT`, `Remotion`, `FFmpeg`). If a tool name is commonly misread, add a phonetic hint in the *director's note outside the paste block*—never inside the paste block.
2. **Acronyms & Abbreviations:**
   - Spell out when spoken as letters (`API` -> `এপিআই`, `CLI` -> `সিএলআই`, `UI` -> `ইউআই`, `SDK` -> `এসডিকে`, `DM` -> `ডিএম`).
   - Keep pronounceable terms as-is (`JSON`, `SaaS`, `HUD`).
3. **URLs & Handles:** Never read full `https://` strings or long tracking slugs. Say the domain or refer to the on-screen card (`ওয়েবসাইটের লিংক স্ক্রিনে দেওয়া আছে`).
4. **Numbers, Pricing & Units:**
   - Write currency and tiers naturally (`ফ্রি প্ল্যান`, `পেইড টিয়ার`, `মাসে ২০ ডলার`, `১০০ রিকোয়েস্ট`).
   - Avoid raw symbols mid-sentence where they stall synthesis (`~` -> `প্রায়`, `/` -> `অথবা` when spoken).
5. **Comment Keywords (CTAs):** Isolate exact trigger words with punctuation or quotes so viewers and TTS both distinguish them (`TOOL`, `GUIDE`, `PROMPT`).

---

## 4. Placement Rules for Hooks, Extras & CTAs

- **Hook (0–3s):** Lead with tension, a concrete shift, or the cost of ignoring the update.
- **Extras / Disclaimers:** Place sponsorships or caveats at natural section breaks—never buried inside a fast technical step.
- **Comment-to-DM / Keyword CTA:** State the exact keyword once clearly near the end, paired with the follow/save cue:
  - Example shape: `[direct] সরাসরি লিংক পেতে নিচে কমেন্টে TOOL লিখুন, আর এমন আপডেটের জন্য ফলো দিয়ে রাখুন।`

---

## 5. Pre-Delivery QA Checklist

Before handing the voiceover to the user, verify all 7 checks:

- [ ] **No scene/speaker labels:** Zero `Scene`, `সিন`, `Narrator:`, or timestamps inside the paste block.
- [ ] **No visual directions:** Zero `[zoom in]`, `[fade]`, or B-roll notes inside the paste block.
- [ ] **Tag hygiene:** Only approved `[...]` vocal/pacing tags; no unclosed brackets.
- [ ] **Acronym check:** Technical acronyms are either standard or explicitly normalized for TTS.
- [ ] **No raw URLs:** No `https://` dump in spoken lines.
- [ ] **Keyword match:** The spoken comment/DM keyword matches the on-screen CTA badge in Phase 5.
- [ ] **Length sanity:** Word count fits the target duration (roughly 125–155 words/min for Bangla tech narration, faster for 9:16 shorts).