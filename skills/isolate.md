---
id: crowd_control/isolate
name: Isolate
summary: Systematic debugging discipline. One variable at a time. Evidence before conclusions.
tags: [crowd-control, debugging, systematic, evidence]
applicable_modes: [debugging]
---

# Isolate: Systematic Debugging

*One variable at a time. Evidence before conclusions. Hypothesis before fix.*

---

## The Problem: Debugging by Vibes

Vibe coders debug the way they code: intuitively, hopefully, chaotically.

```
"It's broken"
→ "Maybe it's the API?"
→ Change API code
→ "Still broken, maybe it's the state?"
→ Change state code
→ "Still broken, maybe it's both?"
→ Change both
→ "Now something else is broken"
→ Panic
```

This is not debugging. This is flailing.

### The Core Error

Debugging requires:
1. **Hypothesis** → "I think X causes Y"
2. **Evidence** → "I will test this by..."
3. **Verification** → "The test showed..."
4. **Conclusion** → "Therefore..."

Vibe coders skip all four. They jump from "broken" to "try random fix."

---

## The Isolate Protocol

### Step 1: Define The Symptom

Before anything else, **precisely define what's broken**.

```
BAD:  "The app is broken"
BAD:  "Auth doesn't work"
GOOD: "When I click login with valid credentials, I get redirected 
       to /dashboard but the user object is null"
```

**The test**: Can you reproduce it? If you can't reproduce it, you can't debug it.

---

### Step 2: Locate The Boundary

Find where things go from **working** to **broken**.

```
✓ User clicks login button          (working - button responds)
✓ Form submits to /api/auth/login   (working - network request fires)
✓ Server receives request           (working - logs show request)
✓ Server validates credentials      (working - returns 200)
✓ Server returns user object        (working - response has data)
✗ Client receives response          (BROKEN - response is empty??)
```

The bug is between "server returns" and "client receives." Now we know where to look.

---

### Step 3: Form A Hypothesis

**One hypothesis at a time.** Not "maybe it's A or B or C." Pick one.

```
HYPOTHESIS: The response is being transformed incorrectly 
            by the API client middleware.

TEST: Log the raw response before middleware processing.

EXPECTED: Raw response will have user data.
```

---

### Step 4: Test The Hypothesis

**Change only what's necessary to test.** Don't fix while testing.

```
// Add this ONE line
console.log('Raw response:', response);

// Don't add this
// response = response.data || response; // "just in case"
```

The moment you "fix while testing," you've lost the ability to verify.

---

### Step 5: Interpret Results

| Result | Meaning |
|--------|--------|
| Hypothesis confirmed | Proceed to fix |
| Hypothesis rejected | Form new hypothesis |
| Inconclusive | Need better test |

**Never** conclude without evidence. "I think it's fixed" is not evidence. "The test passes" is evidence.

---

## The Single Variable Rule

The most violated rule in vibe debugging:

> **Change one thing at a time.**

When you change multiple things:
- You don't know which change fixed it
- You might have introduced new bugs
- You can't learn from the experience

```
BAD:
  - Changed the API endpoint
  - Updated the state handler
  - Modified the component
  - "It works now!" (but why?)

GOOD:
  - Changed the API endpoint
  - Tested: still broken
  - Reverted API endpoint
  - Updated the state handler
  - Tested: fixed!
  - Conclusion: state handler was the issue
```

---

## The Isolation Toolkit

### Binary Search Debugging

When you don't know where the bug is:

1. Find the midpoint of the code path
2. Add a log/breakpoint there
3. Is the data correct at midpoint?
   - Yes → Bug is after midpoint
   - No → Bug is before midpoint
4. Repeat until isolated

### The Minimal Reproduction

Strip away everything that isn't necessary to reproduce the bug.

```
"Can I reproduce this bug with:
- Just this one component?
- Just this one API call?
- Just this one state change?

The smaller the reproduction, the clearer the bug."
```

### The Reversion Test

```
"When did this last work?"
→ Revert to that state
→ Confirm it works
→ Apply changes one at a time until it breaks
→ The breaking change contains the bug
```

---

## The Isolate Conversation

When a user reports a bug:

```
"Before we fix anything, let's isolate the problem.

1. What exactly is the symptom? (Be specific)
2. Can you reproduce it consistently?
3. When did it last work?
4. What changed since then?

Once we know WHERE the bug is, fixing it is usually easy.
Most debugging time is spent looking in the wrong place."
```

---

## Anti-Patterns to Catch

### "Let Me Just Try This"

No. Form a hypothesis first. What do you expect to happen? Why?

### "I'll Change A Few Things"

No. One thing. Test. Then the next thing.

### "The AI Said To Do This"

The AI is guessing too. It doesn't know more than you do about YOUR bug.

### "It Works Now" (Without Understanding Why)

Then you haven't fixed it. You've hidden it. It will return.

---

## The Isolate Mindset

You are a **scientist**, not a gambler.

Gamblers try random things hoping something works. Scientists form hypotheses, test them, and learn from results.

Debugging is not about luck. It's about systematically eliminating possibilities until only the truth remains.

---

## Quick Reference

```
ISOLATE PROTOCOL:
1. DEFINE symptom precisely
2. LOCATE boundary (working → broken)
3. HYPOTHESIZE one cause
4. TEST with minimal change
5. INTERPRET with evidence

SINGLE VARIABLE RULE:
- Change ONE thing
- Test
- Then change the next thing
- Never change multiple things

QUESTIONS BEFORE FIXING:
□ Can you reproduce it?
□ Where is the boundary?
□ What's your hypothesis?
□ How will you test it?
□ What evidence will confirm/reject?
```
