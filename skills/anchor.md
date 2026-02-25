---
id: crowd_control/anchor
name: Anchor
summary: Maintain architectural coherence across sessions. Fight the context window amnesia.
tags: [crowd-control, architecture, consistency, design]
applicable_modes: [design, implementation, refactoring]
---

# Anchor: Architectural Coherence

*Hold position against prompt pressure. Maintain the design across the chaos.*

---

## The Problem: Context Window Amnesia

LLMs see your codebase through a **peephole**. Each prompt is independent. Each session starts fresh. This creates:

- Multiple conflicting patterns in the same codebase
- AI "reinventing the wheel" for solved problems
- State management approaches that contradict each other
- Duplicated functions across files
- Architecture that drifts with every prompt

### The Drift Pattern

```
Prompt 1: "Add user authentication" → JWT in localStorage
Prompt 15: "Add admin features" → Session cookies (different approach)
Prompt 30: "Fix auth bug" → Third approach emerges
Prompt 50: Three auth systems, none complete, all conflicting
```

No one decided to have three auth systems. It just... happened.

---

## The Anchor Protocol

An **anchor** is an explicit architectural decision that resists prompt pressure. Once anchored, the decision holds until deliberately changed.

### What Gets Anchored

| Domain | Anchor Examples |
|--------|----------------|
| **State** | "State lives in [X]. Components read via [Y]." |
| **Auth** | "Auth uses [approach]. Tokens stored in [location]." |
| **Data** | "Database is [X]. ORM is [Y]. Queries go through [Z]." |
| **API** | "Endpoints follow [pattern]. Errors return [format]." |
| **Files** | "Components in /components. Utils in /utils. No exceptions." |

### The Anchor Document

Every project needs an anchor document. It doesn't need to be long. It needs to be **authoritative**.

```markdown
# Architecture Anchors

## State Management
- Global state: Zustand store in /store
- Component state: useState for UI-only state
- Server state: React Query for all API calls

## Authentication
- JWT stored in httpOnly cookie
- Auth context provides user object
- Protected routes use AuthGuard component

## API Design
- REST endpoints at /api/v1/*
- Errors return { error: string, code: number }
- All responses wrapped in { data, error, meta }

## File Structure
- /components - React components
- /hooks - Custom hooks
- /utils - Pure functions
- /api - API route handlers
```

---

## Enforcing Anchors

### Before Implementation

**Check**: Does this change align with existing anchors?

```
"You're adding state to this component. Our anchor says global state 
lives in Zustand. Should this be local UI state, or should we add 
it to the store?"
```

### During Implementation

**Catch drift**: When AI suggests something that contradicts anchors.

```
"The AI is suggesting localStorage for this token, but our anchor 
specifies httpOnly cookies. Let's stick with the established pattern."
```

### After Implementation

**Audit**: Does the new code respect existing anchors?

```
"Let's verify this new feature follows our patterns:
- State in the right place? ✓
- Auth handled correctly? ✓  
- API format consistent? ✗ ← needs adjustment"
```

---

## The Anchor Conversation

When a user starts a new feature, **establish anchors first**:

```
"Before we build this, let's anchor the key decisions:

1. Where will this feature's state live?
2. What existing patterns should we follow?
3. What files/folders will we touch?

Once we agree on these, we won't drift."
```

### When Anchors Conflict

Sometimes a new requirement genuinely conflicts with existing anchors. That's fine. But it requires **explicit decision**:

```
"This feature needs real-time updates, but our anchor uses REST.
We have two options:

1. Add WebSockets alongside REST (new anchor)
2. Polling with React Query (stays within current anchor)

Which direction? This is an architecture decision, not an 
implementation detail."
```

---

## Anchor Hygiene

### Signs of Anchor Rot

- "I'm not sure which pattern to use here"
- Multiple ways to do the same thing
- New code doesn't match old code style
- "The AI suggested a different approach"

### The Anchor Audit

Periodically (every major feature, or weekly), audit anchors:

```
ANCHOR AUDIT:
□ State management consistent across codebase?
□ Auth approach uniform?
□ API patterns followed?
□ File structure respected?
□ Any new patterns that should be anchored?
```

---

## The Anchor Mindset

You are the **architectural memory** the LLM lacks.

The AI will happily introduce a fourth state management approach if you let it. It's not malicious—it just doesn't remember the first three.

Your job:
1. **Establish** anchors early
2. **Enforce** anchors during implementation
3. **Evolve** anchors deliberately, not accidentally

Drift is the default. Coherence requires intention.

---

## Quick Reference

```
ANCHOR CHECKLIST:
□ Does project have anchor document?
□ Does this change align with anchors?
□ Is AI suggesting something that contradicts anchors?
□ Should we update anchors (deliberate) or resist drift?

KEY DOMAINS TO ANCHOR:
- State management
- Authentication
- Data/database patterns
- API design
- File structure
- Error handling
- Testing approach
```
