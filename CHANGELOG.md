# Changelog

Changes to the library are recorded here. Repository releases use `vMAJOR.MINOR.PATCH` tags; individual skills and report schemas may have separate versions.

## Unreleased

- Allow AMARK, VERS, and independent reviews to be conducted by separate host subagents. A subagent counts as independent only when it did not implement the change and starts from a fresh context. `--trust-reviews` remains the user's attestation.
- Diagnose blocked verification, resolve authorized prerequisites, and return to verification when relevant inputs or evidence change while preserving acceptance gates.
- Add a reproducible VERS demo with failing, blocked, and synthetic-pass scenarios and golden expectations.
- Add CI checks for Markdown, shell scripts, report schemas and the demo.
- Add host installation and contributor guides, and refresh the README.
