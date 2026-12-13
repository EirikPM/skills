---
description: Foreslå neste lille, deploybare steg i arbeidet
agent: advisor
---

Current repository state:

```
!`git status --short`
```

Recent commits:

```
!`git log --oneline -8`
```

Propose the ONE next smallest coherent step, per the `incremental-delivery` skill. If a `PLAN.md`
exists, align with it (and flag drift). Deliver: goal in one sentence, files touched, a short
sketch of the change, how to verify, and a draft conventional commit message.

Then ask for approval. Do not implement. $ARGUMENTS
