# How to Cite Sources in Cite Them Right Harvard Referencing

Regelwerk und Claude-Skill, um aus einer **Datei, einem Link, einem Foto oder kopiertem Text** automatisch eine korrekte Harvard-Referenz im Stil **Cite Them Right (13. Auflage, 2025)** zu erzeugen – so, wie sie an der **Anglia Ruskin University (ARU)** verlangt wird: Literaturlisten-Eintrag (*reference list*) plus Kurzbeleg im Text (*in-text citation*).

## Inhalt

| Datei | Zweck |
|---|---|
| [`skill/harvard-cite-them-right-aru/SKILL.md`](skill/harvard-cite-them-right-aru/SKILL.md) | Claude-Skill: Arbeitsablauf, globale Regeln, Vorlagen + Beispiele für ~45 Quelltypen, Altstil-Prüfung, Ausgabeformat |
| [`project-instructions.md`](project-instructions.md) | Kurzfassung zum Einfügen als Projektanweisung in ein Claude-Projekt |
| [`docs/recherche-bericht-ctr-13-aru.md`](docs/recherche-bericht-ctr-13-aru.md) | Recherchebericht (Englisch) mit Belegen: ARU-Vorgaben, Änderungen 12.→13. Auflage, unsichere Punkte, Quellen |
| [`docs/research-notes/`](docs/research-notes/) | Rohnotizen der Recherche je Teilthema |

## So benutzt du es

1. **Als Skill:** den Skill in Claude speichern (Einstellungen → Skills). Danach einfach in einen Chat einfügen: „Harvard-Referenz bitte“ + Link / PDF / Foto der Titelseite / kopierten Text.
2. **Als Projekt:** ein Claude-Projekt anlegen und den Text aus `project-instructions.md` als Projektanweisung einfügen.

Claude antwortet mit Quelltyp, Eintrag für die Literaturliste, Kurzbeleg im Text und einer Liste fehlender oder zu prüfender Angaben.

## Wichtigste Regeln auf einen Blick

- ARU nutzt seit September 2022 **Cite Them Right Harvard**, aktuell die **13. Auflage** – das alte „ARU Harvard“ gilt nicht mehr.
- 13. Auflage: **kein Verlagsort** mehr, Titel in **Satzschreibung** (sentence case), Absatznummern (`para.`) als Fundstelle erlaubt.
- `Cottrell, S. (2019) *The study skills handbook*. 5th edn. Red Globe Press.`
- `Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275-290. Available at: https://doi.org/10.1177/1524500419882391`
- Im Text: `(Cottrell, 2019, p. 12)` · `(Larson and Farac, 2019)` · ab 4 Autoren `(Wong et al., 2015)`

## Hinweise

Cite Them Right Online ist kostenpflichtig und konnte nicht direkt gelesen werden. Die Regeln stützen sich auf ARU-Seiten und Hochschul-Leitfäden, die die 13. Auflage wiedergeben. Mit ⚠ markierte Vorlagen (z. B. Datensätze, Normen, Statutory Instruments, Live-Vorlesungen) sind abgeleitet und sollten mit ARU-Login in Cite Them Right Online geprüft werden.

## Quellen

- The Open University: [Quick guide to Harvard referencing (Cite Them Right)](https://university.open.ac.uk/library/referencing-and-plagiarism/quick-guide-to-harvard-referencing-cite-them-right)
- [Cite Them Right Online](https://www.citethemrightonline.com/)
- London Metropolitan University: [Cite Them Right Harvard](https://libguides.londonmet.ac.uk/referencing/ctr)
- Anglia Ruskin University: [Harvard referencing (CTR)](https://anglia.libguides.com/harvardctr/home) · [Library: Cite Them Right](https://library.aru.ac.uk/referencing/ctr.html) · [ARU Harvard vs CTR](https://libweb.anglia.ac.uk/referencing/ctrcompare.html) · [Referencing AI](https://anglia.libguides.com/AI/Referencing)
- Pears, R. and Shields, G. (2025) *Cite them right: the essential referencing guide*. 13th edn. Bloomsbury Academic.
