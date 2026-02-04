# Advanced Prompting Techniques

## Core Idea

Don't prompt Claude like you're filling out a form. Prompt it like you're collaborating with a junior engineer who needs context and clear direction.

---

## Technique 1: Challenge Claude

Make Claude your adversarial reviewer before merging.

**"Grill me" prompt:**
```
Grill me on these changes. For each file:
- What could go wrong?
- What edge cases aren't handled?
- Are there race conditions?

Don't approve until you're confident this is solid.
```

**"Prove it" prompt:**
```
Prove to me this works. Diff the behavior between main and this branch.
Show me evidence, not assertions.
```

---

## Technique 2: Ask for the Elegant Solution

Claude's first implementation often works but is ugly. After it works:

```
This works but it's ugly.

Knowing everything you know now about the codebase structure 
and existing patterns, scrap this and give me the elegant solution.
```

First attempt bolts on functionality. Elegant solution integrates with existing patterns.

---

## Technique 3: Reduce Ambiguity

**Bad (Claude has to guess):**
```
Add Gearbox support
```

**Good (Claude knows exactly what to do):**
```
Add Gearbox V3 support.

Contracts:
- CreditFacade: 0x1234...

Events to track:
- OpenCreditAccount(address borrower, address account)
- CloseCreditAccount(address account)

Follow the pattern in /src/indexers/morpho.ts.
Add endpoints: GET /gearbox/accounts
```

More specific prompt = fewer iterations.

---

## Technique 4: Chain of Thought

For complex problems, make Claude think step by step:

```
I need to implement reorg handling. Think through this:

1. How can we detect a reorg happened?
2. What data needs to be invalidated?
3. How do we re-sync efficiently?
4. What about writes happening during a reorg?

Think through each step before proposing a solution.
```

Prevents Claude from jumping to implementation before understanding the problem.

---

## Technique 5: Iterative Refinement

Don't ask for everything at once.

**Pass 1:** 
```
Quick implementation of [FEATURE]. Happy path only.
```

**Pass 2:**
```
Now harden it. Handle: [EDGE CASE 1], [EDGE CASE 2], [EDGE CASE 3].
```

**Pass 3:**
```
Now optimize. Can we batch these calls? Cache anything?
```

**Pass 4:**
```
Now document. Add comments explaining the non-obvious parts.
```

Builds understanding incrementally. Better results than one mega-prompt.

---

## Technique 6: Persona Prompts

Have Claude adopt a specific perspective:

**Security auditor:**
```
You're a security auditor. Find every vulnerability in this code.
Be paranoid. Assume attackers are sophisticated.
```

**Performance engineer:**
```
You're optimizing for high throughput. Find every bottleneck.
Target: 10,000 events/second.
```

**New hire:**
```
Pretend you're new to this project. What's confusing? 
What's undocumented? Fix the gaps.
```

---

## Anti-Patterns

**Over-prompting:**
```
❌ Write a function that takes an address as input, the address 
should be a string, returns the balance, use viem not ethers, 
return type bigint, add error handling, cache for 5 minutes...
```

Put conventions in CLAUDE.md. Keep prompts focused:
```
✅ Get wallet ETH balance with 5-minute caching.
```

**Vague problems:**
```
❌ The indexer is slow. Fix it.

✅ The indexer processes 100 events/sec, need 1000. 
   Profile and identify top 3 bottlenecks.
```

---

## Summary

1. **Challenge Claude** — "Grill me", "prove it", make it adversarial
2. **Ask for elegance** — First attempt works, second attempt fits
3. **Be specific** — Ambiguity wastes iterations
4. **Think step by step** — For complex problems
5. **Iterate** — Happy path → edge cases → optimization → docs
6. **Use personas** — Security auditor, performance engineer, new hire