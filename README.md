# Harvard-ish – Cite Them Right Harvard references for Claude

*Independent project, not affiliated with or endorsed by Bloomsbury Publishing, the authors of Cite Them Right, Harvard University or any other university. See [Disclaimer](#disclaimer).*

A Claude skill that turns a pasted **file, link, photo/screenshot or copied text** into a correct **Harvard reference in Cite Them Right style**, following the 13th edition (Pears and Shields, 2025), as required at **Anglia Ruskin University (ARU)** and other universities that use Cite Them Right:

- **Reference list entry**, ready to paste
- **In-text citation**, parenthetical and narrative

It covers about 70 source types: books, ebooks, chapters, journal, newspaper and magazine articles, reports, theses, web pages, blogs, Wikipedia, datasets, maps, software, social media (X, Instagram, TikTok, Reddit, LinkedIn …), YouTube, films, TV, podcasts, music, images and artworks, graffiti, archive material, lectures, emails, interviews, UK and EU law, sacred texts, manga, leaflets, and generative AI. It also corrects entries in the retired "ARU Harvard" style or older editions.

## Installation

**Claude Code (as a plugin):** add this repository, `capitalpast/Harvard-referencing-style-Cite-Them-Right`, as a plugin marketplace and install the plugin `harvard-ish` from it. Claude Code's own guide explains the steps: [Discover and install plugins](https://code.claude.com/docs/en/plugins/install).

The skill is then available as `/harvard-ish:cite` and is also used automatically whenever you ask Claude for a Harvard reference. Updates arrive through the marketplace.

**Claude (claude.ai / desktop app):** zip the folder `skills/cite/` and upload it under *Settings → Skills*, or paste the text from [`project-instructions.md`](project-instructions.md) into a Claude project's instructions.

## Usage

Give Claude a source, for example:

- "Harvard reference please: https://doi.org/10.1177/1524500419882391"
- a photo of a book's title page plus "page 12"
- a PDF file
- a link to a TikTok video or a YouTube video with a timestamp
- an old entry in "ARU Harvard" style to correct

Several sources at once give you a sorted reference list. Claude replies with the source type, the reference list entry, the in-text citation and a list of missing or uncertain details.

Example output for a journal article:

```
Source type:     Journal article with DOI (G2.1)
Reference list:  Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', Social Marketing Quarterly, 25(4), pp. 275–290. Available at: https://doi.org/10.1177/1524500419882391
In text:         (Larson and Farac, 2019) · narrative: Larson and Farac (2019)
```

In the reference list, *Social Marketing Quarterly* is italic. Missing details are never invented: the skill inserts visible placeholders such as `[MISSING: page]` or `[CHECK: date]` and asks for them.

## What the plugin does

The plugin contains one skill (instructions for Claude) and no code, hooks or MCP servers. It sends nothing anywhere by itself. When you give it a link, DOI or ISBN, Claude may look it up with its normal web tools to complete the reference.

## Sources

1. Pears, R. and Shields, G. (2025) *Cite them right: the essential referencing guide*. 13th edn. Bloomsbury Academic.
2. [Cite Them Right Online](https://www.citethemrightonline.com/) (updated to the 13th edition on 31 July 2025)
3. Anglia Ruskin University: [Harvard referencing (CTR)](https://anglia.libguides.com/harvardctr/home) · [Library: Cite Them Right](https://library.aru.ac.uk/referencing/ctr.html) · [ARU Harvard vs CTR](https://libweb.anglia.ac.uk/referencing/ctrcompare.html) · [Referencing AI](https://anglia.libguides.com/AI/Referencing)
4. The Open University: [Quick guide to Harvard referencing (Cite Them Right)](https://university.open.ac.uk/library/referencing-and-plagiarism/quick-guide-to-harvard-referencing-cite-them-right)

The research report, the raw research notes, the test runs and the promo page live in the companion repository [capitalpast/harvard-ish-site](https://github.com/capitalpast/harvard-ish-site) (research report in German, notes and tests in English).

## Checked against the 13th edition

The skill was tested with 47 sources against the printed 13th edition (December 2026). Section numbers refer to Section G (Harvard) of the book.

| Rule | Result | CTR 13 |
|---|---|---|
| Place of publication omitted | `Red Globe Press.`, not `London: Red Globe Press.`; kept only for early printed books without a publisher | G1.1, G1.11 |
| Titles of works in sentence case | `*The study skills handbook*`; journals and newspapers keep title case | G1.1, G2.1 |
| 4 or more authors | `Wong, A. et al.` and `(Wong et al., 2015)`, *et al.* in italics | G1.1 |
| Online sources | `Available at: URL (Accessed: 3 December 2026).`, no `[online]`, no angle brackets | G24.1 |
| DOI | full `https://doi.org/…` link, no access date, no final full stop | G2.1 |
| Paragraph and timestamp locators | `(Lomotey, 2018, para. 4)`, `(TED, 2024, 15:50)` | G22.4 |
| Streaming services | `Available at: Netflix (Accessed: …)` instead of a URL | G22.3 |
| Social media | post text in quotation marks, platform in square brackets: `[X]`, `[TikTok]`, `[Instagram]` | G26.2 |
| Generative AI, private chat | `OpenAI (2024) ChatGPT response to John Stephens, 2 April.` | G33.1 |
| AI content from a shared link, images, code, video | prompt and link in the entry | G33.3 |
| Sacred texts | title not italic, chapter and verse as the locator | G1.12 |
| Manga and graphic novels | roles in brackets, `(4 vols)` | G1.13 |
| Graffiti, stock images, infographics | `[Graffiti]`, `[Microsoft stock image]` without a URL, `[Infographic]` | G19.8, G19.10, G19.14 |
| Leaflets and museum display boards | own templates | G25.3, G25.5 |

Templates marked ⚠ in the skill (for example comments on social media posts) have no example in the book and should be checked in Cite Them Right Online.

## Repository layout

```
.claude-plugin/plugin.json                  Plugin manifest (name, version, author, icon path)
.claude-plugin/marketplace.json             Marketplace catalog (this repository is also the marketplace)
skills/cite/SKILL.md                        The skill (rules, templates, workflow)
project-instructions.md                     Short version for a Claude project's instructions
```

## Releasing a new version

1. Change the skill.
2. Increase `version` in `.claude-plugin/plugin.json` (e.g., `1.0.0` → `1.1.0`). Without a new version number, users don't receive the update.
3. Run `claude plugin validate --strict .` and merge into `main`.

## Privacy

Harvard-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, links, images), and only to build the reference you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give a link, DOI or ISBN, the skill tells Claude to look it up with Claude's own web tools, as it would without the plugin: the link itself, `doi.org` and the Crossref API (`api.crossref.org`) for DOIs, and the Open Library API (`openlibrary.org`) for ISBNs. Only the link, DOI or ISBN is sent in these lookups, and only when Claude's web tools are available to you. The plugin sends nothing anywhere else. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use (https://www.anthropic.com/legal/privacy).

Questions: open an issue at https://github.com/capitalpast/Harvard-referencing-style-Cite-Them-Right/issues.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by Bloomsbury Publishing, the authors of Cite Them Right, Harvard University, Anglia Ruskin University or any other university. "Harvard" here names the author-date referencing style, and "Cite Them Right" is used only to describe the version of that style the plugin follows. The plugin contains no text from the book beyond short rule summaries and examples with section references; for authoritative guidance, consult Cite Them Right Online or the book itself, and always check your module guide.

References generated with this plugin can contain errors. Check them against the source and any requirements of your institution.

## License

MIT, see [LICENSE](LICENSE).
