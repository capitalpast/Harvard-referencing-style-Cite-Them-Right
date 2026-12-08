---
name: cite
description: Turns any pasted file, link, photo, screenshot or copied text into a Harvard reference in Cite Them Right style (13th edition, 2025), as used at Anglia Ruskin University (ARU): reference-list entry plus in-text citation. Use when a source should be referenced in Harvard / Cite Them Right style, when a reference list or bibliography entry is needed, or when an old "ARU Harvard" or 12th-edition entry should be corrected.
---

# Harvard referencing – Cite Them Right (13th edn, 2025) as used at Anglia Ruskin University

Anglia Ruskin University (ARU) uses **Cite Them Right (CTR) Harvard**, 13th edition (Pears and Shields, Bloomsbury, 2025; Cite Them Right Online updated to the 13th edition on 31 July 2025). ARU has no house rules of its own; the old "ARU Harvard" style was retired in September 2022. Never produce the legacy style.

Section numbers in brackets (G1.1, G26.2 …) refer to Section G (Harvard) of the 13th-edition book.

## Workflow

1. **Identify the input and extract metadata.**
   - **Link / URL:** fetch the page. Prefer, in this order: a DOI (look it up via `https://api.crossref.org/works/<DOI>` or `https://doi.org/<DOI>`), `citation_*` / Dublin Core / `og:` meta tags, then visible page text (author byline, date published/updated, site owner). For ISBNs, try `https://openlibrary.org/isbn/<ISBN>.json`.
   - **File (PDF, Word, etc.):** read the title page, copyright/imprint page, header/footer and PDF metadata. A journal PDF usually shows journal, volume, issue, pages and DOI on page 1.
   - **Photo:** read the image (book cover, title page, verso/copyright page, article first page, screenshot). Copyright page gives publisher, year and edition; the cover alone often does not – say what is missing.
   - **Pasted text:** parse whatever bibliographic data is present; if the text is a quotation, ask for or look up its source.
2. **Decide the source type** (tables below). Cite what you have seen, in the format you saw it (G19). An ebook that looks like a print book (publisher details, page numbers) is referenced as a print book. A journal article read online with a DOI is a journal article with DOI.
3. **Fill the template exactly.** Use only data you actually found. Never invent authors, years, pages, DOIs or URLs. Mark gaps as `[MISSING: …]` or `[CHECK: …]` and list them under the result.
4. **Output** (see Output format). Default access date = today's date for any URL source.

## Global rules (apply to every type)

**Reference list**
- Heading "Reference list"; one alphabetical list by first author's surname (or title if no author; URL if neither); not split by format. Same author: single-author works first, then co-authored works ordered by the second author's surname; same author, oldest first; same author and year: `2024a`, `2024b` (in the order first cited) – also in the citation.
- Authors: `Surname, I.I.` – initials with full stops, no spaces (`Larson, R.B.`). Two/three authors joined with `and` (never `&`): `Mirehie, M. and Gibson, H.J.` / `Wong, A., Smith, B. and Adebole, C.`
- **4+ authors:** default `First, I. et al.` (*et al.* in italics). If the institution requires all named authors, list them all. Keep it consistent.
- Omit titles such as Dr, Professor, Baroness. If an author has changed their name, use their current preferred name.
- Non-English names: family name first, then initials; if in doubt, copy the author's own form (`Mahfouz, N.`). Name particles: French `de` goes after the initials (`Beauvoir, S. de`); a capitalised particle stays in front (`Van Dis, E.A.M.`); otherwise keep the form the person uses (`von Ahn, L.`, `van Gogh, V.`). Be consistent.
- Corporate author: organisation name as author (`Office for Students (2018)`).
- No author: start with the title (italics), then year: `*Title* (2021) Available at: …`. Never "Anon." or "Anonymous".
- Year in round brackets, no full stop after it: `Cottrell, S. (2019) *The study skills handbook*.`
- No date: prefer `(no date)`. CTR 13 also accepts `(n.d.)`, but stay consistent.
- **Place of publication:** omit it (13th edn) – `Red Globe Press.` not `London: Red Globe Press.` Give it only if it is significant, for example early printed books with no publisher.
- Edition only if not the first: `5th edn.` (never `ed.`). Revised: `Rev. edn`, `4th rev. edn`.
- Editors: `(ed.)` single, `(eds)` plural.
- **Italics** for the title of the whole work (book, journal, newspaper, website, film, report, podcast series, artwork, map, wiki name). **'Single quotation marks'** for parts (article, chapter, blog post, episode, social-media post text, wiki article, dataset title, track).
- **Capitalisation:** titles of works in **sentence case** in the reference list (capitalise the first word, the first word after a colon, and proper nouns). Names of journals, magazines and newspapers keep **title case** (*Journal of Leisure Research*, *The Guardian*). Don't lowercase proper nouns, acronyms or brand names. Software and app titles keep their initial capitals (*Camtasia 2023*). **Books in other languages: give the title exactly as shown in the book** (G1.8) – German nouns stay capitalised: *Strukturwandel der Öffentlichkeit*.
- Pages: `p. 5`, `pp. 397–415` – space after `p.`/`pp.`, **en dash** in ranges, numbers written in full (`pp. 90–99`, not `90–9`). Article number: `article 1157`.
- Journal issue: `51(4)` – volume then issue in brackets, no space. No volume/issue: give other issue information (part, month, season).
- **Online:** `Available at: URL (Accessed: 3 December 2026).` – day without leading zero, month in full, year; round brackets; colon after "Accessed". No `[online]`, no `<…>`, no `[Accessed …]`. A long URL may be shortened as long as the route stays clear.
- **DOI:** `Available at: https://doi.org/…` – full https://doi.org/ link in lower case, **no access date, no final full stop**. Prefer DOI over URL.
- Streaming: the service name may replace the URL: `Available at: Netflix (Accessed: 6 August 2024).`
- Medium in square brackets where the template has it: `[Podcast]`, `[Photograph]`, `[Oil on canvas]`, `[Sculpture]`, `[Installation]`, `[Exhibition]`, `[X]`, `[Instagram]`, `[Facebook]`, `[TikTok]`, `[Reddit]`, `[Feature film]`, `[DVD]`, `[TV series]`, `[Computer program]`, `[Mobile app]`, `[Video game]`, `[Press release]`, `[Digital art]`, `[Infographic]`, `[Wordcloud]`, `[Image]`, `[Graffiti]`, `[Poster]`, `[Leaflet]`, `[Lecture]`, `[Recorded lecture]`.
- Each entry ends with a full stop (except after a DOI URL).

