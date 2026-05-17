# Human-In-The-Loop — Core Design

## The Model

VITRA is **not** automated. It's **human-led with optional AI assistance**.

```
Layer 0: HUMAN decides (which photos, where)
Layer 1: TECHNICAL prepares (sizing, batching)
Layer 2:
  Auto-suggest ← AI
    ↓
  HUMAN VALIDATES ← GATE 1
    ↓
  HUMAN ANSWERS QUESTIONS ← GATE 2
    ↓
  Consolidate ← AI (post-approval)
    ↓
  HUMAN REVIEWS ← GATE 3
    ↓
  Memory report
    ↓
  HUMAN KEEPS/DELETES ← GATE 4
```

---

## Gate Principles

### Gate 1 — Suggestions Validation
System suggests. **Human reviews and approves/rejects/modifies**.

### Gate 2 — Human Input
System asks questions. **Only human can answer**. No guessing.

### Gate 3 — Consolidation Review
System consolidates. **Human reviews and approves**.

### Gate 4 — Final Decision
System presents result. **Human keeps, revises, or deletes**.

---

## No Automation Without Validation

> No step proceeds without explicit human approval

Human is always in control.

---

## Why Human-In-The-Loop?

**Accuracy** : Humans know memory context better than AI  
**Privacy** : Human sees what's happening  
**Reliability** : Clear cause-effect  
**Accountability** : Human responsible for decisions
