---
name: harvard-cite-them-right-aru
description: Turn any pasted file, link, photo or copied text into a Cite Them Right (13th edn) Harvard reference as used at Anglia Ruskin University: in-text citation plus reference-list entry.
---

# Harvard referencing – Cite Them Right (13th edn, 2025) as used at Anglia Ruskin University

Anglia Ruskin University (ARU) uses **Cite Them Right (CTR) Harvard**, 13th edition (Pears and Shields, Bloomsbury, 2025). ARU has no house rules of its own; the old "ARU Harvard" style was retired in September 2022. Never produce the legacy style.

## Workflow

1. **Identify the input and extract metadata.**
   - **Link / URL:** fetch the page. Prefer, in this order: a DOI (look it up via `https://api.crossref.org/works/<DOI>` or `https://doi.org/<DOI>`), `citation_*` / Dublin Core / `og:` meta tags, then visible page text (author byline, date published/updated, site owner). For ISBNs, try `https://openlibrary.org/isbn/<ISBN>.json`.
   - **File (PDF, Word, etc.):** read the title page, copyright/imprint page, header/footer and PDF metadata. A journal PDF usually shows journal, volume, issue, pages and DOI on page 1.
   - **Photo:** read the image (book cover, title page, verso/copyright page, article first page, screenshot). Copyright page gives publisher, year and edition; the cover alone often does not – say what is missing.
   - **Pasted text:** parse whatever bibliographic data is present; if the text is a quotation, ask for or look up its source.
2. **Decide the source type** (table below). An ebook that looks like a print book (publisher details, page numbers) is referenced as a print book. A journal article read online with a DOI is a journal article with DOI.
3. **Fill the template exactly.** Use only data you actually found. Never invent authors, years, pages, DOIs or URLs. Mark gaps as `[MISSING: …]` or `[CHECK: …]` and list them under the result.
4. **Output** (see Output format). Default access date = today's date for any URL source.

## Global rules (apply to every type)

**Reference list**
- Heading "Reference list"; one alphabetical list by first author's surname (or title if no author); not split by format. Same author: oldest first; same author and year: `2024a`, `2024b` (ordered by title) – also in the citation.
- Authors: `Surname, I.I.` – initials with full stops, no spaces (`Larson, R.B.`). Two/three authors joined with `and` (never `&`): `Mirehie, M. and Gibson, H.J.` / `Wong, A., Smith, B. and Adebole, C.`
- **4+ authors:** default `First, I. et al.` (*et al.* in italics). Some departments want all names – offer that variant if the user asks. Keep it consistent.
- Corporate author: organisation name as author (`Office for Students (2018)`).
- No author: start with the title (italics), then year: `*Title* (2021) Available at: …`. Never "Anon.".
- Year in round brackets, no full stop after it: `Cottrell, S. (2019) *The study skills handbook*.`
- No date: `(no date)` – never "n.d.".
- **No place of publication** (13th edn change). Write `Red Globe Press.` not `London: Red Globe Press.`
- Edition only if not the first: `5th edn.` (never `ed.`). Revised: `Rev. edn.`
- Editors: `(ed.)` single, `(eds)` plural.
- **Italics** for the title of the whole work (book, journal, newspaper, website title, film, report, podcast series). **'Single quotation marks'** for parts (article, chapter, blog post, episode, social-media post text).
- **Capitalisation (13th edn):** titles of works in **sentence case** in the reference list (capitalise first word, first word after a colon, and proper nouns only). Names of journals and newspapers keep **title case** (*Journal of Leisure Research*, *The Guardian*). Don't lowercase proper nouns, acronyms or brand names.
- Pages: `p. 5`, `pp. 397-415` (space after `p.`/`pp.`, hyphen in ranges). Article number: `article 1157`.
- Journal issue: `51(4)` – volume then issue in brackets, no space. No volume/issue: give other issue information (part, month, season).
- **Online:** `Available at: URL (Accessed: 3 December 2026).` – day without leading zero, month in full, year; round brackets; colon after "Accessed". No `[online]`, no `<…>`, no `[Accessed …]`.
- **DOI:** `Available at: https://doi.org/10.xxxx/…` – always as a full https://doi.org/ link, **no access date, no final full stop**. Prefer DOI over URL.
- Streaming: the platform name may replace the URL: `Available at: Netflix (Accessed: 6 August 2024).`
- Medium in square brackets where the template has it: `[Podcast]`, `[Photograph]`, `[X]`, `[Instagram]`, `[Facebook]`, `[TikTok]`, `[DVD]`, `[Computer program]`, `[Mobile app]`, `[Video game]`, `[Press release]`, `[Digital art]`, `[Dataset]`, `[Lecture]`.
- Each entry ends with a full stop (except after a DOI URL).

