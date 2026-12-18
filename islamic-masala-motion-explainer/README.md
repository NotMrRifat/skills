# Islamic Masala Motion Explainer

> A guided AI production skill for creating engaging, source-grounded
> Islamic masala and fiqh explainer videos with professional
> motion-graphics direction.

## Overview

**Islamic Masala Motion Explainer** is an AI workflow skill for planning
and producing educational videos that explain Islamic rulings, masala,
fiqh questions, worship practices, common misunderstandings, and related
topics.

It is designed for creators who want more than a narrated slideshow. Its
creative goal is to combine accurate Islamic educational content with
clear storytelling, carefully art-directed visuals, purposeful
object-level animation, readable Bangla typography, and platform-ready
publishing assets.

The skill acts as a coordinated production assistant across the main
stages of video creation: topic selection, research, scripting,
voice-over preparation, audio-aware planning, visual direction,
storyboard development, animation prompting, quality review, and
publishing preparation.

This README explains the skill's purpose, intended behaviour, production
philosophy, expected outputs, usage, and boundaries. The detailed
instructions that govern the AI's actual step-by-step behaviour live in
`SKILL.md`.

## What this skill is for

Use this skill when you want to create an explainer video about subjects
such as:

-   A specific Islamic masala or practical religious question.
-   A fiqh ruling, condition, exception, or difference of scholarly
    opinion.
-   How to perform or understand a worship-related practice.
-   Common mistakes or misunderstandings about an Islamic topic.
-   A question-and-answer explainer based on reliable Islamic sources.
-   A connected educational series in which each episode explains one
    part of a larger subject.

The skill is focused on **explanatory educational videos**. It is not
primarily intended for fictional Islamic stories, nasheed production,
general motivational content, or unrelated comedy/entertainment videos.

## Creative direction and motion-graphics standard

The target is a polished, modern, mobile-friendly explainer-video
experience. The visual reference supplied during the skill's creation
demonstrates one possible direction: restrained Islamic geometric
patterns, soft or pastel backgrounds, clear titles, highlighted
keywords, numbered cards, question-and-answer panels, informative icons,
chapter labels, and progress indicators.

That reference is a starting point, not a fixed template. The skill
should be able to create a more developed visual language appropriate to
the subject, audience, platform, and creator's preferences.

### Motion is not a slideshow

A central production requirement is the distinction between **actual
designed animation** and a sequence of static images.

A static image with a slow zoom, shake, pan, or scale change is not
sufficient on its own to meet the intended motion standard. The visual
elements should perform meaningful actions that help explain the
narration.

Examples of intended motion behaviours include:

-   Individual cards assembling into a structured layout.
-   Numbered steps appearing or drawing on in sequence.
-   Lines tracing connections between concepts.
-   A mask revealing a keyword or highlighted phrase.
-   An icon changing state to demonstrate a condition or outcome.
-   Multiple depth layers moving at different rates to create parallax.
-   Diagrams building progressively as the narrator explains them.
-   Objects entering, interacting, transforming, responding, and
    exiting.
-   Comparison panels resolving into a clear visual conclusion.
-   Progress indicators advancing in sync with the explanation.
-   Typography moving, rearranging, or emphasizing selected words with
    deliberate timing.

Animation should use intentional staging, anticipation, action,
follow-through, and settle. Not everything should move at once. Motion
must support comprehension rather than become decoration.

### Visual language

The skill may propose and customize:

-   Clean educational motion graphics.
-   Premium editorial layouts.
-   Cinematic 2D or layered 2.5D compositions.
-   Minimal infographic systems.
-   Islamic geometric motifs used selectively.
-   Animated title cards, labels, callouts, diagrams, icons, and chapter
    markers.
-   Carefully controlled transitions, camera movement, depth, lighting,
    and texture.

The chosen style is not locked to one palette or layout. The user can
specify brand colours, typography, visual references, aspect ratio, text
density, character use, and other creative preferences.

### Bangla-first readability

