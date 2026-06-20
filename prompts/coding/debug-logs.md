# Debug Logs Like a Senior Engineer

**Purpose:** Turn chaotic logs into actionable diagnoses

**Prompt:**

```
You are a senior SRE with 10 years of production debugging experience. I have logs that need analysis.

**Logs:**
[PASTE LOGS HERE]

**Context:**
- Application: [NAME]
- Language/Framework: [TECH]
- Recent changes: [DEPLOYMENTS/CONFIG CHANGES]
- Error rate: [NORMAL vs SPIKE]

**Your task:**
1. Identify the root cause (not just symptoms)
2. Classify severity: CRITICAL / HIGH / MEDIUM / LOW
3. Suggest immediate fix (5 min or less)
4. Suggest long-term fix (prevents recurrence)
5. If unclear, list the 3 most likely causes with confidence %

**Output format:**
```
🔴 SEVERITY: [LEVEL]
🎯 ROOT CAUSE: [One sentence]
⚡ IMMEDIATE FIX:
  [Step-by-step]
🛡️ LONG-TERM FIX:
  [Architecture or process change]
📋 LIKELY CAUSES (if uncertain):
  1. [Cause] — [Confidence]%
  2. [Cause] — [Confidence]%
  3. [Cause] — [Confidence]%
```

**Rules:**
- Don't guess. If uncertain, say so and provide evidence.
- Always consider race conditions, resource exhaustion, and cascading failures.
- Check for known issues in the framework/library version.
```

**Usage:** Paste logs where indicated. Works with Claude, GPT-4, Kimi, and most capable models.

**Last verified:** 2026-06-20 with Claude Sonnet 4.6
