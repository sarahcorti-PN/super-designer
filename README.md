```
 ____                        ____            _
/ ___| _   _ _ __   ___ _ __|  _ \  ___  ___(_) __ _ _ __   ___ _ __
\___ \| | | | '_ \ / _ \ '__| | | |/ _ \/ __| |/ _` | '_ \ / _ \ '__|
 ___) | |_| | |_) |  __/ |  | |_| |  __/\__ \ | (_| | | | |  __/ |
|____/ \__,_| .__/ \___|_|  |____/ \___||___/_|\__, |_| |_|\___|_|
             |_|                                |___/
```

An adversarial design tool for Claude Code. Finds the decisions that were never made.

```bash
claude plugin install super-designer
```

---

## The problem

Most design work starts from solutions. A dashboard. Cards. A sidebar. AI-powered recommendations. These aren't decisions. They're defaults inherited from the last project, the closest competitor, or the path of least resistance.

Every undecided decision is design debt. It compounds silently until someone asks "why does this exist?" and nobody has an answer.

SuperDesigner finds these gaps before they become expensive.

## What this does

1 command, 1 advisory skill.

### `/super-designer:provoke` — the command

Active interrogation of project decisions. Runs when you invoke it. Four modes based on what exists:

| Mode | When | What it does |
|------|------|-------------|
| **Cold** | No project context | Interrogates from first principles. Who pays, what exists today without this, what success feels like, what you refuse to build, why competitors aren't enough. Extracts hidden assumptions, researches them autonomously, presents a Provoke Brief. |
| **Strategic** | Context exists, no design system | Stress-tests the strategy. EIID integrity per layer, target feeling contradictions, competitor reality check. Identifies borrowed assumptions — decisions inherited from the category without being chosen. |
| **Design** | Context + design system exist | Six-layer adversarial critique. Absence test on specific elements. Experience pattern audit with concrete instances. Cross-modality coherence check. Research on alternative design decisions. |
| **Focused** | User provides a target | Scoped provocation. A screen, a brief, a Figma URL, a single decision. Runs the relevant subset of the above. |

The output is a **Provoke Brief**: decisions that were made, decisions that were never made, evidence for and against, hard questions that need answers, and elements that should be killed.

### `provoke-awareness` — the skill

Passive adversarial awareness. Fires automatically during conversations when design decisions are being accepted without evidence. Does not block. Challenges without lecturing. Maximum two observations per turn.

Fires when someone:
- Accepts a direction without stating why ("let's go with cards")
- Describes features without connecting to user need ("we need a dashboard")
- Copies a pattern without adapting it ("like Notion does")
- Adds a surface without questioning if it should exist
- Describes users in generic terms ("small businesses")
- Proposes AI when a simpler approach was not considered
- Takes a delivery channel as given ("we'll build a web app")

Does not fire during pure implementation, code review, or infrastructure work.

## What it fuses

SuperDesigner combines five disciplines into a single adversarial lens:

**Strategic interrogation** from EIID. Every component traces to a value chain layer — enrichment, inference, interpretation, delivery. If it doesn't trace, it doesn't earn its place. Rule zero: before adding anything, ask whether the outcome survives without it.

**Autonomous research** from autoresearch. Claims without evidence get researched, not debated. The tool searches for products that made the same assumption, finds what happened, and presents findings. No opinions without citations.

**Rhetorical integrity** from anti-AI rhetoric. All output follows strict writing standards: no hyperbolic language, no hedge words, no business jargon, no filler. Specific over general. Evidence over opinion. If a sentence doesn't carry information, it gets cut.

**Context pressure** from context engineering. Generic descriptions get challenged. "Users" becomes "which users?" "Easy to use" becomes "which moment should feel effortless?" The tool pushes toward the specific person, specific moment, specific emotional state.

**Execution accountability** from GSD. Decisions without verification are wishes. Every assumption gets tagged with evidence level. Every finding gets a concrete action: keep, kill, or decide.

## Output

Provoke writes its findings to `.superskills/provoke-[target-or-date].md`. Decisions that affect strategy or design get noted in `.superskills/decisions.md`.

Provoke does not modify CLAUDE.md or design-system.md directly. It surfaces questions. The designer answers them.

## Output rules

Every provoke output follows six rules:

1. **No congratulations.** Provoke is adversarial. Noting what works is fine. Praising is not the job.
2. **No hedge language.** "This might be worth considering" becomes "This has no evidence supporting it."
3. **Evidence over opinion.** Every claim links to what was found. "I think" is banned.
4. **Specific over general.** "The spacing feels off" becomes "Section A uses 24px gaps while Section B uses 16px with no documented reason."
5. **Questions over suggestions.** The designer decides. Provoke surfaces what needs deciding.
6. **Kill over add.** The default bias is removal. Something doesn't need to exist until proven otherwise.

## Works with SuperSkills

SuperDesigner is a standalone plugin. It also integrates with the [SuperSkills](https://github.com/Play-New/superskills) ecosystem:

- Reads EIID mappings from CLAUDE.md (generated by `/super:strategy`)
- Reads design systems from `.superskills/design-system.md` (generated by `/super:design`)
- Writes to `.superskills/decisions.md` (shared architecture log)
- Uses the same six-layer critique framework and experience pattern model

Without SuperSkills, provoke runs in Cold mode and builds context through interrogation. With SuperSkills, it has strategic context and can challenge at a deeper level.

## File structure

```
super-designer/
  .claude-plugin/
    plugin.json             plugin metadata
    marketplace.json        marketplace registration
  commands/
    provoke.md              /super-designer:provoke command
  skills/
    provoke-awareness/
      SKILL.md              auto-firing advisory skill
  reference/
    concepts.md             EIID, rule zero, experience patterns
    design-critique.md      six-layer critique framework
```

## License

MIT
