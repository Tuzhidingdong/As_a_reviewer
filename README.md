# As_a_reviewer

A curated home for evidence-grounded academic manuscript peer-review skills.

## Available skill

- **[Researchzy Paper Review](.agents/skills/researchzy-paper-review/SKILL.md)** — review a manuscript against its evidence, audit numerical consistency, check novelty against retrieved literature, and produce structured findings/referee reports.

## Use

Open this repository as a project in an Agent Skills-compatible tool (including Codex), then invoke `$researchzy-paper-review` and provide the manuscript, any Supplementary Information, source data/code where available, and the target journal or venue.

The skill supports a pre-submission review of your own manuscript and a referee-report workflow for a manuscript under review. For a confidential referee manuscript, first confirm that the journal/editorial policy permits AI assistance before providing the file to an AI system.

## Requirements

- Python 3.10 or newer for the bundled report checker and tests.
- PyMuPDF (`python -m pip install pymupdf`) when the manuscript is supplied as PDF.
- Source files (`.tex`, `.md`, `.docx`, or `.txt`) are preferable for quote verification. Provide the PDF and SI as well when visual inspection of figures is required.

## Important limitation

The report checker validates finding structure and checks quoted passages against supplied manuscript files. It does **not** independently validate scientific reasoning or the interpretation of figure pixels. The local adaptation therefore requires explicit page/panel inspection and forbids definitive figure-based criticism when the original rendering cannot be inspected clearly.

The imported upstream files, attribution, and licenses are documented in [UPSTREAM.md](.agents/skills/researchzy-paper-review/UPSTREAM.md). See the skill's own `SKILL.md` and references for the full workflow.
