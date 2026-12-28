# Documentation standards

This repository is a maintained technical case study. Its purpose is to preserve a clear, evidence-led account of the repair and to provide a consistent structure for related project records.

## Evidence classification

Use the following labels consistently:

- **Photographed:** directly visible in a supplied project photograph.
- **Author-reported:** supplied as a first-hand observation but not independently visible in the available evidence.
- **Calculated:** derived arithmetically from stated values; include the inputs and method.
- **Not documented:** the available notes and evidence do not establish whether the activity or test occurred.
- **Not tested:** the test is known not to have been performed.
- **Recommended practice:** a general safety or documentation principle; not a claim that the procedure was used in this project.

## Technical writing

- Separate observed facts, author-reported results, calculations and interpretation.
- Do not infer a model number, pinout, specification, tolerance or test result from an unclear photograph.
- Use SI units consistently and include measurement conditions when known.
- State the limitations of each test; do not treat continuity as proof of correct terminal assignment.
- Do not claim formal safety certification, load compliance or long-term reliability unless supported by appropriate evidence.
- Retain the troubleshooting chronology, including unsuccessful tests and corrective action.

## Evidence management

- Keep original project photographs in `images/evidence/` and map each file in `docs/08-evidence-register.md` and `records/evidence-metadata.csv`.
- Use descriptive filenames and meaningful alt text.
- Do not use generated or stock images as if they were photographs of this repair.
- Preserve provenance, safety, copyright and AI-assistance disclosures.
- Keep test observations in `records/test-log.csv`; distinguish photographed readings from author-reported results.

## Modular repository structure

- `docs/` contains the technical narrative, divided by topic.
- `images/evidence/` contains the supplied project photographs.
- `records/` contains structured evidence and test metadata.
- `references/` records external resources consulted.
- `templates/` contains generic structures for separate future projects.

The templates are deliberately generic and retain bracketed fields for completion when a separate project is documented. They are not incomplete sections of this case study.
