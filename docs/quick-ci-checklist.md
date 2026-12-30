# Two separate release gates
- Use an isolated synthetic database and generate a before and after snapshot under the same declared schema/migration rules.
- Verify key identity, per-field values/types, relationship integrity, and grouped decimal totals using DataLossCheck. Require the intended report's complete PASS.
- Capture actual app output for independent golden fixtures (integer cents for money where practical). Verify fields and values using ReleaseCheck Contract.
- Keep expected values separate from the application implementation; do not regenerate expected results just because a deployment changed.
- Fail closed on an incomplete report, missing evidence or a mismatch. Report-binding checks should confirm hashes and contract coverage; a successful actor execution is not sufficient.
- Never upload production or sensitive records; real backup/restore validation requires independent operational tests.
- Run live comparisons only with explicit budget and authorization; use free bundled examples to explore first. No secrets in source.
