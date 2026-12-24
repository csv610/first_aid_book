# FIRST AID: A Comprehensive First Aid Reference Manual

**First Edition** | Following the 2024 AHA/ARC First Aid Guidelines, ILCOR 2025, and ERC Guidelines 2025

**Author:** Chaman Singh Verma

---

## Overview

A complete first aid reference manual designed for the Indian lay responder and general audiences worldwide. This book provides evidence-based, step-by-step guidance for managing common emergencies before professional medical help arrives.

The content covers practical first aid scenarios across diverse settings—home, workplace, roads, and fields—with specific attention to the Indian context including local emergency numbers, Good Samaritan laws, and region-specific hazards such as snakebites and heat-related illnesses.

## Key Features

- **Evidence-Based Guidelines**: Aligned with the 2024 AHA/ARC First Aid Guidelines, 2025 ILCOR Consensus on Science with Treatment Recommendations, and 2025 European Resuscitation Council Guidelines
- **Comprehensive Coverage**: 12 main chapters, 3 appendices, and 4 back matter sections spanning basic principles through disaster response and wilderness first aid
- **Indian Context**: Dedicated sections on India's nationwide emergency number (112), state-specific ambulance access, Good Samaritan protections, the Big Four venomous snakes, and NDMA disaster guidance
- **Pedagogical Design**: Review questions with answer key, skill practice checklists, and 29 practical scenarios
- **Visual Aids**: TikZ illustrations for CPR hand placement, AED pad positioning, infant choking, and recovery position
- **Quick Reference**: Emergency action cards, first aid kit checklist, and fillable report forms

## Book Structure

### Main Chapters

| # | Chapter | Topics |
|---|---------|--------|
| 1 | Introduction to First Aid | Purpose, Chain of Survival, Good Samaritan laws, psychological first aid |
| 2 | Basic First Aid Principles | Infection control, responsiveness assessment, wound care, bandaging, temperature control |
| 3 | Patient Assessment | Primary survey (ABC), secondary survey, vital signs, shock management, SBAR handover |
| 4 | Bleeding Control | Hemorrhage types, direct pressure, tourniquet application, embedded objects |
| 5 | CPR and Airway Management | Adult/child/infant CPR, AED use, choking relief, barrier devices |
| 6 | Medical Emergencies | Heart attack, stroke, seizures, diabetic emergencies, anaphylaxis, poisoning |
| 7 | Injury Management | Burns, fractures, sprains, head injuries, eye injuries, spinal injuries |
| 8 | Environmental First Aid | Heat illness, hypothermia, frostbite, drowning, marine envenomations, altitude sickness |
| 9 | Special Populations | Pediatric first aid, geriatric considerations, pregnancy emergencies, disabilities |
| 10 | Disaster Response | Triage (START), earthquakes, fires, floods, cyclones, pandemic response |
| 11 | Wilderness First Aid | Extended care, improvised splints, field wound care, evacuation decision-making |
| 12 | Practice Scenarios | 29 realistic case studies with model responses and review questions |

### Appendices

| Appendix | Content |
|----------|---------|
| A | Emergency Quick Reference Cards (14 emergency action summaries) |
| B | First Aid Kit Checklist (with usage instructions and maintenance schedule) |
| C | Emergency Report Form (fillable template with contact numbers) |

### Back Matter

- **Answer Key**: Solutions to all review questions (chapters 1-11) and scenario analyses
- **Bibliography**: 25 references from AHA, AAP, ILCOR, ERC, WHO, Indian government sources, and AIIMS
- **Glossary**: 70+ medical and first aid terms with concise definitions
- **Index**: 198+ indexed entries for quick reference

## Statistics

| Metric | Value |
|--------|-------|
| Main Chapters | 12 |
| Appendices | 3 |
| Back Matter Sections | 4 (answer key, bibliography, glossary, index) |
| LaTeX Source Lines | See the chapter and appendix files |
| PDF Pages | Determined by the current build |
| Glossary Entries | 70 |
| Bibliography Sources | 25 |
| Index Entries | 198+ |
| Practice Scenarios | 29 |
| Review Questions | 50+ |

## Guidelines & References

This manual follows current international and national guidelines:

- **2024 AHA/ARC First Aid Guidelines** — American Heart Association & American Red Cross
- **2025 ILCOR Consensus on Science with Treatment Recommendations**
- **2025 ERC Guidelines** — European Resuscitation Council
- **WHO First Aid Guidelines (2018)**
- **NDMA Guidelines** — National Disaster Management Authority, India
- **AIIMS NPIC** — National Poisons Information Centre, New Delhi
- **Good Samaritan protections** — Supreme Court decision (2016) and MoRTH Rules (2020), for road-accident assistance

## Building the PDF

### Prerequisites

- TeX Live (2023 or later) or MiKTeX
- `pdflatex` or `xelatex`

### Build Commands

```bash
# Run from the project root

# Clean build (3 passes for cross-references)
pdflatex -interaction=nonstopmode first_aid.tex
pdflatex -interaction=nonstopmode first_aid.tex
pdflatex -interaction=nonstopmode first_aid.tex
```

### Automated Build

```bash
# Using latexmk (if available)
latexmk -pdf -pdflatex="pdflatex -interaction=nonstopmode" first_aid.tex
```

## Usage

This book is designed for:

- **Individuals** seeking first aid knowledge for personal and family safety
- **Community health workers** and volunteers
- **School and workplace safety officers**
- **Outdoor enthusiasts** and travelers
- **Educators** teaching first aid certification courses

The quick reference appendix is ideal for laminating and keeping in first aid kits or vehicles.

## License

This work is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0).

## Disclaimer

This material is for informational and educational purposes only and does not constitute medical advice, diagnosis, or treatment. First aid should never replace professional medical evaluation or care. Always seek qualified medical attention for serious injuries, persistent symptoms, or uncertain situations.

---

**Repository:** [github.com/csv610/first_aid_book](https://github.com/csv610/first_aid_book)

**Version:** 1.0 | **Last Updated:** August 2026