**In-text citations**
- Parenthetical `(Harris, 2015)` / narrative `Harris (2015) argues …`.
- 2 authors `(Shah and Papadopoulos, 2015)`; 3 authors `(Wong, Smith and Adebole, 2015)`; 4+ `(Wong *et al.*, 2015)`.
- Page/locator after the year: `(Harris, 2015, p. 12)`, `(Harris, 2015, pp. 12-14)`, optional paragraph `(Lomotey, 2018, para. 4)`, video timestamp `(Newman, 2016, 10.12)`. Always give a page for direct quotations when one exists.
- Same author same year: `(Smith, 2024a)`. No date: `(Harvey and Williams, no date)`. No author: italic title `(*Bears in Yellowstone*, 2025)`.
- Corporate author with long name: first use `(The Open University (OU), 2024)`, then `(OU, 2024)`.
- Several sources: semicolons, chronological: `(Karlhofer, 2018; Town, 2018; Barkhov *et al.*, 2019)`.
- Quotations: short ones in quotation marks within the sentence (single or double, consistently); long ones (> ~3 lines) as an indented block without quotation marks, citation after it. No *ibid.*
- **Secondary referencing:** `West et al. (2007, quoted in Birch, 2017, p. 17)` / `(Leach, 2015, cited in Birch, 2017)`. **Only the source actually read (Birch) goes in the reference list.**
- Legislation in-text: `(Education Act 2011)`.

## Templates by source type

Italics shown as `*…*`. ⚠ = format inferred (no verified CTR 13th example) – tell the user to double-check in Cite Them Right Online (ARU login).

### Books and print-type sources
| Type | Template | Example |
|---|---|---|
| Book / print-like ebook | `Surname, I. (Year) *Title: subtitle*. Edn. Publisher.` | Cottrell, S. (2019) *The study skills handbook*. 5th edn. Red Globe Press. |
| Book 4+ authors | `Surname, I. et al. (Year) *Title*. Publisher.` | Young, H.D. *et al.* (2015) *Sears and Zemansky's university physics*. Addison-Wesley. |
| Ebook (no print details, e-reader/online) | `Surname, I. (Year) *Title*. Available at: DOI or URL (Accessed: date).` | Adams, D. (1979) *The hitchhiker's guide to the galaxy*. Available at: http://www.amazon.co.uk/kindle-ebooks (Accessed: 23 June 2021). |
| Edited book | `Surname, I. (ed.)/(eds) (Year) *Title*. Publisher.` | Jeffs, T. and Smith, M. (eds) (1987) *Youth work*. Palgrave Macmillan. |
| Chapter in edited book | `Surname, I. (Year) 'Chapter', in I. Surname (ed.) *Book*. Edn. Publisher, pp. x-y.` | Franklin, A.W. (2012) 'Management of the problem', in S.M. Smith (ed.) *The maltreatment of children*. MTP, pp. 83-95. |
| Translated book | `Surname, I. (Year) *Title*. Translated from the [Language] by I. Surname. Publisher.` | Mann, T. (1995) *The magic mountain*. Translated from the German by J.E. Woods. The Folio Society. |
| Dictionary / encyclopedia entry | `Author (Year) 'Entry', in *Work*. Edn. Publisher. [Available at …]` | Olby, R. (2014) 'Crick, Francis Harry Compton (1916–2004)', in *Oxford dictionary of national biography*. Online edn. Oxford University Press. Available at: https://doi.org/10.1093/ref:odnb/93883 |
| Report / grey literature | `Author/Org (Year) *Title*. Report no. Publisher. OR Available at: URL (Accessed: date).` | Ofcom (2021) *Understanding online false information in the UK*. Available at: https://www.ofcom.org.uk/… (Accessed: 3 August 2021). |
| Government publication | `Department (Year) *Title*. (Command/HC number). Publisher OR Available at: …` | Office for Students (2018) *Securing student success: regulatory framework for higher education in England*. Office for Students. |
| Thesis | `Surname, I. (Year) *Title*. Degree. Awarding institution. [Available at: URL (Accessed: date).]` | Robinson, F.J.G. (1972) *Trends in education in Northern England during the eighteenth century: a biographical study*. PhD thesis. Newcastle University. Available at: http://hdl.handle.net/10443/511 (Accessed: 3 August 2021). |
| ⚠ Standard | `Organisation (Year) *Title*. Standard number. Publisher.` | British Standards Institution (2009) *Recommendations for citing and referencing published material*. BS 5605. BSI. |

