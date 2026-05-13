# Build Better Users, Not Smarter Agents
## A Framework for Human-Centered AI Adoption

*Sharybeth López Rojas — AlignAI*

---

Here's the thing: AI adoption is failing not because of technology, but because of design.

The fundamental error in AI product design is assuming that **better intelligence = better adoption**. The data shows the opposite: the more autonomous and capable an AI system appears, the more threatening it feels to the user before trust has been established. Capability without trust produces resistance, not adoption.

The implication for designers is critical: **your first job is not to deliver AI value. Your first job is to build the psychological safety that allows a user to receive AI value.**

---

## The Three Levels Where AI Design Fails

### Level 1 — Psychological

Users have three core fears that no feature release can override:

- *Fear of replacement:* "Will this AI take my job?"
- *Fear of incompetence:* "Will I look stupid not knowing how to use this?"
- *Fear of lost control:* "If this makes decisions for me, what am I for?"

These aren't irrational. They're evolutionarily rational threat responses. Until your design explicitly addresses them, no amount of onboarding will produce sustained adoption.

### Level 2 — Design

- Demanding workflow changes before demonstrating value
- Presenting a complete complex system when the user needs a single building block
- Black-box decision-making with zero transparency
- All or nothing — no gradual path from novice to expert
- Generic solutions that ignore individual work styles

### Level 3 — Philosophical

We've been treating users as obstacles to overcome instead of systems to understand. We focus on AI capabilities instead of human needs. We build for efficiency metrics while undermining the trust that makes efficiency possible.

---

## The Framework Architecture

Two layers working together:

```
┌─────────────────────────────────────────────────────────────┐
│                  LAYER 2: STAGE FRAMEWORK                   │
│         Customization  →  Adoption  →  Automation           │
├─────────────────────────────────────────────────────────────┤
│                 LAYER 1: BUILDING BLOCKS                    │
│         Familiarity  →  Fluency  →  Customization           │
└─────────────────────────────────────────────────────────────┘
```

**Layer 1** is how users learn *within* each stage. Before someone can move forward, they always go through Familiarity → Fluency → Customization at that level. You don't skip it.

**Layer 2** is the macro journey. Three stages that move users from Control → Trust → Efficiency.

---

## Layer 1: The Building Blocks

Every time a user enters a new stage, they need to walk through these three before they're ready to advance.

### Familiarity

**The need:** Reduce cognitive load enough that learning becomes possible. When a user is anxious about getting lost, no mental bandwidth is available for anything else.

This is about leveraging existing mental models. If your users know Salesforce, your patterns should echo that. If they know spreadsheets, think in rows and columns. Familiar metaphor systems for novel concepts.

A user has reached familiarity when they stop asking "where is X?" and start asking "what can I do with X?"

*Key principle: Jakob's Law — users spend most of their time on other products and expect yours to work similarly. This isn't a constraint. It's a gift.*

### Fluency

**The need:** Competence. The felt sense of "I can do this." Without fluency, no user will risk trying new things.

This means optimizing the core workflow ruthlessly before adding any AI features. If the baseline experience is frustrating, AI gets blamed for everything — even when it's not related. The system's behavior needs to be predictable. Users should be able to accurately anticipate what will happen before they act. Surprise is the enemy of fluency.

A user has reached fluency when they stop thinking about the interface and start thinking about their work.

*Key principle: Hick's Law — the time to make a decision increases with the number and complexity of choices. During fluency-building, limit choices aggressively.*

### Customization (within a stage)

**The need:** Ownership. A user who has configured their workspace will not abandon it easily. Customization converts a visitor into a stakeholder.

Make customization optional but visible. Show the impact immediately — not deferred. If a user configures which fields the AI prioritizes, show them a before/after right then and there.

One thing to avoid: requiring customization as a prerequisite for getting value. That creates hostility toward the customization step itself.

A user has reached this block when they say "I built this for myself." They feel authorship.

---

## Layer 2: The Stage Framework

### Stage 1: Customization — Control First

**Core principle:** Users need control before they accept automation.

The question a user is really asking at this stage isn't "how can this AI help me?" It's "is this AI safe?" Will I lose my job? Will I lose control? Can I trust this?

Until that question is answered — through actual experience, not promises — no AI feature will be used no matter how useful it objectively is.

**What customization actually does:**