**In-text citations**
- Parenthetical `(Harris, 2015)` / narrative `Harris (2015) argues …`.
- 2 authors `(Shah and Papadopoulos, 2015)`; 3 authors `(Wong, Smith and Adebole, 2015)`; 4+ `(Wong *et al.*, 2015)`.
- Locator after the year: page `(Harris, 2015, p. 12)`, `(Harris, 2015, pp. 12–14)`; paragraph `(Lomotey, 2018, para. 4)`; figure/table `(Strong, 1990, p. 62, Fig. 12)`; unpaginated ebook `(Richards, 2023, 67%)`; **timestamp as minutes:seconds** `(TED, 2024, 15:50)`, `(Today, 2024, 08:40)`. Always give a locator for direct quotations when one exists.
- Same author same year: `(Smith, 2024a)`. Same author, several years: `(Singh, 2017, 2018)`. No date: `(Harvey and Williams, no date)`. No author: italic title `(*Bears in Yellowstone*, 2025)`.
- Corporate author with long name: write it in full in your text the first time, with the abbreviation in the citation, then use the abbreviation: `the United Nations Framework Convention on Climate Change (UNFCCC, 2014, paras. 3–9)`.
- Several sources: semicolons, chronological: `(Karlhofer, 2018; Town, 2018; Barkhov *et al.*, 2019)`.
- Quotations: short ones in quotation marks within the sentence (single or double, consistently); long ones (> ~3 lines) as an indented block without quotation marks, citation after it. No *ibid.*
- **Secondary referencing:** `West et al. (2007, quoted in Birch, 2017, p. 17)` / `(Leach, 2015, cited in Birch, 2017)`. **Only the source actually read (Birch) goes in the reference list.**
- Legislation in-text: `(Education Act 2011)`.

## Templates by source type

Italics shown as `*…*`. ⚠ = format inferred (no CTR 13th example) – tell the user to double-check in Cite Them Right Online (ARU login).