### Journals, newspapers, magazines, conferences
| Type | Template | Example |
|---|---|---|
| Journal article (print) | `Surname, I. (Year) 'Title', *Journal Title*, vol(issue), pp. x-y.` | Mirehie, M. and Gibson, H.J. (2020) 'Women's participation in snow-sports and sense of well-being: a positive psychology approach', *Journal of Leisure Research*, 51(4), pp. 397-415. |
| Journal article with DOI | … `pp. x-y. Available at: https://doi.org/…` | Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275-290. Available at: https://doi.org/10.1177/1524500419882391 |
| Journal article, URL only | … `Available at: URL (Accessed: date).` | Ashby, A. (1999) 'Frank Zappa and the anti-fetishist orchestra', *The Musical Quarterly*, 83(4), pp. 557-606. Available at: http://www.jstor.org/stable/742617 (Accessed: 24 July 2025). |
| Article number | `*Journal*, vol, article n. Available at: …` | Erbil, D.G. (2020) '…', *Frontiers in Psychology*, 11, article 1157. Available at: https://doi.org/10.3389/fpsyg.2020.01157 |
| Newspaper (print) | `Surname, I. (Year) 'Title', *Newspaper*, Day Month, p. x.` | Mansell, W. and Bloom, A. (2012) '£10,000 carrot to tempt physics experts', *The Guardian*, 20 June, p. 5. |
| Newspaper (online) | `Surname, I. (Year) 'Title', *Newspaper*, Day Month. Available at: URL (Accessed: date).` | Geddes, L. (2021) 'Long Covid has more than 200 symptoms, study finds', *The Guardian*, 16 July. Available at: https://www.theguardian.com/society/2021/jul/15/long-covid-has-more-than-200-symptoms-study-finds (Accessed: 3 August 2021). |
| Magazine | `Surname, I. (Year) 'Title', *Magazine*, vol(issue) or Day Month, pp. x-y. [Available at …]` | Rundell, K. (2018) 'Consider the pangolin', *London Review of Books*, 40 (February). |
| Conference paper in journal | `Surname, I. (Year) 'Title' (from the *Conference*, Place, dates), *Journal*, vol(issue), pp. x-y. Available at: DOI` | Guo, H. *et al.* (2020) 'Pitch angle …' (from the 2020 Second International Conference on Artificial Intelligence Technologies and Application (ICAITA). Dalian, China, 21-23 August), *Journal of Physics: Conference Series*, 1651(1), pp. 1-9. Available at: https://doi.org/10.1088/1742-6596/1651/1/012144 |
| ⚠ Paper in proceedings (book) | `Surname, I. (Year) 'Title', in I. Surname (ed.) *Proceedings title*. Place, dates. Publisher, pp. x-y.` | — |

### Law (UK/EU)
| Type | Template | Example |
|---|---|---|
| Act of Parliament | `*Title of Act Year*, c. number. [Available at: URL (Accessed: date).]` | *Education Act 2011*, c. 21. – in-text (Education Act 2011) |
| ⚠ Statutory instrument | `*Title Year*, SI Year/number.` | *The Food Safety and Hygiene (England) Regulations 2013*, SI 2013/2996. |
| Inquiry / Command paper | `Author (Year) *Title* (HC/Cm number). Publisher.` | Laming, Lord (2003) *The Victoria Climbé inquiry* (HC 5730). The Stationery Office. |

