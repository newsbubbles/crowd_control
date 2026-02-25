# Crowd Control

> *"We're not teaching them to cook. We're stopping them from burning down the kitchen."*

A skill library for AI agents assisting vibe coders.

---

## What Is This?

Vibe coding democratized software creation. Anyone with an idea can now ship an app. That's genuinely cool.

But here's the thing: **the apprenticeship got skipped**.

The years of painful lessons about state management, debugging discipline, security basics, deployment topology—all bypassed. Vibe coders have the *power to create* without the *wisdom to maintain*.

This creates what researchers call "a new class of vulnerable software developers"—people who can build but cannot debug.

**Crowd Control** is a set of skills that, when loaded into any skill-using agent, helps manage the *user's headspace* during vibe coding sessions. These aren't tutorials. They're cognitive guardrails.

---

## The Problem We're Solving

After analyzing dozens of vibe coding post-mortems, inherited codebase horror stories, and academic research, we identified **7 root failure patterns**:

| Pattern | What It Looks Like |
|---------|--------------------|
| **Illusion of Competence** | AI fluency creates false confidence. Polished garbage looks like quality. |
| **Mental Model Void** | Can generate code, can't explain it, can't debug it, can't extend it. |
| **Architectural Amnesia** | Each prompt is independent. No coherent design. Conflicting patterns everywhere. |
| **Iteration Spiral** | Endless prompt loops. Using AI to fix AI bugs. Each iteration makes it worse. |
| **Debugging Blindness** | No systematic approach. Guessing at root causes. Trial and error forever. |
| **Security Oblivion** | API keys in frontend. Client-side auth. SQL injection. The classics. |
| **Deployment Void** | "Works on my machine" is the entire mental model. |

These aren't skill issues—they're *awareness* issues. The vibe coder doesn't know what they don't know.

---

## The Skills

| Skill | Targets | What It Does |
|-------|---------|-------------|
| [**Deglaze**](skills/deglaze.md) | Illusion of Competence | Cuts through AI polish. Forces critical evaluation. |
| [**Comprehend**](skills/comprehend.md) | Mental Model Void | Forces understanding before proceeding. |
| [**Anchor**](skills/anchor.md) | Architectural Amnesia | Maintains design coherence across sessions. |
| [**Circuit**](skills/circuit.md) | Iteration Spiral | Knows when to stop, revert, or restart. |
| [**Isolate**](skills/isolate.md) | Debugging Blindness | Systematic debugging discipline. |
| [**Secure**](skills/secure.md) | Security Oblivion | Security basics for the uninitiated. |
| [**Ship**](skills/ship.md) | Deployment Void | Production readiness checklist. |

---

## Philosophy

These skills are **not** about:
- Teaching programming fundamentals
- Fixing specific bugs
- Replacing years of experience

These skills **are** about:
- Managing the user's **headspace** during vibe coding
- Injecting **friction** at critical decision points
- Forcing **awareness** of blind spots
- Providing **scaffolding** for missing mental models

The goal is harm reduction, not education. We're not going to turn a vibe coder into a senior engineer. We're going to stop them from shipping their Stripe keys to production.

---

## Usage

These skills are designed for agents that support skill loading (like DevMate or similar). Load them into your agent's skill context when assisting vibe coding sessions.

```
# Example: Load a specific skill
skill_get(skill_id="crowd_control/deglaze")

# Or load all skills for a session
skill_search(tags=["crowd-control"])
```

Agents should apply these skills contextually—not as rigid checklists, but as mental frameworks to draw from when they detect a user heading toward a failure pattern.

---

## The Research

This library is informed by:
- Academic research on vibe coding practices (arxiv:2510.00328)
- Hacker News threads on inherited AI codebases
- Developer post-mortems from vibe-coded startups
- Real-world security audits of AI-generated applications

Key findings:
- **10%** critical security failure rate in audited vibe-coded apps
- **68%** of practitioners perceive AI code as "fast but flawed"
- **36%** bypass testing entirely, relying only on "it runs"
- **$1.5 trillion** projected technical debt from AI-generated code by 2027

---

## Contributing

Found a failure pattern we missed? Have a skill that saved a vibe coder from disaster? Open an issue or PR.

The goal is a tight, non-overlapping set of skills that covers the major cognitive gaps. We'd rather have 7 excellent skills than 20 mediocre ones.

---

## License

MIT. Use it, fork it, adapt it. Just don't ship your API keys to production.

---

*Built by developers who've inherited enough AI-generated codebases to know better.*