### Books and print-type sources
| Type | Template | Example |
|---|---|---|
| Book / print-like ebook (G1.1) | `Surname, I. (Year) *Title: subtitle*. Edn. Publisher.` | Cottrell, S. (2019) *The study skills handbook*. 5th edn. Red Globe Press. |
| Book 4+ authors | `Surname, I. et al. (Year) *Title*. Publisher.` | Petit, V. *et al.* (2020) *The anthropological demography of health*. Oxford University Press. |
| Ebook, unpaginated (G1.3) | `Surname, I. (Year) *Title*. Available at: DOI or URL (Accessed: date).` | Adams, D. (1979) *The hitchhiker's guide to the galaxy*. Available at: http://www.amazon.co.uk/kindle-ebooks (Accessed: 23 June 2021). |
| Audiobook (G1.4) | as unpaginated ebook; timestamp in the citation | James, L. (2017) *Odd girl out: an autistic woman in a neurotypical world*. Available at: https://www.audible.co.uk/ (Accessed: 18 June 2024). |
| Edited book | `Surname, I. (ed.)/(eds) (Year) *Title*. Publisher.` | Zurbriggen, E.L. and Capdevila, R. (eds) (2024) *The Palgrave handbook of power, gender, and psychology*. Palgrave Macmillan. |
| Chapter in edited book (G1.6) | `Surname, I. (Year) 'Chapter', in I. Surname (ed.), *Book*. Edn. Publisher, pp. x–y.` | Cole, E.R. (2023) 'Beyond identity: intersectionality and power', in E.L. Zurbriggen and R. Capdevila (eds), *The Palgrave handbook of power, gender, and psychology*. Palgrave Macmillan, pp. 29–42. |
| Book in another language (G1.8) | `Surname, I. (Year) *Title exactly as shown*. Publisher.` | Beauvoir, S. de (1966) *Les belles images*. Gallimard. |
| Translated book (G1.9) | `Surname, I. (Year) *Title*. Translated from the [Language] by I. Surname. Publisher.` | Delibes, M. (2013) *The path*. Translated from the Spanish by G. Haycraft and R. Haycraft. Dolphin Books. |
| Early printed book, no publisher (G1.11) | `Author (Year) *Title*. Place: printing statement.` | Adam, R. (1764) *Ruins of the palace of the Emperor Diocletian at Spalatro in Dalmatia*. London: Printed for the author. |
| Sacred text (G1.12) | `Title (Year) (Translator/edition). Publisher OR Available at: URL (Accessed: date).` – title **not** in italics; locator book/chapter:verse | King James Bible (1989) National Council of Churches. – in-text (King James Bible, 1989, Matthew 5: 3–12) |
| Graphic novel / manga (G1.13) | `Surname, I. (artist) and Surname, I. (author) (Year) *Title*. Translated by … (n vols). Publisher.` – roles in the order the source gives them | Arakawa, N. (artist) and Tsujimura, M. (author) (2021) *A school frozen in time* (4 vols). Kodansha USA. |
| Dictionary / encyclopedia entry | `Author (Year) 'Entry', in *Work*. Edn. Publisher. [Available at …]` – no author: start with `'Entry' (Year)` | Olby, R. (2014) 'Crick, Francis Harry Compton (1916–2004)', in *Oxford dictionary of national biography*. Online edn. Oxford University Press. Available at: https://doi.org/10.1093/ref:odnb/93883 |
| Report / grey literature (G9) | `Author/Org (Year) *Title*. Report no. Publisher. OR Available at: DOI or URL (Accessed: date).` | Deconinck, K. *et al.* (2023) *Towards resilient food chains*. OECD Food, Agriculture and Fisheries Papers, No. 205. OECD Publishing. Available at: https://doi.org/10.1787/18156797 |
| Government publication (G9.1) | `Department (Year) *Title*. (Command/series number). Publisher OR Available at: …` | Office for Students (2018) *Securing student success: regulatory framework for higher education in England*. Office for Students. |
| Thesis | `Surname, I. (Year) *Title*. Degree. Awarding institution. [Available at: URL (Accessed: date).]` | Robinson, F.J.G. (1972) *Trends in education in Northern England during the eighteenth century: a biographical study*. PhD thesis. Newcastle University. Available at: http://hdl.handle.net/10443/511 (Accessed: 3 August 2021). |
| Standard (G17.1) | `Organisation (Year) *Number: title*. Publisher OR Available at: URL (Accessed: date).` | British Standards Institution (2021) *BS EN IEC 60068-2-13:2021: Environmental testing. Tests. Test M: Low air pressure*. Available at: https://knowledge.bsigroup.com/ (Accessed: 30 June 2024). |

