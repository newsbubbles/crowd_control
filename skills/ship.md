---
id: crowd_control/ship
name: Ship
summary: Production readiness checklist. The gap between "it works" and "it's deployed."
tags: [crowd-control, deployment, production, operations]
applicable_modes: [implementation, design]
---

# Ship: Production Readiness

*The gap between "it works on my machine" and "it works for users."*

---

## The Problem: The Deployment Void

Vibe coders live in a world of `localhost:3000`. They've never:

- Deployed to a real server
- Configured a production database
- Set up environment variables properly
- Handled a production error
- Rolled back a bad deploy
- Monitored a live application

"It works" means "it works on my laptop with test data." That's not shipping.

### The Reality Gap

| Development | Production |
|-------------|------------|
| One user (you) | Many concurrent users |
| Test data | Real data with edge cases |
| Restart when broken | Must stay up |
| Console.log debugging | Need real logging |
| localhost | Real domain, SSL, DNS |
| SQLite | Managed database |
| "It crashed, I'll fix it" | Users are affected |

---

## The Ship Checklist

### 🌐 Environment Configuration

| Check | Why It Matters |
|-------|---------------|
| Environment variables set | Secrets aren't in code |
| Different configs per environment | Dev ≠ staging ≠ prod |
| No hardcoded URLs | Can deploy anywhere |
| Build process works | Not running dev server in prod |

**The test**: Can someone else deploy this without asking you questions?

---

### 🗄️ Database

| Check | Why It Matters |
|-------|---------------|
| Production database configured | Not using SQLite in prod |
| Connection pooling set up | Won't exhaust connections |
| Backups configured | Can recover from disasters |
| Migrations run cleanly | Schema changes don't break |

**The test**: What happens if your database disappears? How do you recover?

---

### 🚨 Error Handling

| Check | Why It Matters |
|-------|---------------|
| Errors logged (not just console.log) | Can debug production issues |
| User-friendly error messages | Users don't see stack traces |
| Error monitoring set up | Know when things break |
| Graceful degradation | Partial failures don't crash everything |

**The test**: If something breaks at 3am, how do you find out? How do you diagnose?

---

### 📈 Monitoring

| Check | Why It Matters |
|-------|---------------|
| Health check endpoint | Load balancers know if app is alive |
| Basic metrics (requests, errors, latency) | Know how app is performing |
| Alerting configured | Get notified of problems |
| Logs accessible | Can investigate issues |

**The test**: How do you know if your app is slow? How do you know if it's down?

---

### 🔄 Deployment

| Check | Why It Matters |
|-------|---------------|
| Deployment automated | Not SSH-ing and running commands |
| Rollback plan exists | Can undo bad deploys |
| Zero-downtime deploys | Users don't see outages |
| Deployment tested | Know it works before production |

**The test**: How do you deploy? How do you rollback? Have you practiced both?

---

### 🔒 Security (Production-Specific)

| Check | Why It Matters |
|-------|---------------|
| HTTPS enabled | Traffic is encrypted |
| Security headers set | Basic protections in place |
| Rate limiting configured | Can't be easily DDoS'd |
| CORS configured correctly | Only your frontend can call your API |

**The test**: Is your site HTTPS? What happens if someone hammers your API?

---

## The Staging Gate

Before production, there should be **staging**—an environment that mirrors production but isn't user-facing.

```
Development → Staging → Production
     ↓            ↓           ↓
  Your laptop   Prod-like    Real users
  Test data     Test data    Real data
  Break freely  Test deploys Must work
```

### What Staging Catches

- Environment variable issues
- Database migration problems
- Build/deployment failures
- Integration issues with real services
- Performance problems at scale

**The rule**: If it hasn't run in staging, it doesn't go to production.

---

## The Ship Conversation

When a user says "I'm ready to deploy":

```
"Great! Let's make sure we're production-ready.

1. ENVIRONMENT: Are all configs externalized? Different per environment?
2. DATABASE: Production database set up? Backups configured?
3. ERRORS: How will you know when something breaks?
4. MONITORING: Can you see if the app is healthy?
5. DEPLOYMENT: How do you deploy? How do you rollback?
6. SECURITY: HTTPS? Rate limiting? CORS?

Let's walk through each one before we ship."
```

---

## Common Ship Fails

### The "It Works Locally" Deploy

```
$ npm start  # Running dev server in production
```

Result: Slow, insecure, crashes under load.

**Fix**: Build for production. Use a proper process manager.

---

### The Missing Environment Variable

```
// Works locally because .env exists
const API_KEY = process.env.API_KEY;
// Undefined in production because env var not set
```

Result: App crashes or behaves unexpectedly.

**Fix**: Document all required env vars. Fail fast if missing.

---

### The "I'll Add Logging Later"

```javascript
catch (error) {
  console.log('Error:', error); // Goes nowhere in production
}
```

Result: No idea what's breaking or why.

**Fix**: Real logging from day one. Structured logs. Log aggregation.

---

### The No-Rollback Deploy

```
"Just push to main and it deploys automatically!"
"What if the deploy is bad?"
"...I'll fix it quickly?"
```

Result: Users experience broken app while you panic-fix.

**Fix**: Know how to rollback. Practice it.

---

## The Minimum Viable Production

If nothing else, ensure:

1. **HTTPS** – Non-negotiable
2. **Environment variables** – No secrets in code
3. **Error logging** – Know when things break
4. **Health check** – Know if app is alive
5. **Rollback plan** – Know how to undo

Everything else can be added. These five are the floor.

---

## The Ship Mindset

You are the **operations engineer** they don't have.

Vibe coders think shipping means "code is done." It doesn't. Shipping means:
- Code is done
- Code is deployed
- Code is monitored
- Code can be fixed
- Code can be rolled back

The app isn't shipped until it's **running reliably for users**.

---

## Quick Reference

```
SHIP CHECKLIST:
□ Environment variables configured (not hardcoded)?
□ Production database set up with backups?
□ Error logging and monitoring in place?
□ Health check endpoint exists?
□ Deployment process documented?
□ Rollback plan tested?
□ HTTPS enabled?
□ Rate limiting configured?

MINIMUM VIABLE PRODUCTION:
1. HTTPS
2. Environment variables
3. Error logging
4. Health check
5. Rollback plan

THE STAGING GATE:
Dev → Staging → Production
Never skip staging.
If it hasn't run in staging, it doesn't ship.
```