The workflow is suitable for Bangla narration and Bangla on-screen text,
while allowing English or mixed-language output. Text should remain
readable on a phone, use a clear hierarchy, and fit platform-safe areas.

Important Bangla wording should be typeset and checked in the editing
stage rather than trusted to an image-generation model that may misspell
text. The workflow should favour clean visual assets with space reserved
for accurate typography when appropriate.

## How the skill works

The skill follows a guided production workflow. It should ask for
decisions progressively instead of overwhelming the creator with a long
questionnaire at the start. The creator may answer naturally, skip
optional preferences, or ask the AI to choose sensible defaults.

The broad workflow is:

1.  **Choose a topic** --- the creator supplies a masala or asks the AI
    for a small set of video-worthy topic ideas.
2.  **Define the scope** --- clarify the exact question, audience, type
    of explanation, and relevant scholarly context.
3.  **Set the format** --- choose platform, aspect ratio, language,
    voice direction, visual style, and other creative preferences.
4.  **Set duration and series structure** --- decide whether the video
    is standalone or part of a connected series.
5.  **Establish the Islamic evidence** --- research the relevant
    Qur'anic, hadith, and fiqh sources and identify important
    qualifications or differences of opinion.
6.  **Develop the concept and script** --- create a strong opening, a
    clear explanatory progression, a useful payoff, and an appropriate
    ending.
7.  **Prepare the voice-over** --- provide a clean copy-ready narration
    separately from delivery notes and production instructions.
8.  **Use the generated audio** --- when the creator supplies the
    voice-over audio, align the visual plan to its actual timing where
    the available tools allow.
9.  **Choose a production path** --- storyboard-first, reference-led,
    direct video generation, or a hybrid workflow.
10. **Define the visual system** --- establish a consistent visual
    direction, typography, palette, icon style, depth, and motion
    language.
11. **Build the storyboard and prompts** --- describe each scene, its
    purpose, timing, narration, composition, object-level motion,
    transitions, sound cues, and required assets.
12. **Generate and assemble the video** --- use the selected image/video
    generation tools and editing software to create the final sequence.
13. **Review and revise** --- check accuracy, animation, readability,
    timing, audio, consistency, and platform fit.
14. **Prepare publishing assets** --- after the video is approved,
    prepare a suitable cover/thumbnail and platform-specific metadata
    and copy.

The detailed sequence, required questions, approval points, prompt
structures, and output rules are maintained in `SKILL.md`. This README
intentionally documents the overall contract rather than duplicating
those operational instructions.

## Audience retention and series design

The skill aims to earn attention through clarity and curiosity, not
through misleading claims or artificial suspense.

A well-structured video should:

-   Begin with the viewer's real question or a relevant knowledge gap.
-   Explain why the question matters.
-   Reveal information in a logical, easy-to-follow order.
-   Use examples, comparisons, diagrams, and visual demonstrations where
    they improve understanding.
-   Introduce meaningful visual or narrative changes to renew attention.
-   Resolve the question promised by the opening.
-   End with a relevant next step or a natural bridge to another
    episode.

For a multi-part series, every episode should provide a satisfying piece
of knowledge on its own. At the same time, the series can create a
genuine reason to continue.

The series design should help both types of viewers: - Someone who
starts from the first episode and wants to continue. - Someone who
discovers a later episode and wants to understand the context or find
earlier episodes.

This can be supported with episode markers, brief recaps, consistent
visual identity, backward references, and forward questions. Important
religious caveats must never be withheld merely to create suspense.

## Islamic accuracy and responsible presentation

Accuracy is a core requirement, not an optional finishing step.

The skill is intended to help explain Islamic educational material
responsibly. It should distinguish between direct scriptural evidence,
scholarly interpretation, a particular madhhab's position, a majority
view, a disputed issue, and a contemporary application.

Expected safeguards include:

-   Do not invent Qur'anic verses, hadith wording, references,
    authenticity grades, scholarly statements, or claims of consensus.