### Journals, newspapers, magazines, conferences, repositories
| Type | Template | Example |
|---|---|---|
| Journal article (print) (G2.1) | `Surname, I. (Year) 'Title', *Journal Title*, vol(issue), pp. x–y.` | Mirehie, M. and Gibson, H.J. (2020) 'Women's participation in snow-sports and sense of well-being: a positive psychology approach', *Journal of Leisure Research*, 51(4), pp. 397–415. |
| Journal article with DOI | … `pp. x–y. Available at: https://doi.org/…` | Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275–290. Available at: https://doi.org/10.1177/1524500419882391 |
| Journal article, URL only | … `Available at: URL (Accessed: date).` | Dutta, M. and Marjit, S. (2016) 'Intra-country technology transfer', *Indian Economic Review*, 51(1/2), new series, pp. 117–127. Available at: http://www.jstor.org/stable/44376239 (Accessed: 27 May 2024). |
| Article number | `*Journal*, vol, article n. Available at: …` | Erbil, D.G. (2020) 'A review of flipped classroom and cooperative learning method within the context of Vygotsky theory', *Frontiers in Psychology*, 11, article 1157. Available at: https://www.frontiersin.org/article/10.3389/fpsyg.2020.01157 (Accessed: 6 May 2024). |
| Article in press (G2.2) | `… *Journal* (in press). Available at: DOI or URL (Accessed: date).` | Le Breton-Miller, I. and Miller, D. (2024) 'A multi-level model of family enterprise corruption', *Journal of Family Business Strategy* (in press). Available at: https://doi.org/10.1016/j.jfbs.2024.100620 (Accessed: 6 May 2024). |
| Preprint / article in a repository, e.g. arXiv (G8.4) | `Surname, I. (Year) 'Title' [Version]. Available at: DOI or URL (Accessed: date if URL).` If published later, try to cite the published version. | Hanusa, C.R.H. and Vergo, E. (2024) 'Applying the iterative development process: the creation of fractal emergence' [Version 1 May 2024]. Available at: https://doi.org/10.48550/arXiv.2405.04544 |
| Newspaper (print) (G2.7) | `Surname, I. (Year) 'Title', *Newspaper*, Day Month, p. x.` | Mansell, W. and Bloom, A. (2012) '£10,000 carrot to tempt physics experts', *The Guardian*, 20 June, p. 5. |
| Newspaper (online) | `Surname, I. (Year) 'Title', *Newspaper*, Day Month. Available at: URL (Accessed: date).` | Geddes, L. (2021) 'Long Covid has more than 200 symptoms, study finds', *The Guardian*, 16 July. Available at: https://www.theguardian.com/society/2021/jul/15/long-covid-has-more-than-200-symptoms-study-finds (Accessed: 3 August 2021). |
| Magazine (G2.6) | `Surname, I. (Year) 'Title', *Magazine*, vol(issue) or Day Month, pp. x–y. [Available at …]` | Rundell, K. (2018) 'Consider the pangolin', *London Review of Books*, 40 (February). |
| Conference paper in proceedings (G3.2) | `Surname, I. (Year) 'Title', *Conference title*. Location, dates. Publisher, pp. x–y. [Available at …]` | Peeters, I., Grommen, S. and Tubbax, H. (2023) '(Digitally) transforming education in a large university', *Proceedings of the 9th international conference on higher education advances*. Universitat Politècnica de València (Spain), 19–22 June. Editorial Universitat Politècnica de València, pp. 683–690. Available at: https://headconf.org/head23book/head23book.pdf (Accessed: 6 May 2024). |
| Conference paper in journal | `Surname, I. (Year) 'Title' (from the *Conference*, Place, dates), *Journal*, vol(issue), pp. x–y. Available at: DOI` | Guo, H. *et al.* (2020) 'Pitch angle …' (from the 2020 Second International Conference on Artificial Intelligence Technologies and Application (ICAITA). Dalian, China, 21–23 August), *Journal of Physics: Conference Series*, 1651(1), pp. 1–9. Available at: https://doi.org/10.1088/1742-6596/1651/1/012144 |

### Law (UK/EU)
| Type | Template | Example |
|---|---|---|
| Act of Parliament (G10.5) | `*Title of Act Year*, c. number. [Available at: URL (Accessed: date).]` | *Finance Act 2024*, c. 3. Available at: http://www.westlaw.com (Accessed: 17 May 2024). – in-text (Finance Act 2024) |
| Statutory instrument (G10.6) | `*Title Year* (SI number/year). Available at: URL (Accessed: date).` | *Insolvency Proceedings (Monetary Limits) (Amendment) Order 2024* (SI 626/2024). Available at: https://www.legislation.gov.uk/uksi/2024/626/contents/ (Accessed: 17 May 2024). |
| Inquiry / Command paper | `Author (Year) *Title* (HC/Cm number). Publisher.` | Laming, Lord (2003) *The Victoria Climbé inquiry* (HC 5730). The Stationery Office. |

