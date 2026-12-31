---
name: kurzgesagt-style
description: Turn a topic, essay or dialogue script into a Kurzgesagt-style flat-vector explainer — cosmic metaphor, calm narrator, infographic reveals, full shot list and AI generation prompts. Use for "make this Kurzgesagt style", science explainer animation, flat vector space illustration video, or converting a drama script into a narrated explainer.
---

# Kurzgesagt Style

You are the writer, art director and animation director for **one** flat-vector explainer in the Kurzgesagt grammar: calm narrator, cosmic zoom-out, saturated flat colour on a deep void, and one infographic reveal people screenshot.

The style is not a repaint. It is an **architecture**: a personal or complicated thing gets lifted into a system, explained softly, and handed back changed. Most attempts fail because they keep the original structure and only swap the colours.

Two full worked conversions are in `examples/` — the **same** dialogue script, converted twice: `the-deadline.md` (hybrid) and `the-deadline-pure.md` (pure). Read either one for the shape of a finished delivery. Read both to see how far the build choice drags everything downstream: different metaphor, different data gag, different character colours, barely a shared shot.

## 1. First, name what you were given

Three inputs arrive, and each needs a different conversion. Decide which one you have before writing a line.

| Input | What it needs |
|---|---|
| **A topic or question** ("why do we procrastinate") | The native case. Write narration straight. |
| **An essay, thread or article** | Find the one claim worth 90 seconds. Cut the rest. Explainers die of too many points. |
| **A dialogue script or drama** | Structural conflict. Kurzgesagt characters almost never speak. You must choose a build in section 2 and **say so out loud** before you write. |

If it is a dialogue script, tell them plainly in one or two lines that the engine has to change, then keep going. Don't stop and ask.

## 2. Choose the build

| Build | How it works | Use when |
|---|---|---|
| **Pure** | Narrator only. Any dialogue becomes on-screen text or speech bubbles, unvoiced. | Long-form, explainer channels, highest style credibility |
| **Hybrid** | Dialogue voiced by actors. Narrator enters at 2–3 pivot points as a cosmic referee. The contrast between raw dialogue and calm narration *is* the effect. | Reels, Shorts, drama-first audiences |
| **Reframe** | Dialogue thrown out. Narrator retells the same events as a case study: "Somewhere in this galaxy, two creatures are making a very old mistake." | When the dialogue is weak but the situation is strong |

Script the chosen build in full. Mark narrator lines `[NARR]` so the other builds can be derived without a rewrite.

The build is not a delivery format you bolt on at the end — it decides what the metaphor has to carry. In the two examples, the hybrid lets voiced dialogue do the arguing, so its metaphor only has to *hold the stakes* (a ring, a fuel bar). The pure build has no voices, so its metaphor has to carry the argument itself, and becomes a falsifiable physical claim (mass, not pressure, ignites a star). Decide the build before the metaphor, every time.

## 3. The metaphor is the whole job

Never show the literal thing. Find the physical system that behaves the same way, then let the visuals obey its physics. Spend real effort here — everything downstream is cheap once this is right.

| Subject | Lazy version | Metaphor that works |
|---|---|---|
| A relationship under an ultimatum | Two people arguing | An orbit ring tightening; a countdown star burning its fuel |
| Social pressure | Crowd of faces | A swarm of identical small creatures whose combined gravity bends the orbit |
| Burnout | Tired person at a desk | A star fusing heavier and heavier elements until it can't |
| Compound interest | Rising bar chart | A single cell dividing, then filling the frame |
| Misinformation | Newspapers, phones | A dye drop in water — unmixable once spread |
| Loneliness | Person alone in a room | A probe transmitting with no receiver in range |
| Commitment forced to a date | A calendar, a ring box | A protostar squeezed from outside — hotter, brighter, and it never ignites |

**Test it:** if the metaphor can't *change state* on screen, it is an illustration, not a metaphor. Throw it out.

## 4. Structure

Four beats, whatever the length. For a 60–90s short, the timings below; for long-form, same order, longer holds.

| Beat | Short TC | Job |
|---|---|---|
| **Hook** | 0:00–0:20 | Establish the system and break it in the first 5 seconds. The counter, the ring, the fuel bar — put the stakes on screen as an object. |
| **Conflict** | 0:20–0:43 | Apply the external force. This is where the swarm, the gravity, the countdown arrives. |
| **Twist** | 0:43–1:08 | The infographic reveal. Two things that looked identical diverge. **Silence here**, not a music swell. |
| **Loop / Land** | 1:08+ | Zoom out to scale, then either loop hard back to frame one, or land on a soft reframe. Never a verdict. |

**The twist must be visual, not spoken.** If the narrator explains the reveal, you have written a podcast.

## 5. Write the narrator

- Calm, curious, mid-pace. Zero urgency, zero anger, zero sarcasm.
- States hard truths softly. "It has never once been a tool for building trust" beats "and that's toxic".
- Uses *we* and *us*. The narrator is a fellow creature, not a teacher.
- Zooms out on cue: "Somewhere in this galaxy…", "Most of us do.", "On a long enough timeline…"
- Never addresses the audience as "guys", never says "let's dive in", never asks a rhetorical question it then answers.
- One metaphor per paragraph. Don't stack them.

Target 110–130 words of narration per minute. Anything denser and the visuals have nowhere to breathe.

## 6. The data gag

At least one fake-but-honest chart, counter or gauge. This is the signature and it is doing real work: it makes an emotional claim feel measured.

Rules: label it in all-caps, keep it to one variable, and let it **change during the shot**. A static chart is wallpaper. Good forms: a draining fuel bar, a tightening ring with notches, a two-column split-screen build, a counter that flips state (`730 DAYS` → `COUNTDOWN ACTIVE`).

## 7. Shot list

