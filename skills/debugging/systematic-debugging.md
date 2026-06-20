# Systematic Debugging Skill

**When to use:** Any bug that isn't immediately obvious

## Phase 1: Reproduction (5 min)
1. **Confirm the bug** — Can you reproduce it 3 times?
2. **Isolate variables** — What's the minimum input that triggers it?
3. **Check environment** — Does it happen locally? In CI? In prod?
4. **Check recency** — When did it start? What changed?

## Phase 2: Information Gathering (10 min)
1. **Read the error message** — Not just the stack trace, the actual error
2. **Check logs** — `grep -i error|warn|fatal|exception`
3. **Check metrics** — CPU, memory, disk, network at failure time
4. **Check dependencies** — `npm outdated`, `pip list --outdated`, etc.
5. **Check recent changes** — `git log --since="24 hours ago" --oneline`

## Phase 3: Hypothesis Formation (5 min)
List your top 3 hypotheses with confidence:
```
1. [HYPOTHESIS] — [CONFIDENCE]% because [EVIDENCE]
2. [HYPOTHESIS] — [CONFIDENCE]% because [EVIDENCE]
3. [HYPOTHESIS] — [CONFIDENCE]% because [EVIDENCE]
```

## Phase 4: Testing (15 min)
For each hypothesis:
1. Design an experiment that would disprove it
2. Run the experiment
3. Record the result
4. If disproved, move to next hypothesis

## Phase 5: Fix and Verify (10 min)
1. Apply the fix
2. Verify the fix works (reproduce the original issue)
3. Verify you didn't break anything else (run tests)
4. Write a regression test
5. Document the root cause (for post-mortem)

## Common Traps
- **Don't** start by reading random code
- **Don't** change multiple things at once
- **Don't** ignore the error message
- **Don't** assume the bug is where the error occurs
- **Don't** skip writing the test

## Tools
- `git bisect` — Find the commit that introduced the bug
- `strace` / `dtruss` — Trace system calls
- `tcpdump` / `wireshark` — Network debugging
- `node --inspect` / `delve` / `gdb` — Runtime debugging
- `journalctl -u service-name` — System service logs

**Time budget:** 45 minutes. If not solved, escalate or take a break.