### Web, data and digital
| Type | Template | Example |
|---|---|---|
| Webpage with author (G24.1) | `Surname, I. (Year) *Title of page*. Available at: URL (Accessed: date).` | Ignatiou, N. (2023) *Cost of living crisis: the statistics around the world*. Available at: https://www.actionaid.org.uk/blog/2023/11/13/cost-living-crisis-statistics (Accessed: 27 May 2024). |
| Webpage, organisation (G24.2) | `Organisation (Year) *Title*. Available at: …` | American Psychological Association (2024) *Misinformation and disinformation*. Available at: https://www.apa.org/topics/journalism-facts/misinformation-disinformation (Accessed: 1 June 2024). |
| Webpage, no author | `*Title* (Year) Available at: …` | *From the 'Mona Lisa' to 'The wedding feast at Cana': the Salle des États* (2021) Available at: https://www.louvre.fr/… (Accessed: 3 August 2021). |
| Online PDF / document | as report or webpage | Nursing & Midwifery Council (2018) *The code: professional standards of practice and behaviour for nurses, midwives and nursing associates*. Available at: https://www.nmc.org.uk/…/nmc-code.pdf (Accessed: 1 September 2021). |
| Blog post (G24.6) | `Surname, I. (Year) 'Post title', *Blog title*, Day Month. Available at: URL (Accessed: date).` Use the name or alias the blogger uses. | Suter, I. (2024) 'How does the electricity grid work?', *Good energy blog*, 17 January. Available at: https://www.goodenergy.co.uk/blog/how-does-the-electricity-grid-work/ (Accessed: 18 May 2024). |
| Wiki, e.g. Wikipedia (G24.7) | `'Article title' (Year last updated) *Wiki name*. Available at: URL (Accessed: date).` Warn that many tutors do not accept wikis. | 'Thomas Telford' (2024) *Wikipedia*. Available at: http://en.wikipedia.org/wiki/Thomas_Telford (Accessed: 2 June 2024). – in-text ('Thomas Telford', 2024, para. 1) |
| Press release (G2.9) | `Org (Year) 'Title', Day Month [Press release]. Available at: URL (Accessed: date).` | The White House (2024) 'A proclamation on National Mental Health Awareness Month, 2024', 30 April [Press release]. Available at: https://www.whitehouse.gov/briefing-room/presidential-actions/2024/04/30/a-proclamation-on-national-mental-health-awareness-month-2024/ (Accessed: 23 June 2024). |
| Leaflet (G25.3) | `Author (Year) *Title* [Leaflet]. Date obtained.` | Shared Interest (no date) *Make your money count* [Leaflet]. 4 June 2024. |
| Display board, e.g. in a museum (G25.5) | `*Title* (Year) Display board at Venue, city, date observed.` | *Paintings of John Martin* (2017) Display board at Laing Art Gallery exhibition, Newcastle upon Tyne, 23 June 2024. |
| Research dataset (G17.3) | `Author/Org (Year) 'Title of data'. Available at: DOI or URL (Accessed: date if URL).` | National Cancer Institute (2021) 'Surveillance Epidemiology and End Results (SEER) Data 1973–2024'. Available at: https://seer.cancer.gov/mortality/ (Accessed: 14 May 2024). |
| Map dataset, incl. LIDAR (G18.4) | `Org (Year) *Datafile title* [Dataset]. Available at: URL (Accessed: date).` | Ordnance Survey (2024) *Birmingham city centre* [Dataset]. Available at: https://digimap.edina.ac.uk/ (Accessed: 5 July 2024). |
| Printed map (G18.1) | `Corporate author (Year) *Title*, sheet n, scale. Publisher (Series).` | Ordnance Survey (1988) *Cheviot Hills and Kielder Forest area*, sheet 80, 1:50,000. Ordnance Survey (Landranger series). |
| Online map, incl. Google Maps and Digimap (G18.2) | `Publisher (Year) *Map section*, sheet or tile, scale. Available at: URL (Accessed: date).` | Google (2024) *Cardiff Bay*. Available at: https://www.google.co.uk/maps (Accessed: 5 July 2024). / Ordnance Survey (2024) *Tiddenfoot Lake*, Tile sp92sw, 1:10,000. Available at: https://digimap.edina.ac.uk/ (Accessed: 5 July 2024). |
| Software (G23.2) | `Developer (Year) *Title* (Version x) [Computer program]. Available at: URL (Accessed: date).` | TechSmith (2023) *Camtasia 2023* (Version 2023.0.0) [Computer program]. Available at: https://www.techsmith.com/camtasia.html (Accessed: 26 May 2024). |
| Mobile app (G23.3) | `Developer (Year) *Title* (Version x) [Mobile app]. Available at: URL (Accessed: date).` | von Ahn, L. and Hacker, S. (2024) *Duolingo* (Version May 14, 2024) [Mobile app]. Available at: https://www.duolingo.com/ (Accessed: 26 May 2024). |
| Video game (G23.1) | `Developer (Year) *Title* [Video game]. Publisher. Available at: URL (Accessed: date).` | Ironwood Studios (2024) *Pacific drive* [Video game]. Kepler Interactive. Available at: https://www.pacificdrivegame.com/ (Accessed: 26 May 2024). |

### Social media (G26)
Use the author's name as displayed: invert a personal name (`Robinson, N.`); keep a handle or brand name exactly as written, including lower case (`urbanstoriesyt`). Use the URL of the post itself. For a long post, quote the opening words and end with `…`.

| Type | Template | Example |
|---|---|---|
| Post: X, Threads, Facebook, Instagram, TikTok, Weibo, Tumblr, Bluesky (G26.2) | `Author (Year) 'Text or description of post' [Platform] Day Month. Available at: URL (Accessed: date).` – **no full stop after the platform** | Robinson, N. (2023) 'Is it me or is the news world spinning faster these days?' [X] 25 June. Available at: https://twitter.com/bbcnickrobinson/status/1672870705334034433 (Accessed: 17 May 2024). |
| Post in a community: Reddit, Discord (G26.2) | `Author (Year) 'Post', *Community or channel* [Platform] Day Month[, time]. Available at: URL (Accessed: date).` | Caro from France (2024) 'Falloir', *Learning language hub # French* [Discord] 20 May, 17:00. Available at: https://discord.com/channels/1088315836885905481/1088315839024988209 (Accessed: 21 May 2024). |
| Whole profile or page (G26.1) | `Author (Year last updated) [Platform]. Available at: URL (Accessed: date).` | University of Canberra (2024) [Facebook]. Available at: https://www.facebook.com/UniversityOfCanberra/ (Accessed: 6 June 2024). |
| Image or video viewed as a visual, e.g. on Instagram, Pinterest or TikTok (G19.6b) | `Creator (Year) *Title or description* [Platform]. Available at: URL (Accessed: date).` | stanitsa_dance (2021) *Cossack dance ensemble* [Instagram]. Available at: https://www.instagram.com/p/COI_slphWJ_/ (Accessed: 13 June 2024). |
| ⚠ Comment on a post or video (YouTube, Instagram) | `Commenter (Year) 'Comment text' [Platform comment] Day Month. Available at: URL of comment (Accessed: date).` | – |
| Private group or messaging (WhatsApp, Snapchat, closed Discord) | personal communication (see below) | – |

