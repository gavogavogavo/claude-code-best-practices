# Plan Mode: Think Before You Build

## What This Solves

You ask Claude to build something complex. It immediately writes code. Three files later, you realize the architecture is wrong. Now you're stuck refactoring or starting over.

**Plan Mode forces Claude to think through the approach before writing code.**

---

## How to Use It

In Claude Code:
```
/plan
```

Or start your prompt with:
```
Plan mode: Build a [FEATURE]...
```

Claude outputs a structured plan instead of code. You review, refine, then say "implement it."

---

## When to Use Plan Mode

**Use it for:**
- New projects or major features
- Database schema design
- Multi-file changes
- Anything you'd whiteboard first

**Skip it for:**
- Bug fixes with obvious solutions
- Small, isolated changes
- Single-file edits

---

## Example

**Without plan mode:**
```
You: Build an event indexer for Morpho

Claude: [immediately writes 400 lines across 5 files]

You: Wait, I wanted PostgreSQL not SQLite...
```

**With plan mode:**
```
You: Plan mode: Build an event indexer for Morpho Blue.
Requirements:
- Track Supply and Withdraw events
- Store in PostgreSQL
- Handle chain reorgs

Give me the implementation plan first.

Claude:
## Plan

### Database Schema
- events table: id, type, block_number, tx_hash, data
- checkpoints table: last_processed_block

### File Structure
- /src/indexers/morpho.ts
- /src/db/schema.ts
- /src/services/reorg.ts

### Reorg Handling
- Store block hash with each event
- On new block, verify parent hash matches
- If mismatch, delete events from diverged blocks

Shall I implement?

You: Yes, but use Drizzle ORM, not raw SQL.

Claude: [implements with correct architecture]
```

---

## The Staff Engineer Trick

Use a second Claude to review the first Claude's plan.

**Terminal 1:**
```
Plan mode: Design [FEATURE]
[Claude outputs plan]
```

**Terminal 2:**
```
You're a senior engineer. Review this plan and poke holes in it:

[paste plan]

What edge cases are missed? What could go wrong?
```

Second Claude critiques. You take feedback back to first Claude.

---

## Re-Plan When Stuck

If Claude keeps making the same mistakes or the code is getting tangled:

```
Stop. This approach isn't working.

Plan mode: Given what we now know about [PROBLEM], 
design a new approach that avoids [ISSUES].
```

Don't keep pushing on broken architecture. Step back and re-plan.

---

## Summary

1. **Use plan mode for complex work** — Architecture decisions, multi-file features
2. **Review before implementing** — Catch wrong assumptions early
3. **Use a second Claude to review** — Fresh perspective finds gaps
4. **Re-plan when stuck** — Better than endless refactoring