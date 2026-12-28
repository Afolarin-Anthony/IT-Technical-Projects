# Laptop Charger Cable Repair and Electrical Troubleshooting

> **Project type:** IT hardware maintenance · Electronics repair · Electrical diagnostics  
> **Documentation release:** v1.0.0  
> **Functional outcome:** Following correction of a conductor-identification error, the adapter powered the laptop and the project author reports that the battery reached 100%.

A practical technical case study documenting the inspection and repair of a damaged laptop-adapter output cable, an incorrect conductor connection identified during functional testing, the corrective action, and subsequent electrical and laptop tests.

**PDF case study:** [Read the seven-page technical case study](docs/project-case-study.pdf).

## Project at a glance

| Field | Recorded information |
|---|---|
| Equipment | Dell laptop AC/DC power adapter |
| Rated output used for comparison | 19.5 V DC (from the project notes; label details were not fully legible) |
| Reported fault | Worn/torn cable near the adapter casing/strain-relief area; laptop would not charge |
| Repair activity | Damaged cable section removed and conductors re-terminated by soldering |
| Initial voltage observation | 19.66 V DC (photographically documented) |
| Corrected voltage observations | 19.59 V and 19.60 V DC (reported by the project author; no photographs supplied) |
| Functional outcome | Laptop powered successfully; project author reports that the battery reached 100% |
| Main learning | Continuity alone does not establish that each conductor is connected to the correct terminal |

**Scope note:** This is a record of a successful functional test, not an electrical safety certification. Load performance, insulation resistance, dielectric strength, output ripple, thermal behaviour and long-term reliability were not measured or are not documented in the available evidence. The adapter's full model and label specifications could not be read reliably from the supplied photograph.

## Project summary

The adapter had a worn/torn section of cable near the point where the cable entered the casing. The cable was shortened past the damaged section, its conductors were prepared, and the connection was soldered again. During the initial repair, the positive-voltage conductor and the identification/data-signal conductor were mixed up. The adapter did not initially power the laptop. The project author reopened the casing, corrected the conductor connections, rechecked the DC output and repeated the laptop test. The laptop then powered successfully and charged; the project author reports that it reached 100%.

The initial DC measurement was 19.66 V. After correcting the wiring, the project author reported readings of 19.59 V and 19.60 V. The available photographs show the initial 19.66 V measurement and laptop charging progression up to 97%; the corrected readings and 100% completion are author-reported rather than photographically evidenced. The available evidence does not establish why the initial and corrected readings differed.

## Selected evidence

### Internal inspection

![Opened adapter showing internal assembly](images/evidence/evidence-01-opened-adapter-view.jpg)

### Damaged cable area

![Cable near the adapter strain relief](images/evidence/evidence-16-cable-damage-near-strain-relief.jpg)

### Initial voltage reading

![Initial multimeter reading of 19.66 volts](images/evidence/evidence-05-initial-voltage-reading-19-66v-a.jpg)

### Functional test

![Laptop startup screen](images/evidence/evidence-08-laptop-startup.jpg)

## Documentation map

- [Project case study PDF](docs/project-case-study.pdf)
- [01 — Project overview](docs/01-project-overview.md)
- [02 — Problem statement and objectives](docs/02-problem-statement-and-objectives.md)
- [03 — Tools, equipment and safety](docs/03-tools-equipment-and-safety.md)
- [04 — Repair methodology](docs/04-repair-methodology.md)
- [05 — Troubleshooting and corrective action](docs/05-troubleshooting-and-corrective-action.md)
- [06 — Testing and validation](docs/06-testing-and-validation.md)
- [07 — Results and lessons learned](docs/07-results-and-lessons-learned.md)
- [08 — Evidence register](docs/08-evidence-register.md)
- [09 — Limitations and validation boundaries](docs/09-limitations-and-validation-boundaries.md)
- [Authorship and AI-assistance disclosure](AUTHORSHIP-AND-AI-DISCLOSURE.md)
- [Educational Use Only Licence](LICENSE.md)
- [Documentation standards](DOCUMENTATION-STANDARDS.md)
- [References](references/README.md)
- [Project citation metadata](CITATION.cff)

## Repository structure

```text
laptop-charger-cable-repair/
├── README.md
├── LICENSE.md
├── AUTHORSHIP-AND-AI-DISCLOSURE.md
├── DOCUMENTATION-STANDARDS.md
├── CITATION.cff
├── CHANGELOG.md
├── CHECKSUMS-SHA256.txt
├── .gitignore
├── docs/                 # Modular technical documentation and PDF case study
├── images/evidence/      # Original project photographs supplied by the author
├── records/              # Test log and evidence metadata
├── references/           # External material consulted during the project
└── templates/            # Generic templates for separate future projects
```

## Safety and responsible-use note

This project involved opening a mains-powered AC/DC adapter. Such equipment can contain hazardous circuitry and stored electrical energy even when unplugged. The original notes also record using gasoline on the casing and a knife during opening. These are documented as historical actions, **not recommended procedures**. Gasoline is highly flammable and must not be used as an electronics cleaning or casing-opening solvent. Any adapter repair requires appropriate competence, safe isolation, suitable tools and reliable restoration of insulation, strain relief and enclosure integrity. If the casing, insulation, conductor separation or strain relief cannot be restored reliably, the adapter should be replaced rather than returned to service.

## Authorship and AI assistance

The repair, project photographs, first-hand observations and reported test outcomes were supplied by **Afolarin James Anthony**. OpenAI ChatGPT provided substantial assistance with the documentation structure, drafting, editing, repository organisation and templates. The project author reviewed and approved the final account and remains responsible for the factual claims. The AI system did not perform the repair, take photographs, operate test equipment or independently verify physical results. Full details are recorded in [AUTHORSHIP-AND-AI-DISCLOSURE.md](AUTHORSHIP-AND-AI-DISCLOSURE.md).

## Educational use and rights

Copyright and related rights are reserved to the extent held or controlled by the project author. The repository grants a limited, non-commercial educational-use permission under [LICENSE.md](LICENSE.md). Commercial use, standalone image reuse, modification, public mirroring and AI/ML training require separate written permission, subject to applicable law and any rights that cannot lawfully be restricted. The licence does not claim exclusive rights over material that may not qualify for copyright protection.

## Project author

**Afolarin James Anthony**  
Physical repair, photographs, first-hand observations and project evidence: Afolarin James Anthony.  
Documentation: prepared by Afolarin James Anthony with substantial AI-assisted drafting and editorial support from OpenAI ChatGPT.