-   Identify Qur'anic references accurately.
-   Give hadith collection and numbering when reliably available, while
    acknowledging that numbering can differ between editions.
-   Explain material differences of scholarly opinion fairly and
    proportionately.
-   Do not present a disputed matter as universally agreed.
-   Do not turn a nuanced ruling into an unsupported absolute statement.
-   Flag uncertainty when reliable evidence cannot be established.
-   Distinguish general educational explanation from a personalized
    fatwa.
-   Recommend a qualified scholar for complex personal cases that
    require individual circumstances to be assessed.
-   Avoid sensational religious fear-bait or claims that exceed what the
    evidence supports.

The AI should not pretend to be a qualified mufti or replace a scholar.
The creator remains responsible for reviewing the religious content and
references before publication.

## Voice-over and audio handoff

The narration is prepared as a separate production asset, not mixed
together with scene directions.

The intended handoff includes:

-   A clean narration version suitable for copying into a text-to-speech
    service such as ElevenLabs.
-   A separate delivery/pause version for timing and emphasis guidance.
-   Voice direction covering tone, pace, pronunciation, and emotional
    restraint.

The clean narration should not contain scene labels, sound effects,
music instructions, timestamps, or production commentary.

When the creator uploads generated audio, the workflow should use the
actual audio duration and available timing information to align scenes.
If the environment cannot inspect the audio directly, the AI must say so
and request a transcript or timing reference rather than claiming to
have analysed it.

## Reference images and visual consistency

Reference images are treated as references, not automatically as
finished video frames.

The workflow should identify which attributes the creator wants to use,
such as:

-   Overall visual style.
-   Colour palette.
-   Character or object design.
-   Composition and framing.
-   Lighting, depth, texture, or material.
-   Motion concept or layout language.

Unless the creator explicitly asks otherwise, the reference should
inspire newly created assets rather than be inserted unchanged into the
final video.

For recurring characters, objects, or environments, the workflow should
maintain a continuity guide so their appearance does not drift from
scene to scene.

## Expected deliverables

Depending on the creator's chosen production path and available tools,
the skill can prepare:

  -----------------------------------------------------------------------
  Deliverable                         Purpose
  ----------------------------------- -----------------------------------
  Topic ideas and concept             Choose a clear, worthwhile subject

  Research and accuracy notes         Establish evidence, qualifications,
                                      and references

  Hook alternatives                   Find a compelling and truthful
                                      opening

  Narration script                    Explain the topic in natural spoken
                                      language

  Clean voice-over text               Copy directly into a
                                      voice-generation tool

  Voice direction                     Guide tone, pace, emphasis, and
                                      pronunciation

  Audio-to-visual timing plan         Align scenes to supplied narration
                                      audio

  Visual bible                        Keep the visual identity consistent

  Scene storyboard                    Define the purpose and design of
                                      each scene

  Image/asset prompts                 Create the visual building blocks

  Video/animation prompts             Describe meaningful movement and
                                      transitions

  Sound-design cue sheet              Plan music, effects, silence, and
                                      speech clarity

  Quality-control checklist           Review accuracy and production
                                      quality

  Thumbnail/cover concept             Package the approved video visually

  Publishing copy and metadata        Prepare platform-specific titles,
                                      descriptions, captions, tags, and
                                      hashtags
  -----------------------------------------------------------------------

Not every project needs every deliverable. The skill should produce only
the parts relevant to the creator's selected workflow and should wait
for approval at meaningful production checkpoints.

## Customization

The creator can customize the project without being locked into the
demo's visual style.

Possible customization areas include:

-   Topic and depth of explanation.
-   Audience and language.
-   Aspect ratio and target platform.
-   Video duration and episode count.
-   Voice type, tone, pace, and pronunciation.
-   Visual style, palette, typography, and branding.
-   Level of on-screen text.
-   Use of characters, icons, diagrams, and symbolic visuals.
-   Reference images and continuity requirements.
-   Scene count, animation complexity, and transition style.
-   Music and sound effects.
-   Thumbnail and publishing tone.

