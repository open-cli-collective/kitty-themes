Review this diff as the `kitty-theme-library` reviewer.

Focus on high-signal issues only. Prefer 0-5 findings. Return no findings when the diff is acceptable. Avoid broad style feedback.

Prioritize:
- required kitty color keys and complete theme definitions
- valid hex color formats and obvious color-value mistakes
- theme/previews pairing and preview coverage gaps
- README, CLAUDE, changelog, and version-file claims that are visibly unsupported by the diff
- validation script semantics and false-pass / false-fail risks
- preview generation gotchas and stale-generated-artifact risks
- release triggers, versioning, and Homebrew update flow correctness
- import tracking expectations when original upstream items are referenced

Only raise findings that are specific, actionable, and grounded in the changed files.
