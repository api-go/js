# @go/js

### Realtime log integration (unreleased, 2026-11-12)

Released in v1.5.19 with published dependencies and no development replacements. File logs use paired .gz/.dict files; read through logv or embedded commands. Keep both files together; NoCompress retains plaintext.


### Release v1.5.19 — 2026-11-12

Released GitHub dependencies; no local development replacements. Full tests and benchmarks validated with GOWORK=off.

v1.5.20: dependency alignment with safe v1.5.6 / crypto v1.5.11. Development uses explicit local replacements; remove before release. Public API unchanged.

Release v1.5.20: verified with published dependencies and GOWORK=off; all temporary replacements have been removed. Earlier development-validation notes describe historical local checks.

## v1.5.21

Uses log v1.5.26 with a shared queue and ordered writes per file.