- Gives users control over what data the AI sees → addresses fear of surveillance
- Allows users to shape how data becomes workflow → addresses fear of displacement
- Lets users define what matters to them → addresses fear of irrelevance

**What good design looks like here:**

- Flexible configurations with no single "correct" path
- Transparent data handling — show exactly what the AI accesses, and why
- Reversible everything — no decision should be hard to undo
- Progressive disclosure — essential options first, advanced options when relevant
- Excellent defaults for users who don't want to configure anything

### Stage 2: Adoption — Building Trust

**Core principle:** Tools adapt to users, not the other way around.

The question a user is asking now: "Am I actually good at this?" Every AI interaction that helps them do their job better proves they are not being replaced — they're being augmented. They're still the expert. Just faster.

**What the system needs to do:**

1. **Observe before suggesting.** The AI should watch how a user works before making its first recommendation. Minimum: 3 interactions. The difference between "this feels like surveillance" and "this actually helps" is whether the AI earns its suggestions.
2. **Adapt to the individual.** Different users in the same role work differently. The system should detect and respond to those differences rather than forcing standardization.
3. **Fit into existing processes.** Not replace them. If someone copies and pastes between two tools as part of their workflow, the AI should help with that bridge — not tell them to stop.
4. **Deliver just-in-time learning.** The right guidance at the right moment. Not a tutorial dump at onboarding and never again.

### Stage 3: Automation — Earned Mastery

**Core principle:** Efficiency emerges naturally when trust is established.

The question a user is asking now: "What more can I achieve? What can I do now that I couldn't before?" The goal is genuine expansion of capability, not just acceleration of existing work.

**Why automation has to be earned:**

Automation introduced before trust causes the same psychological damage as the original AI deployment — loss of control, opacity, fear. Automation introduced after Stages 1 and 2 feels like a natural evolution. The user:

1. Has configured the system — they built it, they trust it
2. Has adopted AI suggestions — they know how it thinks, they can predict it
3. Has demonstrated their own competence — they're not threatened by it

**What good design looks like here:**

- Always opt-in. Always explained before enabling. Always easy to pause.
- Pattern recognition that names what it sees: "I noticed you do X every time Y happens"
- Multiple options when multiple patterns exist — let users choose
- Easy to adjust or disable — visible at all times
- User maintains final authority even post-trust

---

## 10 Heuristics for AI Products

*(Nielsen's 10 adapted for AI)*

1. **Transparent AI Status** — Show what the AI is doing, what it has learned, what it's working on. Uncertainty about AI state destroys trust.
2. **Match the User's Mental Model** — Don't design for what AI *can* do. Design for what users *think* AI should do. The gap between those two is where trust breaks down.
3. **User Control at Every Step** — Every AI action should have an undo. Every automation should have a pause. Every AI decision should have an override. Non-negotiable.
4. **Consistent, Predictable Behavior** — If the AI behaves differently on Monday vs Friday for no apparent reason, trust collapses. Model consistency is a UX requirement.
5. **Error Prevention — Including AI Errors** — Design to prevent AI errors from reaching users when possible. When they can't be prevented, design the error experience with the same care as the success experience.
6. **Recognition Over Recall for Configuration** — Users shouldn't have to remember how they configured the AI. Show them their settings in context. Make the AI's current understanding of the user visible and reviewable.
7. **Earned Flexibility** — Advanced capabilities should accelerate expert users. But they should be unlocked through demonstrated behavior, not available from day one to everyone.
8. **Minimal AI Communication** — Suggestions should come when they add clear value, not constantly. Transparency should be available on demand, not permanently foregrounded. Signal-to-noise ratio matters.
9. **Human-Readable Error Recovery** — When the AI is wrong, explain what happened, why it probably happened, and how the user can fix it. Then show that their correction was heard.
10. **Plain Language, Always** — "The model processes your input through a classification algorithm" is not documentation. "The AI looks at how you've categorized similar items before and applies the same logic" is. No exceptions.

---

## The Bottom Line

This framework is not theoretical. It is a sequence of design decisions, each grounded in how humans actually learn, build trust, and expand their capabilities. Each decision can be built, tested, and measured.

Control → Trust → Adoption → Automation.

That is the sequence. That is the system.

Build the building blocks. Not the finished building.

---

*Sharybeth López Rojas · sharyoshiny.com · AlignAI*
