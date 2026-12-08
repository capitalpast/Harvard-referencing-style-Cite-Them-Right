# Harvard-ish: Cite Them Right Harvard references for Claude

Harvard-ish is a Claude plugin that turns a **file, link, photo, screenshot or copied text** into a correct Harvard reference in **Cite Them Right (13th edition, 2025)** style, as required at **Anglia Ruskin University (ARU)** and other universities that use Cite Them Right: a reference-list entry plus an in-text citation, ready to paste. It covers about 70 source types, from books and journal articles to TikTok videos, AI chats, films, maps and archive material, flags missing details instead of inventing them, and corrects entries in the retired "ARU Harvard" style or older editions.

The plugin contains one skill, `cite`, and no code: no scripts, hooks, MCP servers or connectors.

## Contents

| File | Purpose |
|---|---|
| [`skills/cite/SKILL.md`](skills/cite/SKILL.md) | Claude skill (`harvard-ish:cite`): workflow, global rules, templates and examples for about 70 source types with CTR 13 section numbers, legacy-style check, output format |
| [`.claude-plugin/`](.claude-plugin/) | Plugin manifest and marketplace file for Claude Code |
| [`project-instructions.md`](project-instructions.md) | Short version to paste into a Claude project as project instructions |
| [`docs/tests/`](docs/tests/) | Test runs with 47 sources (books, social media, AI, images, film, archives, maps …) checked against the 13th-edition book |
| [`docs/recherche-bericht-ctr-13-aru.md`](docs/recherche-bericht-ctr-13-aru.md) | Earlier research report from university guides: ARU guidance, changes from the 12th to the 13th edition, sources |
| [`docs/research-notes/`](docs/research-notes/) | Raw research notes by topic |

## Installation

**Claude Code (as a plugin):** in a Claude Code session, run:

```
/plugin marketplace add capitalpast/Harvard-referencing-style-Cite-Them-Right
/plugin install harvard-ish@harvard-ish
```

With Claude Code 2.1.275 or later, one step is enough:

```
/plugin install harvard-ish --marketplace capitalpast/Harvard-referencing-style-Cite-Them-Right
```

The skill is then available as `/harvard-ish:cite` and is also used automatically whenever you ask Claude for a Harvard reference. Get updates with `/plugin marketplace update harvard-ish`.

**Try it without installing:** clone this repository and start `claude --plugin-dir .` in its folder.

**Claude (claude.ai / desktop app):** zip the folder `skills/cite/` and upload it under *Settings → Skills*, or paste the text from `project-instructions.md` into a Claude project's instructions.

## How to use it

Paste into a chat "Harvard reference please" plus a link, PDF, photo of the title page or copied text. Several sources at once give you a sorted reference list.

Claude replies with the source type, the reference-list entry, the in-text citation and a list of missing or uncertain details.

## Key rules at a glance

- ARU has used **Cite Them Right Harvard** since September 2022, now the **13th edition**. The old "ARU Harvard" style no longer applies.
- 13th edition: **no place of publication**, titles in **sentence case** in the reference list, paragraph numbers (`para.`) allowed as locators.
- `Cottrell, S. (2019) *The study skills handbook*. 5th edn. Red Globe Press.`
- `Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275–290. Available at: https://doi.org/10.1177/1524500419882391`
- In-text: `(Cottrell, 2019, p. 12)` · `(Larson and Farac, 2019)` · 4+ authors `(Wong et al., 2015)` · video `(TED, 2024, 15:50)`

## Notes

The skill was checked against the 13th-edition book (Pears and Shields, 2025). Templates marked ⚠ (for example comments on social media posts) have no example in the book and should be checked in Cite Them Right Online (ARU login).

## Privacy

Harvard-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, links, images), and only to build the reference you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give a link, DOI or ISBN, the skill tells Claude to look it up with Claude's own web tools, as it would without the plugin: the link itself, `doi.org` and the Crossref API (`api.crossref.org`) for DOIs, and the Open Library API (`openlibrary.org`) for ISBNs. Only the link, DOI or ISBN is sent in these lookups, and only when Claude's web tools are available to you. The plugin sends nothing anywhere else. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use (https://www.anthropic.com/legal/privacy).

The `promo/` folder holds a static promotional web page and its images. It is not used by the plugin; when you open the page in a browser it loads fonts from Google Fonts.

Questions: open an issue at https://github.com/capitalpast/Harvard-referencing-style-Cite-Them-Right/issues.

## Disclaimer

Independent project. Not affiliated with or endorsed by Bloomsbury Publishing, the authors of Cite Them Right, Harvard University or any other university. "Harvard" here names the author-date referencing style. Always check your module guide, and treat Cite Them Right Online or the book as the final word.

## Sources

- Pears, R. and Shields, G. (2025) *Cite them right: the essential referencing guide*. 13th edn. Bloomsbury Academic.
- [Cite Them Right Online](https://www.citethemrightonline.com/) (updated to the 13th edition on 31 July 2025)
- The Open University: [Quick guide to Harvard referencing (Cite Them Right)](https://university.open.ac.uk/library/referencing-and-plagiarism/quick-guide-to-harvard-referencing-cite-them-right)
- Anglia Ruskin University: [Harvard referencing (CTR)](https://anglia.libguides.com/harvardctr/home) · [Library: Cite Them Right](https://library.aru.ac.uk/referencing/ctr.html) · [ARU Harvard vs CTR](https://libweb.anglia.ac.uk/referencing/ctrcompare.html) · [Referencing AI](https://anglia.libguides.com/AI/Referencing)
