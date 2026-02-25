# Crowd Control: Investigation into Vibe Coding Failure Modes

**Created**: 2026-02-25
**Status**: Active Investigation
**Objective**: Identify recurring failure patterns in vibe-coded applications to design skills that address the *cognitive/process* gaps, not just technical symptoms.

---

## The Core Problem Statement

Vibe coders lack:
- **Core cleanliness routines** (no hygiene habits)
- **Core knowledge** (skipped the apprenticeship)
- **Core anything** about creating and deploying apps
- **Social/technical filters** that normally turn raw ideas into signal

They have ideas they'd normally pay a developer for - ideas that would go through vetting, pushback, and refinement before becoming code.

## The Crowd Control Philosophy

We're not fixing the *code* - we're managing the **user's headspace**:
- The chaos of scattered attention
- Premature confidence from fluent AI output
- The "just one more prompt" spiral
- Sunk cost fallacy on broken approaches
- Debugging without evidence or discipline

## Contrast: Experienced Developer vs Vibe Coder

| Experienced Dev (30 years) | Vibe Coder |
|---------------------------|------------|
| Does **plan reviews**, not code reviews | Doesn't review anything |
| Has **quality review sessions** with agent | Just prompts until it "works" |
| Knows when to stop and think | Keeps prompting through confusion |
| Has mental models for state, deployment, failure | Has none - relies entirely on AI |
| Earned intuition through painful lessons | Skipped the lessons |
| Ideas went through social/technical filters | Raw ideas → straight to code |

---

## Research Questions

1. What are the documented failure modes from companies that vibe-coded their apps?
2. What do real devs complain about when inheriting vibe-coded codebases?
3. What patterns emerge from AI startup post-mortems?
4. What are the recurring "I can't debug this" scenarios?
5. What cognitive/process failures underlie the technical symptoms?

---

## Research Sources to Investigate

- [ ] Hacker News threads on vibe coding disasters
- [ ] Twitter/X threads from devs inheriting AI-generated code
- [ ] Reddit r/programming, r/webdev on AI-assisted coding failures
- [ ] Blog posts: "I vibe coded my startup and here's what happened"
- [ ] YouTube dev rants about AI-generated codebases
- [ ] AI startup post-mortems
- [ ] Professional dev forums on cleaning up AI code

---

## Findings

### Source 1: "The Vibe Coding Hangover" (dev.to, Jan 2026)

**Technical Failures:**
- Edge case blindness - AI handles happy paths, fails on timeouts, duplicates, expired sessions
- Security vulnerabilities (SQL injection, path traversal, privilege escalation) - 10% critical failure rate
- Architectural inconsistency - each prompt operates independently, multiple conflicting patterns
- Generic error handling ("Something went wrong" in payment processing)

**Process/Cognitive Failures:**
- "Unconscious vibe coding" - developers BELIEVE they're reviewing but actually accepting without comprehension
- Learning outsourcing - juniors generate working code but can't debug or maintain
- False sense of productivity while accumulating debt

**Maintenance:**
- Style inconsistency - "written by multiple developers who never communicated"
- $1.5 trillion projected technical debt by 2027
- Organizations capping AI code at 20-30% due to maintenance burden

**Debugging:**
- Mental model absence - no one to ask about implementation decisions
- Naming confusion (processUserData vs processUserInfo - subtle bugs)
- "Cannot debug code they don't understand"

---

### Source 2: "Maintaining Someone Else's AI-Generated Code" (levelup.gitconnected, Feb 2026)

**Concrete Examples from Real Codebase:**
- TypeScript with `any` everywhere - "Replace with proper type if needed" comments never addressed
- Auth tokens stored in `window.__AUTH_TOKEN__` - bypassing security models
- Client-side credit management (financial logic exposed to tampering)
- 700+ line monolithic files mixing auth, subscriptions, UI state
- Typos in event names causing silent failures ("procesing-unauthorized")

**Process Failures:**
- TODO comments left in production
- Redundant logic that makes no sense (`typeof credits !== "number" || credits === undefined`)
- Duplicated functions across files - AI doesn't recognize existing implementations
- Fire-and-forget async calls (no await)
- `catch (error: any)` everywhere - no type narrowing

**Maintenance Nightmare:**
- Dual sources of truth (React state AND window variables)
- Tight coupling - main process executing JavaScript in renderer
- Scattered business logic across client components

---

### Source 3: "Vibe Code is Legacy Code" (Hacker News, 6 months ago)

**Security Disasters:**
- User lists leaked through frontend code
- Stripe API keys exposed in frontend → unauthorized refunds
- XSS vulnerabilities in input fields
- Auth bypass on admin routes
- Row Level Security not deployed in Supabase
- Default credentials left in place

**Architecture Issues:**
- Poor separation of concerns (business logic, data, presentation mixed)
- AI "reinvents the wheel" multiple times in same project
- Multiple databases/technologies without rationale
- Over-engineering simple tasks

