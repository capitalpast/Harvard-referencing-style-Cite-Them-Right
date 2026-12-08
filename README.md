# How to Cite Sources in Cite Them Right Harvard Referencing

Rules and a Claude skill that turn a **file, link, photo or copied text** into a correct Harvard reference in **Cite Them Right (13th edition, 2025)** style, as required at **Anglia Ruskin University (ARU)**: a reference-list entry plus an in-text citation.

## Contents

| File | Purpose |
|---|---|
| [`skill/harvard-cite-them-right-aru/SKILL.md`](skill/harvard-cite-them-right-aru/SKILL.md) | Claude skill: workflow, global rules, templates and examples for about 70 source types with CTR 13 section numbers, legacy-style check, output format |
| [`project-instructions.md`](project-instructions.md) | Short version to paste into a Claude project as project instructions |
| [`docs/tests/test-run-2-ctr13-book.md`](docs/tests/test-run-2-ctr13-book.md) | Test run with 31 sources (books, social media, AI, images, film, archives, maps …) checked against the 13th-edition book |
| [`docs/recherche-bericht-ctr-13-aru.md`](docs/recherche-bericht-ctr-13-aru.md) | Earlier research report from university guides: ARU guidance, changes from the 12th to the 13th edition, sources |
| [`docs/research-notes/`](docs/research-notes/) | Raw research notes by topic |

## How to use it

1. **As a skill:** save the skill in Claude (Settings → Skills). Then paste into a chat: "Harvard reference please" plus a link, PDF, photo of the title page or copied text.
2. **As a project:** create a Claude project and paste the text from `project-instructions.md` as project instructions.

Claude replies with the source type, the reference-list entry, the in-text citation and a list of missing or uncertain details.

## Key rules at a glance

- ARU has used **Cite Them Right Harvard** since September 2022, now the **13th edition**. The old "ARU Harvard" style no longer applies.
- 13th edition: **no place of publication**, titles in **sentence case** in the reference list, paragraph numbers (`para.`) allowed as locators.
- `Cottrell, S. (2019) *The study skills handbook*. 5th edn. Red Globe Press.`
- `Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275–290. Available at: https://doi.org/10.1177/1524500419882391`
- In-text: `(Cottrell, 2019, p. 12)` · `(Larson and Farac, 2019)` · 4+ authors `(Wong et al., 2015)` · video `(TED, 2024, 15:50)`

## Notes

The skill was checked against the 13th-edition book (Pears and Shields, 2025). Templates marked ⚠ (for example comments on social media posts) have no example in the book and should be checked in Cite Them Right Online (ARU login).

## Sources

- Pears, R. and Shields, G. (2025) *Cite them right: the essential referencing guide*. 13th edn. Bloomsbury Academic.
- [Cite Them Right Online](https://www.citethemrightonline.com/) (updated to the 13th edition on 31 July 2025)
- The Open University: [Quick guide to Harvard referencing (Cite Them Right)](https://university.open.ac.uk/library/referencing-and-plagiarism/quick-guide-to-harvard-referencing-cite-them-right)
- Anglia Ruskin University: [Harvard referencing (CTR)](https://anglia.libguides.com/harvardctr/home) · [Library: Cite Them Right](https://library.aru.ac.uk/referencing/ctr.html) · [ARU Harvard vs CTR](https://libweb.anglia.ac.uk/referencing/ctrcompare.html) · [Referencing AI](https://anglia.libguides.com/AI/Referencing)