### Web and digital
| Type | Template | Example |
|---|---|---|
| Webpage with author | `Surname, I. (Year) *Title of page*. Available at: URL (Accessed: date).` | Magee, A. (2023) *How to keep your eyes healthy and protect your vision?* Available at: https://www.bupa.co.uk/newsroom/ourviews/healthy-eyes (Accessed: 26 March 2025). |
| Webpage, organisation | `Organisation (Year) *Title*. Available at: …` | Forestry and Land Scotland (2021) *Permissions and permits*. Available at: https://forestryandland.gov.scot/business-and-services/permissions-and-permits (Accessed: 1 September 2021). |
| Webpage, no author | `*Title* (Year) Available at: …` | *From the 'Mona Lisa' to 'The wedding feast at Cana': the Salle des États* (2021) Available at: https://www.louvre.fr/… (Accessed: 3 August 2021). |
| Online PDF / document | as report or webpage | Nursing & Midwifery Council (NMC) (2018) *The code: professional standards of practice and behaviour for nurses, midwives and nursing associates*. Available at: https://www.nmc.org.uk/…/nmc-code.pdf (Accessed: 1 September 2021). |
| Blog post | `Surname, I. (Year) 'Post title', *Blog title*, Day Month. Available at: URL (Accessed: date).` | Andrews, A. (2019) 'Clemency', *Oh! That film blog*, 22 July. Available at: URL (Accessed: date). |
| Press release | `Org (Year) *Title* [Press release]. Day Month. Available at: …` | Friends of the Earth Scotland (2019) *UN climate negotiations confirmed for Glasgow in 2020* [Press release]. 13 November. Available at: URL (Accessed: date). |
| ⚠ Dataset | `Author/Org (Year) *Title* [Dataset]. Publisher/repository. Available at: DOI or URL (Accessed: date if URL).` | — |
| Software / app / game | `Developer (Year) *Title* (version) [Computer program]/[Mobile app]/[Video game]. Available at: URL (Accessed: date).` | VideoLAN (2024) *VLC media player* (version 3.0.21) [Computer program]. Available at: https://www.videolan.org/ (Accessed: 27 June 2024). |

### Audio-visual and social media
| Type | Template | Example |
|---|---|---|
| YouTube / online video | `Uploader (Year) *Title*. Day Month. Available at: URL (Accessed: date).` | DW Documentary (2017) *Kiribati: a drowning paradise in the South Pacific*. 8 November. Available at: https://www.youtube.com/watch?v=TZ0j6kr4ZJ0 (Accessed: 28 October 2023). |
| Film (DVD/cinema) | `*Title* (Year) Directed by I. Surname. [Medium]. Distributor.` | *Fahrenheit 9/11* (2004) Directed by M. Moore. [DVD]. Lionsgate Films. |
| Film (streaming) | `*Title* (Year) Directed by I. Surname. Available at: Platform (Accessed: date).` | *Jurassic Park* (1993) Directed by S. Spielberg. Available at: Amazon Prime (Accessed: 9 July 2024). |
| TV episode | `'Episode' (Year) *Series*, Season n, episode n. Channel/Platform.` | 'The end's beginning' (2019) *The Witcher*, Season 1, episode 1. Netflix. |
| Podcast | `Presenter (Year) *Series: episode* [Podcast]. Day Month. Available at: URL (Accessed: date).` | Glass, I. (2024) *This American Life: episode 830: The forever trial* [Podcast]. 19 May. Available at: https://www.thisamericanlife.org/830/the-forever-trial (Accessed: 30 May 2024). |
| Social media post | `Author (Year) 'Text or description of post' [Platform]. Day Month. Available at: URL (Accessed: date).` | BBC Education (2024) 'School leaders know fixing problems a marathon, not a sprint' [X]. 31 October. Available at: https://x.com/bbceducation (Accessed: 10 November 2024). |
| Image / photo online | `Creator (Year) *Title or description* [Photograph]. Available at: URL (Accessed: date).` | Frazier, D.R. (2016) *The Colosseum in Rome, Italy* [Photograph]. Available at: URL (Accessed: 1 September 2025). |
| Figure/table reproduced from a book | cite the source with page: caption `Source: Smith (2020, p. 45)`; full entry for the book in the list. | — |