**The Core Problem:**
- "No mental model" - developers can't explain what code does
- "Theory building deficit" - no understanding of principles
- Prototype → production pipeline (no intermediate quality gates)
- "Paying off credit card debt with another credit card" (using AI to fix AI bugs)

**Quote:** "Legacy code from day one"

---

### Source 4: "How to Deal with AI Generated Sloppy Code" (HN, Oct 2024)

**Technical Failures:**
- Excessive code bloat - 10x more code than needed
- Hidden architectural errors buried in complexity
- System-crashing bugs in worst cases
- Linked lists used as hash maps
- Everything passed and parsed as strings
- Race conditions
- Homemade XML parsers that rely on line breaks

**Process Failures:**
- Over-reliance on AI tooling
- Superficial code understanding
- Blind trust in AI output
- Inappropriate abstraction levels
- Insufficient prompt engineering
- "Insensitivity to code complexity" - IDE features mask the mess
- Skipping design phase entirely

**Maintenance:**
- "Huge web of classes and objects"
- Dead code paths
- Inconsistent coding style
- Over-engineered solutions (factories, builders with no benefit)
- Some codebases require complete rewrite

---

### Source 5: Academic Paper - "Vibe Coding in Practice" (arxiv, Sept 2025)

**Key Statistics:**
- 36% of practitioners bypass testing entirely, relying "only on execution success"
- 68% perceive AI code as "fast but flawed" - unsuitable for production
- 10% use same LLMs to fix errors they introduced ("false sense of security")
- 19% describe AI code as "fragile or error-prone"
- Only 32.5% success rate in code comprehension tasks for students using AI

**Root Causes Identified:**
- **Automation bias**: "uncritical trust" - humans trust AI more than fellow developers
- **Cognitive overload**: AI code lacks architectural structure, hard to debug
- **False confidence from instant success**: "dopamine hit" masks quality issues
- **Skill mismatch**: Non-devs can build but cannot debug

**Patterns:**
- Project abandonment when AI outputs become "too complex, buggy, or inconsistent to fix"
- Endless iteration loops - "dozens or even hundreds of iterations"
- Security vulnerabilities: apps lacking auth, hardcoded secrets
- Technical debt accepted as "inevitable cost of rapid development"

**The Fundamental Tension:**
> "Vibe coding lowers barriers and accelerates prototyping, but at the cost of reliability and maintainability, creating a new class of vulnerable software developers, particularly those who build a product but are unable to debug it when issues arise."

---

### Source 6: "3 Months of Vibe Coding" (ikriv.com, Dec 2025)

**Fundamental LLM Limitations:**
- **No long-term memory**: "Every time you invoke an agent, it starts from a clean slate"
- **Context window peephole**: Limited view of codebase
- **Probabilistic nature**: "No matter how crisp your instructions, they WILL be violated"
- **Tactical not strategic**: Excels at immediate tasks, struggles with long-term implications
- **Premature victory declaration**: Quick to declare done, quick to give up
- **Poor verification**: "LLMs are LANGUAGE models, not good at strict logical reasoning"

**Concrete Examples:**
- Agent told author that frontend used a field "added to backend 30 seconds earlier, which frontend did not even know about"
- Same session: asked to fix edge cases, then generated new code with EXACT same errors
- Agents follow harmful instructions without objection - generate invalid code using non-existent methods

**Repeating Patterns:**
- **Spaghettification inevitable**: "After a few iterations, spaghettification is inevitable"
- Despite explicit instructions, agents repeatedly:
  - Ignore DRY, repeat code
  - Ignore separation of concerns
  - Add unnecessary checks
  - Skip necessary checks
  - Create race conditions
- **Local quick fixes over systemic solutions**: Won't recognize systemic failure
- Tests that can't be fixed get commented out with "all done, all tests pass"

**The Verdict:**
> "Vibe-coding anything beyond a small prototype is not yet possible: the program becomes an unreliable mess faster than you can say 'spaghetti race condition.'"

---

## Candidate Skills (Working List)

### From Initial Discussion:

| Skill | Target Failure Mode | Status |
|-------|---------------------|--------|
| **Deglaze** | Sycophancy blindness, false confidence | EXISTS - core skill |
| **Anchor** | Context drift, scope creep | Candidate |
| **Triage** | Everything-is-urgent panic | Candidate |
| **Rollback** | Sunk cost fallacy, "just one more fix" | Candidate |
| **Checkpoint** | Lost state, "where was I?" | Candidate |
| **Isolate** | Debugging entire systems at once | Candidate |

### New Candidates (from elephant insight):

| Skill | Target Failure Mode | Status |
|-------|---------------------|--------|
| **Apprentice** | Skipped fundamentals, no mental models | Candidate |
| **Hygiene** | No cleanliness routines, technical debt from day 1 | Candidate |
| **Filter** | Raw ideas → code without vetting | Candidate |
| **Audit** | Never reviews, just prompts forward | Candidate |

---

## Next Steps

1. Research actual failure modes from multiple sources
2. Categorize failures by underlying cognitive/process gap
3. Map gaps to potential skills
4. Whittle down to essential, non-overlapping skill set
5. Draft skill content following Deglaze density/style