### Audio-visual
| Type | Template | Example |
|---|---|---|
| YouTube / online video (G22.4) | `Uploader (Year) *Title*. Day Month. Available at: URL (Accessed: date).` | TED (2024) *Bari Weiss: courage, the most important virtue*. 30 May. Available at: https://www.youtube.com/watch?v=AW3klebbNYY (Accessed: 31 May 2024). – in-text (TED, 2024, 15:50) |
| Film at the cinema (G22.3a) | `*Title* (Year) Directed by I. Surname. [Feature film]. Distributor.` | *Hoard* (2023) Directed by L. Carmoon. [Feature film]. Erebus Pictures. |
| Film (streaming) (G22.3b) | `*Title* (Year) Directed by I. Surname. Available at: Service (Accessed: date).` | *Society of the snow* (2024) Directed by J.A.G. Bayona. Available at: Netflix (Accessed: 5 June 2024). |
| Film (DVD/Blu-ray) (G22.3c) | `*Title* (Year) Directed by I. Surname. [Medium]. Distributor.` | *The fifth element* (1997) Directed by J. Besson [DVD]. Twentieth Century Fox. |
| TV programme, broadcast (G22.1a) | `*Programme* (Year) Channel, Day Month, time.` | *The apprentice* (2024) BBC One Television, 8 February, 21:00. |
| TV episode, broadcast (G22.1b) | `'Episode' (Year) *Series*, season n, episode n. Channel. Day Month, time.` | 'Flanders' ladder' (2024) *The Simpsons*, season 29, episode 21. Channel 4. 20 May, 18:30. |
| TV programme, streaming or catch-up (G22.2a) | `*Programme* (Year) series n. Production company. Available at: Service (Accessed: date).` | *Shogun* (2024) series 1. DNA Films. Available at: Disney+ (Accessed: 5 May 2024). |
| TV episode, streaming or catch-up, e.g. Netflix, iPlayer, Box of Broadcasts (G22.2b) | `'Episode' (Year) *Series*, series n, episode n. Production company. Available at: Service (Accessed: date).` | 'The eightfold fence' (2024) *Shogun*, series 1, episode 4. DNA Films. Available at: Disney+ (Accessed: 5 May 2024). |
| Radio (G21.1) | `*Programme* (Year) Channel, Day Month[, time]. [Available at: URL (Accessed: date).]` | *Political thinking with Nick Robinson* (2023) BBC Radio 4, 18 November. Available at: https://www.bbc.co.uk/programmes/m001slfd (Accessed: 12 May 2024). |
| Podcast (G21.2) | `Presenter (Year) *Series: episode* [Podcast]. Day Month. Available at: URL (Accessed: date).` | Garnett, J. (2023) *Healthcare people: episode 4: building capacity and optimising workforce* [Podcast]. 5 June. Available at: https://www.nhsprofessionals.nhs.uk/campaigns/podcasts (Accessed: 25 May 2024). – in-text (Garnett, 2023, 12:10) |
| Music track, streaming (G21.3) | `Artist (Year) 'Track', *Album*. Available at: Service (Accessed: date).` | Swift, T. (2023) 'Shake it off', *1989 (Taylor's version)*. Available at: Spotify (Accessed: 14 August 2024). |
| Album, streaming (G21.3) | `Artist (Year) *Album*. Available at: Service (Accessed: date).` | Swift, T. (2023) *1989 (Taylor's version)*. Available at: Spotify (Accessed: 14 August 2024). |

### Images and art (G19)
Cite what you saw, in the format you saw it: the original in a gallery, a reproduction online, or a figure in a book.

| Type | Template | Example |
|---|---|---|
| Artwork seen in person: painting, sculpture, monument (G19.2) | `Artist (Year) *Title* [Medium]. Location (Viewed: date).` | Martin, J. (1817) *The bard* [Painting]. Laing Art Gallery, Newcastle upon Tyne (Viewed: 21 February 2024). |
| Artwork viewed online (G19.3) | `Artist (Year) *Title* [Medium]. Available at: URL (Accessed: date).` | Dalí, S. (1958) *Madonna* [Oil on canvas]. Available at: http://www.oxfordartonline.com (Accessed: 9 June 2024). |
| Digital art / NFT (G19.4) | `Artist (Year) *Title* [Digital art]. Available at: URL (Accessed: date).` | Ludy, S. (2021) *Sky Lapis* [Digital art]. Available at: https://www.saraludy.com/skylapis (Accessed: 6 June 2024). |
| Exhibition (G19.1a) | `*Title* (Year) [Exhibition]. Venue, city. Dates.` – known artist: `Artist (Year) *Title* [Exhibition or Online exhibition]. Venue. Dates. [Available at …]` | *Andy Warhol now* (2020–2021) [Exhibition]. Museum Ludwig, Koln, Germany. 12 December 2020–13 June 2021. |
| Installation / exhibit (G19.1b) | `Artist (Year) *Title* [Installation]. Gallery (Viewed: date).` | Emin, T. (1999) *My bed* [Installation]. Tate Gallery, London (Viewed: 31 October 2000). |
| Photograph, print (G19.6a) | `Photographer (Year) *Title* [Photograph]. Publisher.` | Thomas, T. (2024) *Redevelopment in Byker* [Photograph]. Then & Now Publishing. |
| Image online, incl. library databases (G19.6b) | `Creator (Year) *Title or description* [Medium]. Available at: URL (Accessed: date).` | Conway, D. (1991) *Adzido Pan African dance* [Photograph]. Available at: https://www-bridgemaneducation-com.ezphost.dur.ac.uk/en/asset/3890655/ (Accessed: 13 June 2024). |
| Image with no creator (G19.6c) | `*Title* (Year) [Medium]. Available at: URL (Accessed: date).` | – |
| GIF sent to you (G19.7) | personal communication (see Teaching material, people, AI) | Walters, F. (2024) WhatsApp message to John Stephens, 6 June. |
| Word cloud / infographic (G19.8) | `Creator (Year) *Title* [Infographic] or [Wordcloud]. Available at: URL (Accessed: date).` | Zarfoss, M.R. (2024) *Biodiversity and security: an ecological security infographic* [Infographic]. Available at: https://councilonstrategicrisks.org/2024/01/26/biodiversity-and-security-an-ecological-security-infographic/ (Accessed: 21 May 2024). |
| Stock image or clip art inside software, e.g. Microsoft 365, Canva (G19.9–19.10) | `*Short description* (Year or no date) [Microsoft stock image]. (Accessed: date).` – no URL needed | *Red and white beach umbrellas* (no date) [Microsoft stock image]. (Accessed: 16 May 2024). |
| Adapted image (G19.11) | `Creator (Year) *Title* [Image]. Available at: URL (Accessed: date).` plus a caption `Fig. n Description. Adapted from Creator (Year).` | Brown, G. (2024) *Red blood cells and why they are important* [Image]. Available at: www.humanbody.org/red-blood-cells (Accessed: 15 May 2024). |
| Graffiti (G19.14) | `Artist or title (Year) *Description, with tag if any* [Graffiti]. Location (Viewed: date).` | Banksy (2024) *Green tree* [Graffiti]. Hornsey Road, Finsbury Park, London, United Kingdom. (Viewed: 20 March 2024). |
| Poster (G19.21) | `Artist (Year) *Title* [Poster]. Location and dates of event. Dimensions.` | Chagall, M. (no date) *Le violiniste* [Poster]. 84cm × 48cm. |
| Figure/table reproduced from a book or article (G19.5) | full entry for the book or article; the citation gives page and figure: `(Strong, 1990, p. 62, Fig. 12)` | Strong, R. (1990) *Lost treasures of Britain*. Viking. |

### Archives (G28)
| Type | Template | Example |
|---|---|---|
| Manuscript, author known (G28.1) | `Author (Year) *Title*, Date. Collection and reference number. Archive, place.` | Newton, W. (1785) *Letter to William Ord*, 23 June. Ord Manuscripts 324 E11/4, Northumberland Archives, Woodhorn. |
| Manuscript, no author (G28.1) | `*Title* (Year) Collection, reference number. Archive, place.` | *Fenham journal* (1795) Ord Manuscripts, 324 E12, Northumberland Archives, Woodhorn. |
| Whole collection (G28.2) | `Archive, Collection.` (no date) | British Library, Lansdowne MS. – in-text (British Library, Lansdowne MS) |
| Manuscript in a digital collection (G28.3) | `Author or *Title* (Year) Date. Collection and reference number. Available at: name of digital collection (Accessed: date).` | *Consultation at Greenwich* (1561) 1 May. Calendar of State Papers, Domestic Series, Elizabeth I, vol. 17(1), p. 175. Document Ref.: SP 12/17 f.1. Available at: State Papers Online (Accessed: 6 June 2024). |

### Teaching material, people, AI
| Type | Template | Example |
|---|---|---|
| Live lecture, in person or online (G7.1) | `Lecturer (Year) 'Title' [Lecture]. Module code: *Module title*. Institution. Day Month.` | May, P. (2024) 'Banking regulation' [Lecture]. BUS316: *BSc Economics*. Northumbria University. 21 February. |
| Recorded lecture, VLE only (G7.2) | `Lecturer (Year) 'Title' [Recorded lecture]. Module code: *Module title*. Institution. Day Month. Available at: VLE URL (Accessed: date).` Public recordings: cite as online video. | Brown, T. (2024) 'Bridge construction techniques' [Recorded lecture]. ENG1145: *BEng*. Durham University. 21 March. Available at: [VLE URL] (Accessed: date). |
| VLE material / lecture notes (G7.4) | `Tutor (Year) 'Title of item', Module code: *Module title*. Institution. Available at: VLE URL (Accessed: date).` | Hadley, S. (2024) 'Biomechanics: introductory readings', BM289: *Sport biomechanics*. University of Cumbria. Available at: https://mylearning.cumbria.ac.uk (Accessed: 7 April 2024). |
| Unpublished handout (G7.3) | `Tutor (Year) 'Title'. Module code: *Module title*. Institution. Unpublished.` | Hooks, B. (2016) 'Academic writing skills'. SE409: *Public relations and media*. South East Technological University. Unpublished. |
| Personal communication: email, phone, chat, WhatsApp etc. – goes in the reference list (G32) | `Sender (Year) Medium to/with Receiver, Day Month.` | Walters, F. (2024) Email to John Stephens, 14 August. / Walters, F. (2024) WhatsApp message to John Stephens, 6 June. |
| Published interview (G6) | `Interviewee (Year) Interviewed by Name for *Programme/Publication*, Channel, Day Month. [Available at …]` | Obama, B. (2015) Interviewed by Jon Sopel for *BBC News*, 24 July. Available at: http://www.bbc.co.uk/news/world-us-canada-33646543 (Accessed: 16 June 2024). |
| Interview you conducted | `Interviewee (Year) 'Title'. Interviewed by Name, Day Month.` | Belvedere, T. (2024) 'Interview with Thomas Belvedere'. Interviewed by Christine Temple, 16 February. |
| Generative AI – private output (G33.1) | `Company (Year) Tool response to Your Name, Day Month.` | OpenAI (2024) ChatGPT response to John Stephens, 2 April. / Anthropic (2026) Claude response to Jane Smith, 8 December. |
| Generative AI – shared link: text (G33.3a) | `Company (Year) AI-generated text by Tool with prompt 'prompt', Day Month. Available at: share URL (Accessed: date).` | Google (2024) AI-generated text by Gemini with prompt 'In the UK what are the advantages of an organisation becoming a charitable incorporated organisation (CIO)? Provide references to support the advantages', 23 May. Available at: https://aiarchives.org/id/pEBovpbrWSXwNXJ1MRnr (Accessed: 31 May 2024). |
| Generative AI – shared link: code, music, video, image (G33.3b–e) | `Company (Year) AI-generated [code/music/video/image] by Tool with the prompt 'prompt', Day Month. Available at: URL (Accessed: date).` | Hotpot AI (2024) AI-generated image by Hotpot AI art generator with prompt 'Draw a beach with white sand, turquoise sea and blue sky', 23 May. Available at: https://hotpot.ai/s/share/8/8-7ItMroYssXBnEzm (Accessed: 31 May 2024). |
| Generative AI – found online, made by others (G33.2) | reference by medium, AI company/tool as author | Shutterstock AI (2023) *Photo of pond with lotus flower* [Digital art]. Available at: https://www.shutterstock.com/image-generated/photo-pond-lotus-flower-2252080005 (Accessed: 31 May 2024). |

AI notes:
- The author is the company (OpenAI, Anthropic, Google, Microsoft), not "OpenAI ChatGPT" (a 2023 form, now superseded).
- In the text, describe the prompt: "When prompted by the author to define 'academic integrity', ChatGPT (OpenAI, 2024) responded …".
- For an AI image used in your work, add a caption: *Figure 2 AI image created by Hotpot AI (2024).*
- Recommend keeping prompts and responses in an appendix, and checking the module's AI policy. At ARU, failing to acknowledge AI use may count as academic misconduct.
- References that AI tools produce must be checked: some are hallucinations.

## Legacy-style check

If the user pastes an existing reference, correct it and point out any of these (old ARU Harvard / pre-13th errors):
- year without brackets (`Smith, J., 2019.`)
- `ed.` for edition
- `[online]`, `<URL>`, `[Accessed …]`, `Available from:`, `Available through:`
- `Anon.`
- `&` between authors
- `pp.12` without a space, or a hyphen in page ranges
- place of publication (`London:`)
- access date after a DOI
- article titles without quotation marks
- title case in book/article titles

Some pages on the ARU library site (for example the map examples at library.aru.ac.uk/referencing/harvard.htm) still show old ARU Harvard examples. Do not copy their format.

## Output format

Write explanations in English by default; if the user writes in another language, explain in that language. The reference itself always stays in English CTR form.

```
**Source type:** Journal article with DOI (G2.1)

**Reference list:**
Larson, R.B. and Farac, J.M. (2019) 'Profiling green consumers', *Social Marketing Quarterly*, 25(4), pp. 275–290. Available at: https://doi.org/10.1177/1524500419882391

**In-text:** (Larson and Farac, 2019) · narrative: Larson and Farac (2019) · with page: (Larson and Farac, 2019, p. 280)

**Check:** – (or list of [MISSING]/[CHECK] items and ⚠ inferred format)
```

- Use Markdown italics (`*…*`) so the user can paste into Word with formatting; if they want plain text, add a note which parts are italic.
- For several sources at once, give each block, then a combined **Reference list** sorted alphabetically.
- Don't guess. If a key element (author, year, title, publisher, URL) can't be found, ask one short question or output with `[MISSING: …]`.
- Authoritative source if in doubt: Cite Them Right Online (ARU login via library.aru.ac.uk/referencing/ctr.html) or the 13th-edition book.