### Teaching material, people, AI
| Type | Template | Example |
|---|---|---|
| VLE material / recorded lecture (Canvas, Moodle) | `Tutor (Year) 'Title of item'. Module code: Module title. Available at: VLE URL (Accessed: date).` | Rietdorf, K. and Bootman, M. (2024) 'Topic 3: Rare diseases'. S290: Investigating human health and disease. Available at: https://learn2.open.ac.uk/… (Accessed: 24 January 2025). |
| Unpublished handout | `Tutor (Year) 'Title'. Module code: Module title. Institution. Unpublished.` | Hooks, B. (2016) 'Academic writing skills'. SE409: Public relations and media. South East Technological University. Unpublished. |
| ⚠ Live lecture | `Lecturer (Year) 'Title' [Lecture]. Module code: Module title. Institution. Day Month.` | — |
| Personal communication (email, phone, chat) – goes in the reference list | `Sender (Year) Medium to/with Receiver, Day Month.` | Kirk, J. (2024) Telephone conversation with Miranda Jones, 25 January. |
| Interview you conducted | `Interviewee (Year) 'Title'. Interviewed by Name, Day Month.` | Belvedere, T. (2024) 'Interview with Thomas Belvedere'. Interviewed by Christine Temple, 16 February. |
| Generative AI – private output | `Company (Year) Tool response to Your Name, Day Month.` | OpenAI (2025) ChatGPT response to Joe Bloggs, 20 October. |
| Generative AI – shared link | `Company (Year) AI-generated text by Tool with prompt 'prompt', Day Month. Available at: share URL (Accessed: date).` | OpenAI (2026) AI-generated text by ChatGPT with prompt 'what is the definition of academic integrity?', 7 January. Available at: https://chatgpt.com/share/… (Accessed: 7 January 2026). |
| Generative AI – found online (made by others) | reference by medium, AI company/tool as author | Shutterstock AI (2023) *Photo portrait of humanoid white tiger hybrid* [Digital art]. Available at: URL (Accessed: 28 June 2023). |

AI notes: author is the company (OpenAI, Anthropic, Google, Microsoft), not "OpenAI ChatGPT" (2023 form, superseded). In-text, describe the prompt: "When asked to explain …, ChatGPT (OpenAI, 2025) responded …". Recommend putting prompts/responses in an appendix and checking the module's AI policy (ARU: failure to acknowledge AI use may count as academic misconduct).

## Legacy-style check

If the user pastes an existing reference, correct it and point out any of these (old ARU Harvard / pre-13th errors): year without brackets (`Smith, J., 2019.`), `ed.` for edition, `[online]`, `<URL>`, `[Accessed …]`, `Available from:`, `n.d.`, `Anon.`, `&` between authors, `pp.12` without space, place of publication (`London:`), access date after a DOI, untitled article titles without quotes, title case in book/article titles.

## Output format

Reply in the user's language (e.g. German) for explanations; the reference itself stays in English CTR form.

```
**Quelltyp:** Journal article with DOI

**Reference list:**
Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275-290. Available at: https://doi.org/10.1177/1524500419882391

**In-text:** (Larson and Farac, 2019) · narrative: Larson and Farac (2019) · with page: (Larson and Farac, 2019, p. 280)

**Prüfen:** – (or list of [MISSING]/[CHECK] items and ⚠ inferred format)
```

- Use Markdown italics (`*…*`) so the user can paste into Word with formatting; if they want plain text, add a note which parts are italic.
- For several sources at once, give each block, then a combined **Reference list** sorted alphabetically.
- Don't guess. If a key element (author, year, title, publisher, URL) can't be found, ask one short question or output with `[MISSING: …]`.
- Authoritative source if in doubt: Cite Them Right Online (ARU login via library.aru.ac.uk/referencing/ctr.html).
