# Creative skills for Claude Code

A Claude Code plugin marketplace with two creative-direction skills.

| Plugin | What it does |
|---|---|
| [`kurzgesagt-style`](kurzgesagt-style/skills/kurzgesagt-style/SKILL.md) | Turn a topic, essay or dialogue script into a Kurzgesagt-style flat-vector explainer: cosmic metaphor, calm narrator, infographic reveal, full shot list and AI generation prompts. |
| [`immersive-section`](immersive-section/skills/immersive-section/SKILL.md) | Build one immersive, scroll-driven 3D website section from a rough idea and a reference image. |

## Install

In Claude Code:

```
/plugin marketplace add MrKHILADI786/immersive-section-skill
/plugin install kurzgesagt-style@akash-creative-skills
/plugin install immersive-section@akash-creative-skills
```

Then restart the session. The skills become available as `/kurzgesagt-style:kurzgesagt-style`
and `/immersive-section:immersive-section`, and Claude will also pick them up automatically
when a request matches their description.

To install from a local clone instead:

```
/plugin marketplace add /path/to/immersive-section-skill
```

## Layout

```
.claude-plugin/marketplace.json     the marketplace index
kurzgesagt-style/
  .claude-plugin/plugin.json
  skills/kurzgesagt-style/
    SKILL.md
    examples/the-deadline.md        one dialogue script, hybrid build
    examples/the-deadline-pure.md   the same script, pure build
immersive-section/
  .claude-plugin/plugin.json
  LICENSE.txt
  skills/immersive-section/SKILL.md
```

## Credits

`immersive-section` is by [Oversight Supply](https://supply.madebyoversight.com) and is used
under its own `LICENSE.txt`, which allows redistribution as long as the skill stays free and
keeps that licence. `kurzgesagt-style` is separate work and is not covered by it.

`kurzgesagt-style` teaches a visual *grammar*. It is not affiliated with or endorsed by
Kurzgesagt – In a Nutshell, and the skill instructs against copying their mascot, logo or music.