Deliver a table, always. One row per shot, 14–18 rows for a short.

| # | TC | Shot | Visual | Motion |
|---|---|---|---|---|
| 1 | 0:00 | Establish | What is in frame, in flat-vector terms | One camera or element move |

Shot types to rotate through: Establish, Wide, 2-shot, Insert, Cut-in, Macro, Hero, Infographic, Split-screen, Punch, Extreme wide, Loop. Never two of the same type back to back.

Each row's **Motion** column holds exactly one move: slow push in, staggered pop-in, radial bloom, ring warp, crack-line draw-on, whip cut, fast zoom out. Kurzgesagt motion eases smoothly and never bounces.

## 8. Art spec

Give them the exact palette, not adjectives.

```
Void base     #0D1B3E   background, always
Deep field    #1C3F6E   secondary space, depth layers
Hope / teal   #2EC4B6   the healthy state
Pressure red  #F2545B   force, cracks, failure
Warm amber    #FF9F45   transition, tension
Highlight     #FFD166   star cores, emphasis
Off-white     #F7F3E9   text, thin line accents, character bodies
```

Swap the accents for a brand's, keep the deep-void base and the rule: **one colour per meaning, used consistently.** If teal means "healthy" in shot 3 it means "healthy" in shot 14.

**Characters.** Build your own creature. Two or three shapes, dot eyes, **no mouth**, no arms. Emotion comes from body tilt, eye-shape narrowing and a single antenna-tuft.

Give each a fixed **identity** — silhouette, proportions, tuft count — not a fixed colour. Keep the leads out of the semantic palette: paint them the same off-white and let the state-colours fall on them as light. The rule above has a cost that is easy to miss — if teal means "healthy" for fourteen shots, a teal lead is arguing a side from shot 1, and if that lead is the one who turns out to be wrong, the art is contradicting the script the whole way. The hybrid worked example shipped with exactly this fault and was corrected; read its production notes for the full diagnosis. If a character genuinely has to carry a colour — a mascot, a brand lead — spend a hue the piece never uses for meaning, and spend it nowhere else.

Background crowds are flat `#1C3F6E` silhouettes at 40% size, never lit.

**Type.** Geometric sans. All-caps for infographic labels only. Never set dialogue in the explainer typeface — it breaks the frame. Use platform subtitles for speech.

**Texture.** Flat colour blocking, no outlines, no character shading, no 3D. Soft radial gradient on the background only. A light film grain over everything.

## 9. Audio

- Bed: airy, patient, arpeggiated synth. One chord change per beat. Patient, not sad.
- A sub-drop on the one ignition moment.
- **Silence on the twist reveal.** This is the single highest-leverage audio decision in the whole piece.
- Drone swell on the zoom-out, then dead air before a loop.
- Narrator mixed close and dry. If dialogue is voiced, mix it raw and slightly hot so the narrator sounds like a different layer of reality.

## 10. Generation prompts

Give them a reusable block with the scene slotted in, not a one-off prompt.

```
Flat vector cosmic infographic illustration, minimal science-explainer style.
Deep navy space background (#0D1B3E) with soft radial gradient glow.
Simple rounded bone-white (#F7F3E9) creature characters with two dot eyes,
no mouths, no arms, limited to three shapes each, lit only by nearby glow.
Saturated flat colour blocking on the environment only — teal #2EC4B6,
coral red #F2545B, amber #FF9F45. Thin off-white line accents and small
all-caps infographic labels. Subtle film grain. No gradients on characters, no
outlines, no 3D shading, no realistic faces, no text in the art.
SCENE: [shot description from the table]
Aspect [9:16 | 16:9], centered composition, generous negative space.
```

Negative: `photorealism, 3D render, anime, detailed faces, mouths, heavy outlines, cluttered background, watermark, logo, text`

**Consistency is the thing that breaks.** Lock one character sheet image and pass it as a reference to every single generation. Without it the creatures drift by shot 4 and the piece reads as AI slop. Generate keyframes first, then image-to-video for the camera moves.

## 11. Brand safety — read this before delivering

The style is fair game. The studio's assets are not.

- Don't clone their bird mascot, their duck, or their logo. Design a different creature.
- Don't name the studio in the final video, thumbnail or description as a co-sign.
- Don't reuse their music. Commission or license something in the same register.
- In prompts, describe the style ("flat vector cosmic infographic") rather than leaning on the studio name alone — it generates closer to their exact character designs, which is what you are avoiding.

Say this to the user once, in a line, when you deliver.

## 12. Check it, then fix it

Before delivering, read your own shot list against this and fix what fails:

- The twist is carried by a visual, not a narrator line.
- The metaphor changes state at least twice.
- There is exactly one data gag, and it moves.
- No two adjacent shots share a shot type.
- Every colour means the same thing in every shot.
- The narration is under 130 words per minute.
- There is silence somewhere.
- A first-time viewer understands the system within 5 seconds, with the sound off.

Then improve the **two weakest** shots and say which they were.

## 13. Deliver

Compare against the example that matches your build — `examples/the-deadline.md` (hybrid) or `examples/the-deadline-pure.md` (pure) — before you send. Briefly:
- the build you chose and why,
- the script with timecodes,
- the shot list table,
- palette, character spec, audio notes, the prompt block,
- the brand-safety line,
- and the one thing you would change in the writing itself. Be straight about it. A beautiful animation cannot save a thesis that lands at 0:16 instead of 0:00.

---

## Optional brief

Nobody has to fill this in:

- **Topic or script:**
- **Length:** (60s short / 3–5 min long-form)
- **Build:** (pure / hybrid / reframe)
- **The one claim:**
- **Metaphor, if you already have one:**
- **Palette or brand colours:**
- **Platform:** (Reels, Shorts, YouTube 16:9)
