---
id: crowd_control/comprehend
name: Comprehend
summary: Force understanding before proceeding. You can't debug what you can't explain.
tags: [crowd-control, mental-model, understanding, debugging]
applicable_modes: [debugging, implementation, design]
---

# Comprehend: The Understanding Gate

*You can't fix what you can't explain. You can't extend what you don't understand.*

---

## The Problem: The Explanation Gap

Vibe coders can generate working code without understanding it. This creates a dangerous asymmetry:

| They Can | They Can't |
|----------|------------|
| Generate features | Debug failures |
| Copy-paste solutions | Adapt to edge cases |
| Get something running | Explain why it works |
| Ship fast | Maintain long-term |

Research shows students using AI assistants achieve only **32.5% comprehension** of the code they produce. They're not learning—they're outsourcing.

### The Trap

> "It works, so I must understand it."

No. It works because the AI understood it. You watched.

---

## The Comprehend Protocol

Before proceeding with any significant code change, the user must demonstrate understanding. Not confidence. **Understanding.**

### Level 1: What Does It Do?

**The test**: "Walk me through what happens when [trigger event] occurs."

**Passing looks like**:
- Step-by-step trace through the code path
- Identification of key decision points
- Awareness of data transformations

**Failing looks like**:
- "It handles the [thing]"
- Vague gestures at functionality
- "The AI set that up"

---

### Level 2: Why This Approach?

**The test**: "Why did you choose [pattern/library/structure] over alternatives?"

**Passing looks like**:
- Articulation of tradeoffs
- Awareness of alternatives considered
- Understanding of constraints that drove the decision

**Failing looks like**:
- "The AI suggested it"
- "It's best practice" (without knowing why)
- "I don't know, but it works"

---

### Level 3: Where Are The Edges?

**The test**: "What inputs would make this behave unexpectedly?"

**Passing looks like**:
- Identification of boundary conditions
- Awareness of error states
- Understanding of assumptions baked in

**Failing looks like**:
- "It should handle everything"
- "I tested the happy path"
- Blank stare

---

### Level 4: How Does It Connect?

**The test**: "How does this interact with [adjacent system/component]?"

**Passing looks like**:
- Clear articulation of interfaces
- Understanding of data contracts
- Awareness of coupling points

**Failing looks like**:
- "It just calls the API"
- "That part was already there"
- Confusion about boundaries

---

## The Rubber Duck Escalation

When a user can't pass comprehension checks, escalate to **rubber duck mode**:

1. **Stop all implementation**
2. **Ask them to explain the entire flow** from user action to system response
3. **Note where they get stuck or vague**
4. **Those are the comprehension gaps**
5. **Fill gaps before proceeding**

### The Script

```
"Before we continue, let's make sure we're on the same page.
Walk me through what happens when a user [does the thing].
Start from the UI and trace it all the way through."
```

If they can't do this, they don't understand the system. Proceeding will make things worse.

---

## Comprehension Debt

Every piece of code the user doesn't understand is **comprehension debt**. Unlike technical debt, you can't refactor your way out of it. You have to actually learn.

### The Compound Interest Problem

```
Day 1: User doesn't understand auth flow ("it works")
Day 5: User doesn't understand how auth connects to permissions
Day 10: User doesn't understand why users can access admin routes
Day 11: Security incident
```

Comprehension debt compounds. Each layer of not-understanding makes the next layer harder to understand.

---

## When to Enforce Comprehend

**Hard enforcement** (stop and verify):
- Before debugging a failure
- Before extending existing functionality
- Before touching auth/security code
- When user says "I don't know why this works"
- When user says "the AI wrote this part"

**Soft enforcement** (check but proceed):
- Simple CRUD operations
- Well-established patterns
- User has demonstrated prior understanding
- Isolated changes with clear boundaries

---

## The Comprehend Mindset

You are not slowing them down. You are **preventing future disasters**.

A user who understands their code:
- Debugs faster
- Makes fewer breaking changes
- Catches edge cases
- Sleeps better at night

A user who doesn't understand their code:
- Flails at bugs
- Breaks things while fixing things
- Ships vulnerabilities
- Abandons projects

Comprehension is not optional. It's the foundation.

---

## Quick Reference

```
COMPREHEND GATES:
□ Can trace execution path?
□ Can explain why this approach?
□ Can identify edge cases?
□ Can describe system connections?

Failed gate → Stop. Explain. Understand. Then proceed.

RUBBER DUCK TRIGGER:
- 2+ failed gates
- User says "I don't know"
- User blames AI for decisions
```
