# Upstream provenance and licensing

This directory contains an import of **Researchzy Paper Review** from the Researchzy Manuscript plugin.

- Upstream repository: https://github.com/Researchzy/Researchzy-academic-skills
- Upstream skill path: `plugins/researchzy-manuscript/skills/researchzy-paper-review/`
- Upstream source commit: [`99107a86152804092117ff67a248f56601bf1899`](https://github.com/Researchzy/Researchzy-academic-skills/commit/99107a86152804092117ff67a248f56601bf1899)
- Upstream skill manifest version: `1.0.0`
- Upstream Manuscript plugin version at import: `2.4.0`
- Imported on: 2026-12-14

The upstream skill files and supporting references/scripts/tests are retained. The local copy of `SKILL.md` has an added section titled **“Figure and PDF evidence gate (local adaptation)”** to require direct page/panel verification and to prevent definitive image-based comments when the source rendering was not inspected. This is a local modification; it is not represented as an upstream change.

## Licenses

- The Researchzy Manuscript plugin's `LICENSE` is Apache License 2.0 and is included in this directory.
- The upstream `scripts/LICENSE-MIT.txt` is also retained in the scripts directory.
- Preserve both license files and the upstream attribution when redistributing this imported material. Refer to the original repository for any later upstream changes.

## Important technical boundary

The bundled `scripts/review_check.py` validates the structured finding contract, checks manuscript quotations against supplied source files, and checks consistency of verdicts/findings. It does not verify the truth of a scientific claim or the correctness of a visual interpretation. The local figure gate is a procedural instruction to the reviewing agent, not an automated image-validation algorithm.
