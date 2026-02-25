# Vibe Coding Failure Pattern Synthesis

**Created**: 2026-02-25
**Purpose**: Distill research findings into root patterns that skills can address

---

## The Meta-Pattern: Democratization Without Scaffolding

Vibe coding gives non-developers (and undisciplined developers) the **power to create** without the **wisdom to maintain**. The apprenticeship that traditionally filtered bad ideas, taught debugging discipline, and built mental models has been bypassed.

This creates what the arxiv paper calls: **"a new class of vulnerable software developers"** - people who can build but cannot debug.

---

## Root Failure Categories

After synthesizing all sources, failures cluster into **7 root categories**:

### 1. 🎭 ILLUSION OF COMPETENCE
**What it is**: AI fluency creates false confidence. Code that *looks* professional isn't necessarily correct.

**Manifestations**:
- "Unconscious vibe coding" - believing you're reviewing when you're just accepting
- Dopamine hit from instant success masks quality issues
- 68% perceive AI code as "fast but flawed" but use it anyway
- Automation bias - trusting AI more than human code

**The elephant**: Vibe coders have no way to distinguish good code from polished garbage.

**Skill needed**: Something like **Deglaze** - already exists. Forces critical evaluation.

---

### 2. 🧠 MENTAL MODEL VOID
**What it is**: No understanding of how the code actually works. Can't explain, can't debug, can't extend.

**Manifestations**:
- "Theory building deficit" - no understanding of principles
- Cannot debug code they didn't write (or understand)
- Mental model absence makes debugging harder than writing
- Students using AI have only 32.5% comprehension success

**The elephant**: You can't fix what you don't understand. You can't extend what you can't explain.

**Skill needed**: **Comprehension Check** or **Explain It** - forces understanding before proceeding.

---

### 3. 🏗️ ARCHITECTURAL AMNESIA
**What it is**: Each prompt operates independently. No coherent design. Multiple conflicting patterns in same codebase.

**Manifestations**:
- AI "reinvents the wheel" multiple times in same project
- Mixed state management patterns
- Duplicated functions across files
- No separation of concerns
- 700+ line monolithic files

**The elephant**: LLMs have no long-term memory. They see through a "peephole." Architecture requires holistic vision.

**Skill needed**: **Anchor** or **Blueprint** - maintains architectural coherence across prompts.

---

### 4. 🔄 ITERATION SPIRAL
**What it is**: Endless prompt loops trying to fix AI-introduced bugs. Using AI to fix AI problems.

**Manifestations**:
- "Dozens or even hundreds of iterations" before usable results
- "Paying off credit card debt with another credit card"
- 10% use same LLMs to fix errors they introduced
- Spaghettification inevitable after few iterations
- Tests that can't be fixed get commented out

**The elephant**: Each iteration makes the codebase worse. The vibe coder has no exit strategy.

**Skill needed**: **Rollback** or **Circuit Breaker** - know when to stop, revert, restart.

---

### 5. 🔍 DEBUGGING BLINDNESS
**What it is**: No systematic approach to finding bugs. Flailing without evidence.

**Manifestations**:
- Trial-and-error debugging
- Guessing at root causes
- Agents analyze incorrectly ("frontend uses field added 30 seconds ago")
- Typos in event names cause silent failures
- Fire-and-forget async calls

**The elephant**: Debugging requires hypothesis → evidence → verification. Vibe coders skip all three.

**Skill needed**: **Isolate** or **Trace** - systematic debugging discipline.

---

### 6. 🛡️ SECURITY OBLIVION
**What it is**: Complete unawareness of security basics. Not malice, just ignorance.

**Manifestations**:
- Stripe keys in frontend code
- Auth tokens in window objects
- Client-side financial logic
- SQL injection, XSS, path traversal
- Hardcoded secrets
- Default credentials
- Row Level Security not deployed

**The elephant**: Security is invisible until it's catastrophic. Vibe coders don't know what they don't know.

**Skill needed**: **Secure** or **Audit** - security checklist for the uninitiated.

---

### 7. 📦 DEPLOYMENT VOID
**What it is**: No concept of production vs development. No understanding of environments, migrations, monitoring.

**Manifestations**:
- Prototype → production pipeline (no intermediate gates)
- Code that works locally, fails at scale
- No error monitoring story
- No understanding of deployment topology

**The elephant**: "It works on my machine" is the vibe coder's entire worldview.

**Skill needed**: **Ship** or **Deploy** - production readiness checklist.

---

## The Crowd Control Skill Set (Draft)

| Skill | Root Failure | Core Function |
|-------|--------------|---------------|
| **Deglaze** | Illusion of Competence | Cut through AI polish, force critical evaluation |
| **Comprehend** | Mental Model Void | Force understanding before proceeding |
| **Anchor** | Architectural Amnesia | Maintain design coherence across sessions |
| **Circuit** | Iteration Spiral | Know when to stop/revert/restart |
| **Isolate** | Debugging Blindness | Systematic debugging discipline |
| **Secure** | Security Oblivion | Security basics for the uninitiated |
| **Ship** | Deployment Void | Production readiness checklist |

---

## Skills That Might Merge or Be Redundant

- **Triage** might merge into **Circuit** (both about prioritization and stopping)
- **Checkpoint** might merge into **Anchor** (both about maintaining state)
- **Filter** might merge into **Deglaze** (both about vetting ideas)
- **Hygiene** might be a meta-skill that references others

---

## The Crowd Control Philosophy

These skills are NOT about:
- Teaching programming fundamentals
- Fixing specific bugs
- Replacing the apprenticeship

These skills ARE about:
- **Managing the user's headspace** during vibe coding
- **Injecting friction** at critical decision points
- **Forcing awareness** of what they don't know
- **Providing scaffolding** for missing mental models

The metaphor: We're not teaching them to cook. We're stopping them from burning down the kitchen.

---

## Next Steps

1. Validate this pattern synthesis with user
2. Finalize skill list (aim for 5-7 core skills)
3. Draft each skill following Deglaze format
4. Test skills against real vibe coding scenarios