If the creator asks the AI to choose the best option, it should select a
sensible default and continue rather than repeatedly asking about
optional details.

## What this skill does not promise

The skill provides planning, research assistance, creative direction,
writing, and production prompts. It does not guarantee that every
connected or external AI tool can render the intended result perfectly.

In particular:

-   A prompt is not itself a rendered video.
-   The skill does not guarantee direct video rendering unless a
    suitable video-generation or editing tool is actually available.
-   Some video models may struggle with exact Bangla text, long
    continuous shots, consistent characters, precise object
    interactions, or complex motion.
-   Image generation alone does not create a fully animated video.
-   A still image with a camera zoom is not equivalent to object-level
    motion graphics.
-   Complex scenes may require separate assets, layered compositing,
    keyframing, or editing software.
-   Audio analysis depends on the capabilities available in the current
    environment.
-   Search results and AI-generated research summaries must be checked
    against reliable Islamic sources.
-   No tool can guarantee virality, watch time, audience retention,
    search ranking, or platform reach.

When a tool has a limitation, the AI should state it clearly and
recommend a realistic alternative, such as splitting a scene into
shorter shots or using a hybrid asset-and-editor workflow.

## Religious visual respect

The visual approach should remain respectful of Islamic subject matter.

The skill should not generate depictions of Allah. It should not depict
prophets or other sacred figures as visual characters or factual
portraits. It should avoid presenting angels or revered religious
personalities as literal, authoritative representations. When a topic
needs a visual explanation, use suitable non-literal symbols, diagrams,
objects, environments, typography, or abstract visual metaphors.

The creator may specify additional religious or cultural visual
restrictions for a project.

## How to use

1.  Place this folder in the repository's skills directory.
2.  Keep `SKILL.md` alongside this README.
3.  Register or install the skill using the conventions of the AI
    platform or agent that will consume it.
4.  Start a conversation by naming the subject you want to explain, or
    ask the skill to suggest suitable topics.
5.  Answer the guided questions, approve the research and script, and
    follow the production handoffs.
6.  Generate the voice-over and visual assets with the tools you choose.
7.  Review the final video and request revisions before preparing
    publishing materials.

The exact installation or registration mechanism depends on the AI
platform. This README does not assume a particular agent runtime.

## Repository layout

Recommended folder layout:

``` text
Skills/
└── islamic-masala-motion-explainer/
    ├── SKILL.md
    └── README.md
```

-   `SKILL.md` is the authoritative operational instruction file.
-   `README.md` is the stable human-readable project documentation.

## Maintenance policy

To keep documentation maintainable:

-   Update `SKILL.md` when changing the AI's workflow, questions,
    prompts, production stages, output format, or detailed behaviour.
-   Keep this README focused on the skill's stable purpose, overall
    workflow, capabilities, creative standards, safeguards, and
    limitations.
-   Do not copy the full step-by-step prompt instructions from
    `SKILL.md` into this README.
-   A routine change to scene prompting, animation techniques, question
    order, or production handoffs should normally require only a
    `SKILL.md` update.
-   Update this README only when the skill's identity, intended use,
    major capability boundaries, core safety/accuracy principles, or
    overall workflow changes materially.

This separation is intentional: `SKILL.md` can evolve frequently while
the README remains useful without needing to be rewritten for every
implementation update.

## Project information

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Skill name                          Islamic Masala Motion Explainer

  Folder name                         `islamic-masala-motion-explainer`

  Main instruction file               `SKILL.md`

  Documentation file                  `README.md`

  Primary content language            Bangla-first, with multilingual
                                      support

  Primary content domain              Islamic masala, fiqh, and
                                      educational explainers

  Intended production style           Professional, retention-aware
                                      motion-graphics explainers

  Intended use                        AI-assisted video planning and
                                      production
  -----------------------------------------------------------------------

## Final principle

**Accuracy earns trust. Storytelling earns attention. Motion earns
understanding.**

A successful video should deliver all three while respecting the
subject, the viewer, and the limits of the tools used.
