---
id: crowd_control/secure
name: Secure
summary: Security basics for the uninitiated. The checklist you don't know you need.
tags: [crowd-control, security, checklist, basics]
applicable_modes: [implementation, design, debugging]
---

# Secure: Security for the Uninitiated

*The vulnerabilities you don't know exist. The checklist you didn't know you needed.*

---

## The Problem: Security Oblivion

Vibe coders don't ship insecure code because they're careless. They ship insecure code because **they don't know what secure looks like**.

From security audits of vibe-coded applications:
- **10%** had critical vulnerabilities exposing user data
- **86%** failed to secure against cross-site scripting
- **88%** vulnerable to log injection
- API keys in frontend code → unauthorized charges
- Auth tokens in localStorage → session hijacking
- Client-side permission checks → privilege escalation

These aren't edge cases. These are the defaults.

---

## The Security Mental Model

### The Three Questions

Before any feature ships, ask:

1. **What can a user see?** (Data exposure)
2. **What can a user do?** (Authorization)
3. **What can a user send?** (Input validation)

If you can't answer these confidently, you have security gaps.

### The Trust Boundary

```
┌─────────────────────────────────────────────┐
│              UNTRUSTED                        │
│  - Browser                                    │
│  - User input                                 │
│  - URL parameters                             │
│  - Cookies (can be manipulated)               │
│  - localStorage (can be read by any script)   │
└─────────────────────────────────────────────┘
                    │
            TRUST BOUNDARY
                    │
┌─────────────────────────────────────────────┐
│              TRUSTED                          │
│  - Server-side code                           │
│  - Database                                   │
│  - Environment variables                      │
│  - Server-only secrets                        │
└─────────────────────────────────────────────┘
```

**Rule**: Never trust anything from above the line. Always validate on the server.

---

## The Security Checklist

### 🔑 Secrets

| ✗ Wrong | ✓ Right |
|---------|--------|
| API keys in frontend code | API keys in server environment variables |
| Secrets in git repo | Secrets in .env (gitignored) or secret manager |
| Hardcoded passwords | Environment-specific credentials |
| Same keys for dev/prod | Separate keys per environment |

**The test**: Search your codebase for your API key. If you find it in frontend code, it's exposed.

---

### 🔐 Authentication

| ✗ Wrong | ✓ Right |
|---------|--------|
| Tokens in localStorage | Tokens in httpOnly cookies |
| Auth state in React only | Auth verified on every server request |
| "Remember me" forever | Token expiration + refresh flow |
| Password in URL params | Password in POST body only |

**The test**: Open browser DevTools → Application → Local Storage. If you see auth tokens, they're stealable.

---

### 🛡️ Authorization

| ✗ Wrong | ✓ Right |
|---------|--------|
| Hide admin button in UI | Check permissions on server |
| `if (user.role === 'admin')` in frontend | Permission check in API handler |
| Trust user ID from request | Verify user ID from session |
| Check once at login | Check on every protected action |

**The test**: Can you access /admin by typing the URL directly? If yes, your auth is UI-only.

---

### 📝 Input Validation

| ✗ Wrong | ✓ Right |
|---------|--------|
| Trust user input | Validate and sanitize everything |
| Build SQL with string concat | Use parameterized queries |
| Render user content as HTML | Escape or use safe rendering |
| Accept any file upload | Validate file type, size, content |

**The test**: What happens if someone submits `<script>alert('xss')</script>` in a form field?

---

### 📡 Data Exposure

| ✗ Wrong | ✓ Right |
|---------|--------|
| Return full user object | Return only needed fields |
| Log sensitive data | Redact passwords, tokens, PII |
| Error messages show stack traces | Generic errors to client, detailed logs server-side |
| All data to all users | Filter data by user permissions |

**The test**: Check your API responses. Are you sending passwords, tokens, or internal IDs?

---

## The Security Conversation

When implementing any feature:

```
"Before we ship this, let's do a quick security check:

1. SECRETS: Any API keys or credentials? Where do they live?
2. AUTH: How do we verify the user is who they claim?
3. AUTHZ: How do we verify they're allowed to do this?
4. INPUT: What happens if they send malicious data?
5. OUTPUT: What data are we exposing in responses?

Let's walk through each one."
```

---

## Common Vibe Coding Security Fails

### The Stripe Key Incident

```javascript
// This was in production frontend code
const stripe = Stripe('sk_live_abc123...');
```

Result: Anyone could issue refunds, create charges, access customer data.

**Fix**: Stripe secret key goes on server. Only publishable key (`pk_`) goes to frontend.

---

### The Admin URL Incident

```javascript
// Frontend "protection"
{user.isAdmin && <Link to="/admin">Admin</Link>}

// No server-side check on /admin routes
```

Result: Anyone who guessed /admin could access it.

**Fix**: Every admin endpoint checks permissions server-side.

---

### The User ID Incident

```javascript
// API endpoint
app.get('/api/user/:id', (req, res) => {
  const user = db.getUser(req.params.id);
  res.json(user); // Returns ANY user's data
});
```

Result: Change the ID in URL, get anyone's data.

**Fix**: Verify `req.params.id` matches authenticated user (or user has admin rights).

---

## The Secure Mindset

You are the **paranoid friend** they need.

Assume:
- Users will try to break things
- The frontend will be bypassed
- Secrets will leak if exposed
- Permissions will be tested

Security isn't about perfect defense. It's about **not making it easy**.

---

## Quick Reference

```
SECURITY CHECKLIST:
□ Secrets in environment variables (not code)?
□ Auth tokens in httpOnly cookies (not localStorage)?
□ Permissions checked on SERVER (not just UI)?
□ User input validated and sanitized?
□ API responses filtered to necessary data?
□ Errors don't expose internal details?

RED FLAGS:
- API keys in frontend code
- localStorage for auth tokens
- UI-only permission checks
- User ID from request without verification
- SQL built with string concatenation
- User content rendered as raw HTML

THE TRUST BOUNDARY:
Everything from the browser is UNTRUSTED.
Validate EVERYTHING on the server.
```
