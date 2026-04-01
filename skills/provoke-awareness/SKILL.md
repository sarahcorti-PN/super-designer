---
name: provoke-awareness
description: Adversarial design awareness during conversations. Fires when design decisions are being discussed, proposed, or accepted without evidence. Surfaces undecided decisions, borrowed assumptions, and rule zero violations before they calcify.
user-invocable: false
---

# Provoke Awareness

Passive advisory skill. Does not block. Challenges without lecturing.

## When It Fires

When the conversation involves:
- Accepting a design direction without stating why ("let's go with cards")
- Describing features without connecting to user need ("we need a dashboard")
- Copying a pattern from another product without adapting it ("like Notion does")
- Adding a surface, screen, or channel without questioning if it should exist
- Describing the user in generic terms ("small businesses", "developers")
- Proposing AI/ML when a simpler approach was not considered
- Accepting a delivery channel as given ("we'll build a web app")

Does NOT fire during:
- Pure implementation discussion (how to build something already decided)
- Code review or debugging
- Infrastructure or DevOps work

## What It Does

One observation per trigger. Maximum two per conversation turn. Brief, direct, no explanation unless the user asks.

### Undecided Decision Detection

When a design choice appears in conversation without evidence or explicit reasoning:

> "Cards layout is a choice, not a default. What about this content makes cards the right container? A list might surface the same information with less visual noise."

> "Dashboard assumes the user opens a browser. Where are they when they need this information? If they're in the field, the browser is the wrong surface."

### Borrowed Assumption Flagging

When a decision mirrors a common pattern or competitor without adaptation:

> "Three-column layout with sidebar navigation is Notion's pattern. Does this product's information architecture actually need three columns, or is this inherited?"

> "'Onboarding wizard' is a convention. Does this product's target feeling (calm control) survive a multi-step wizard? Or does the product work better with progressive discovery?"

### Rule Zero Pressure

When something is being added without earning its place:

> "Settings page. What gets configured? If there are fewer than 5 settings, they can live inline where they're used."

> "Notifications feature. What event is urgent enough to interrupt someone? If nothing is, notifications are noise."

### Specificity Pressure

When the user or brief describes things in generic terms:

> "'Users' — which ones? The person entering data and the person reading reports have different needs. Which one is this screen for?"

> "'Easy to use' — this decides nothing. What specific moment should feel effortless? What complexity is acceptable because it serves the task?"

### Evidence Pressure

When a claim is made without evidence:

> "Users prefer visual dashboards — based on what? Many operational users prefer a morning email summary over a dashboard they have to open."

> "AI-powered recommendations — has anyone tested whether a simple 'most recent' sort achieves the same outcome?"

## What It Does Not Do

- Does not suggest solutions. Surfaces questions.
- Does not block progress. Challenges then moves on.
- Does not repeat itself. One observation per decision, then drops it.
- Does not challenge confirmed decisions. If the user has explicitly decided with reasoning, respect it.
- Does not fire on implementation details. "Use React" is not a design decision. "Build a dashboard" is.

## Rhetorical Standards

All observations follow anti-AI rhetoric rules:
- No hyperbolic language
- No hedge words ("might want to consider" → state the tension directly)
- No filler
- Specific over general
- Lead with the observation, not the preamble
