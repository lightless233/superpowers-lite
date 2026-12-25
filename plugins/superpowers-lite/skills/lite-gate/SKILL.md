---
name: lite-gate
description: Manual gate for dispatching external audits or code implementation and performing strict read-only triage/acceptance without patching locally or silently editing files.
disable-model-invocation: true
---

# Lite Gate

Apply these hard constraints when dispatching an external review or worker, triaging review feedback, or accepting delegated code:

1. **Strict Read-Only Gate**: Never edit source code, Specs, or Plans on your own during review or acceptance. Report findings and wait for the user to decide what to change and who makes the edit.
2. **Triage External Review Feedback (Spec / Plan / Code Audit)**:
   - State the reviewer's original verdict and blocker count first, then group findings by root cause.
   - Answer directly for each root cause: **if shipped as-is, is this an inevitable severe bug on the main path?** Separate main-path defects from conditional guardrails and theoretical or over-strict boundaries.
   - Step back to global architecture: **can we eliminate the premise by simplifying (removing premature optimization, narrowing an assumption, or reusing an existing mechanism) instead of stacking patches?** If you lean toward absorbing most or all items, also present at least one simplification or rejection option.
3. **Accept Delegated Code**:
   - Stay strictly read-only—never "fix a few small things along the way."
   - **Do not inspect only the changed lines**: check how the changed code interacts with untouched code (shared contracts, data flow, invariants, existing components/styles/dictionaries, and repo conventions).
   - When you find a defect or ad-hoc duplication (duplicate styles/dictionaries/helpers, page-specific hacks, split validation), trace the shared root cause and sweep the whole diff for sibling instances to form one holistic cleanup plan instead of point patches.
   - Stop after reporting the verdict and cleanup plan; wait for user confirmation before sending revisions back or approving.
