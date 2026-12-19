---
name: cite
description: Creates correct Chicago-style citations (following the 18th edition of The Chicago Manual of Style, notes-bibliography and author-date) from pasted files, online sources, photos, screenshots or copied text. Use when a source should be cited, or when a footnote, bibliography entry, reference list entry or Chicago reference is needed. Also for German requests (Chicago-Zitat, Fußnote, Literaturverzeichnis).
---

# Chicago-Style Citation Generator (following CMOS, 18th edition)

*Independent project, not affiliated with or endorsed by the University of Chicago Press or The Chicago Manual of Style. The rules are summarized in our own words; all example citations are invented. For authoritative guidance, consult the manual.*

**Notation in this skill:** short examples in running text are set between angle brackets ⟨ ⟩. The brackets only mark the example; never output them. Longer examples are given as list lines with a label (N, SN, B, RL, T, see section 3); output only the text after the label.

The user provides a source: a file (PDF, Word, image), an online address, a photo or screenshot of a title page or an object, or copied text (e.g., a catalog record). You produce the Chicago references for it. Write explanations and questions in the **language of the request** (English by default); the citations themselves follow English-language Chicago conventions unless the user asks for a German-language variant (section 9).

Foundations: the CMOS Citation Quick Guide, the Library of Congress guide "Citing Primary Sources – Chicago", and the Berlin Universities Publishing "KI-Handreichung – Chicago" (AI guidance). The same rules, with invented examples, are set out in the Chicago-ish rulebook (German and English).

Cross-checked against university style guides (Western Sydney; Institute for Media Culture and Theatre, Cologne; Department of the Study of Religions, Cologne) and the 17th edition. The core rules were checked against the printed 18th edition (University of Chicago Press, 2024): §1.28, 8.4–8.15, 8.155–8.156, 8.192–8.194, 8.196–8.200, 9.63–9.64, 13.6–13.17, 13.21–13.26, 13.32, 13.35–13.37, 13.45, 13.61, 13.76, 13.78–13.86, 13.90–13.101, 13.106–13.114, 13.116–13.121, 13.123–13.128, 14.6–14.17, 14.19–14.22, 14.25, 14.30–14.39, 14.44–14.51, 14.52–14.60, 14.69–14.79, 14.83, 14.87–14.100, 14.103–14.128, 14.130–14.150, 14.153–14.173, 14.177–14.181, 14.190–14.191, 14.205–14.207, 15.43–15.49, 15.79–15.94 (full review of chapters 13 and 14 in December 2026). Rules without a paragraph number, or marked "derived", have not been checked against the original. Paragraph numbers in this skill refer to the 18th edition.

**Precedence:** If the user names an institutional, publisher or department style sheet, it takes precedence over CMOS (profiles in section 9).

## 1. Workflow

1. **Read the source.** Online address: open the page (title, authors, date, DOI, publisher/site, container). File/photo: read the title page, copyright page, running heads and footers, metadata. For a DOI or ISBN, complete the data from the publisher's page, the DOI resolver or a library catalog if you have web access.
2. **Determine the source type** (sections 4–8). Hints: DOI → usually a journal article; ISBN → book; "PhD diss."; a newspaper site; a Library of Congress, archive or manuscript collection page → primary source (section 7); a shared conversation online address from ChatGPT, Gemini or Claude → AI content; a code repository (GitHub, GitLab), a software package page or app store page, a version number → software (section 6b); a museum collection page → artwork (section 6a); a social media online address → post, comment or profile (section 6); a podcast episode, a working paper or preprint server, a dataset repository, a patent or standard number → sections 5, 6a, 6b; a Bible verse or a classical text with standard divisions → section 6a (sacred and classical texts); a court decision or statute → section 6a (legal); an audiobook, a multivolume work, an introduction or foreword by someone else, a letter in a published edition, an exhibition catalog → section 4; an article number instead of pages, an accepted or ahead-of-print article, a press release, a letter to the editor → section 5; a fragment, inscription or papyrus, a standard edition with its own pagination (e.g., Kant) → section 6a; a teaching shared by an Indigenous Elder or Knowledge Keeper → section 6; an online map, a microfilm or microfiche, a book printed before about 1800 without page numbers → section 7; a title in another language or script → section 3. **AI: tool or content?** If specific AI output is quoted or paraphrased → section 8. If an AI program was only used as a tool (coding, transcription, analysis) → cite it as software (section 6b) and offer a disclosure sentence (§14.112).
3. **Extract fields** into an internal record: persons with role (author, editor, translator, illustrator, interviewer, photographer, performer), title and subtitle, container (journal, edited volume, site, collection), volume/issue, date, publisher, place (only before 1900), pages or locator, DOI/online address/database, modification or access date, collection/repository/call number; for AI: prompt, tool, version, developer, date, share page.
4. **Never invent anything.** If a required element is missing (year, pages, issue, cited page), insert a visible placeholder such as ⟨[page?]⟩ or ⟨[year?]⟩ and ask specifically at the end. State in the note below the citation which details you inferred rather than read.
5. **Render all forms from the same record** (section 3) so that they match.
6. **Check how the citation is used:** several sources in one note or parenthesis, ⟨see⟩/⟨cf.⟩, or the author named in the running text change the form (section 3, “Citations in the text”).

## 2. Output format

Default output unless the user asks for something else:

> **Source type:** …
>
> **Notes-Bibliography**
> - Note: …
> - Short note: …
> - Bibliography: …
>
> **Author-Date**
> - In text: (…)
> - Reference list: …
>
> **Notes:** missing/inferred details, open questions (only if needed)

- Italics with Markdown ⟨*…*⟩ (usually carries over as italics when pasted into Word). If the user wants "plain text only", name the italicized parts instead.
- Typographic quotation marks “ ” and ’, en dash – in page ranges (165–76).
- Notes without a note number. No bibliography/reference list entry where the rules provide none (social media, personal communication, unpublished interviews, sacred and classical texts cited by standard divisions, statutes and court decisions, AI without a public share page, inaccessible manuscript); then output "no entry (note/text only)".
- If the user asks for only one system or one form, output only that.
- Several sources at once: each one separately, then, on request, an alphabetized bibliography or reference list. If the user wants them **in one note or one parenthesis**, combine them as in section 3 (“Citations in the text”).

## 3. Form grammar

| Form | Separators | Pattern (book) |
|---|---|---|
| Note | commas, publisher + year in parentheses | ⟨Firstname Lastname, *Title: Subtitle* (Publisher, Year), page.⟩ |
| Short note | commas | ⟨Lastname, *Short Title*, page.⟩ |
| Bibliography | periods, only the first name inverted | ⟨Lastname, Firstname. *Title: Subtitle*. Publisher, Year.⟩ |
| Reference list (A-D) | like bibliography, year right after the name | ⟨Lastname, Firstname. Year. *Title: Subtitle*. Publisher.⟩ |
| In text (A-D) | no comma between name and year | ⟨(Lastname Year, page)⟩ |

Abbreviations in the examples below: N = note, SN = short note, B = bibliography, RL = reference list, T = in-text citation.

- Page numbers without "p.". **Abbreviate inclusive numbers** (§9.63):
  - less than 100, and 100 or multiples of 100: all digits (⟨4–9⟩, ⟨58–61⟩, ⟨85–104⟩, ⟨300–312⟩, ⟨2000–2017⟩)
  - 101 through 109, 201 through 209, etc.: changed part only (⟨104–9⟩, ⟨502–36⟩, ⟨3305–8⟩)
  - 110 through 199, 210 through 299, etc.: two digits, more if needed to include all changed parts (⟨415–19⟩, ⟨675–712⟩, ⟨2134–47⟩, ⟨2397–403⟩, ⟨13995–4007⟩)
  - never abbreviate roman numerals (⟨xiv–xix⟩) or page numbers with a letter prefix (⟨S53–S76⟩, §14.78)
  - **⟨f.⟩, ⟨ff.⟩, ⟨passim⟩** (§14.48): give the exact range (⟨45–47⟩) instead of ⟨45f.⟩/⟨45ff.⟩; use ⟨ff.⟩ only when no useful final number can be given, then without a space (⟨220ff.⟩); ⟨passim⟩ only after a stated range (⟨324–32 passim⟩). In the German variant ⟨45 f.⟩/⟨45 ff.⟩ is common practice; label it as such.
  - alternative: full numbers everywhere (⟨415–419⟩, §9.64); institutional profiles that require this take precedence
- Short titles (§13.36): no more than about four words; use the key words of the main title in their original order; drop the subtitle (“Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s” → “Salt Money”). An initial *A* or *The* is usually dropped from longer English titles (*The Lantern Years: A Coastal Childhood* → *Lantern Years*) but may stay if the title is short. Titles of four words or fewer are seldom shortened. **Other languages:** never drop a word that governs the ending of a word kept in the short title. In German, an article before an adjective stays (*Das stille Ufer der Nordsee* → *Das stille Ufer*, not *Stille Ufer*; *Die langen Winter der Küste* → *Die langen Winter*, not *Langen Winter*); an article directly before a noun may go (*Die Ordnung der Häfen* → *Ordnung der Häfen*). A capitalized adjective used as a noun still takes its ending from the article, so the article stays (*Die Fremden am Hafen* → *Die Fremden*, not *Fremden*; likewise *Die Alten*, *Das Andere*). If in doubt, keep the article.
- **Short forms of names** (§13.35): only the last name; ⟨ed.⟩, ⟨eds.⟩, ⟨trans.⟩ after a name are **omitted** in short notes (⟨Okafor, *Harbors and Hinterlands*, 91⟩, not ⟨Okafor, ed., …⟩).
- Subsequent citations: short note (author + short title; author only or title only if unambiguous). "Ibid." only if the user wants it (CMOS discourages it, §13.37; many universities require it, German ⟨Ebd.⟩).
- If the work has a full bibliography, even the first note may use the short form (§13.21); CMOS prefers shortening wherever possible in that case (§13.32). Output it that way on request; the default remains a full note at first mention. Without a bibliography, repeat the full note the first time a source appears in each new chapter (§13.32).
- With a short note, the page is repeated even if it is the same as in the previous note (with ⟨Ibid.⟩ it is not; §13.37). Given names may be dropped from a note when they already appear in the sentence it documents (§13.61).
- Commas and periods go **inside** closing quotation marks. Nested quotation marks are single: ⟨“Why ‘Salt Money’ Mattered,” …⟩.
- **Italics:** stand-alone works (books, journals, newspapers, magazines, films, albums, shows, podcasts). **Quotation marks:** parts and unpublished works (articles, chapters, dissertations, online pages, posts, songs). **Works of art and photographs** (paintings, drawings, photographs, statues, series of such works) have **italic** titles, even when the title was added by someone else (§8.200, §14.133); catalog captions and other descriptions are roman without quotation marks; artworks of antiquity (ancient statues and the like) are usually roman. Titles of ancient and classical **texts** are italic like books (section 6a). **Software and apps** roman without quotation marks (Zotero, LibreOffice Writer, §8.156); **video games** italic like films (*Minecraft*, §8.192); **other games** (board, card and party games) are **roman**, capitalized only if trademarked (Scrabble, but chess; §8.192). Software and product names in all lowercase get an initial capital (pandas → Pandas, §8.155); intercaps stay (iPad). This does not apply to personal names: a person who writes their name in lowercase keeps it (section 3, special cases). **Musical works** (§8.196–8.198): operas, oratorios, tone poems and other long compositions italic (*The Lighthouse Keeper*); songs and other short pieces in quotation marks (“Low Tide”); instrumental works known by a generic name (symphony, sonata, concerto, mass, nocturne) are **roman without quotation marks**, with ⟨No.⟩ and the key capitalized (⟨Symphony No. 2 in D Minor⟩, ⟨Mass in B Minor⟩); a nickname of the work may be italic in parentheses (⟨Symphony No. 2 in D Minor (*Northern*)⟩); opus and catalog numbers roman (⟨op. 31⟩, ⟨K. 475⟩, ⟨BWV 232⟩), preceded by a comma only after a full title (⟨Sonata in E-flat, op. 31⟩, but ⟨Sonata op. 31⟩). **Roman:** site names in title case (⟨Google Scholar⟩, ⟨Wikipedia⟩, ⟨YouTube⟩, ⟨GitHub⟩; §14.103). Exception: sites that share their name with a work normally italicized, or that belong to a category normally italicized (periodical, book), are italicized, e.g., the site of a newspaper or an online encyclopedia or dictionary (*Britannica*, *Merriam-Webster*, *The Chicago Manual of Style Online*); Wikipedia and other Wikimedia sites stay roman. News services of broadcasters (the news site of a public or private broadcaster) are treated like periodicals and italicized; the broadcaster's general site stays roman [derived]. **Blogs** are italicized like periodicals (e.g., *Footnote Diaries*, §14.103, §14.105). Also roman: site owners, databases, format descriptions (Kindle), archival collections, descriptive titles that are not real titles (e.g., ⟨Clara Ehrenberg to Friedrich Ahlers⟩).
- **Titles within titles** (§13.96–13.97): a title normally italicized that appears **within an italic title** is put in quotation marks, never left in italics (⟨*Notes on “The Silent Shore”*⟩); a title in quotation marks within a quoted title takes single quotation marks (⟨“Rereading ‘Low Tide’”⟩); an italic title within a roman title (article, chapter) stays italic (⟨“Rereading *The Silent Shore*”⟩). Species names and ship names may stay italic, also within an italic title; this skill keeps them italic (18th ed.; the 17th edition set them roman there); gene symbols that are italic by convention stay italic in the same way (⟨“*KLP4* Expression in Kelp”⟩) [derived], and the second part of a species name stays lowercase (⟨“Kelp Loss and *Laminaria digitata* on the Northern Coast”⟩).
- For English-language periodicals, an initial "The" may be dropped in citations (*Northfield Courier*, not *The Northfield Courier*; §14.69, §14.87, §14.91); this skill drops it by default. An initial article in another language stays (*Der Spiegel*, *Le Monde*; §13.100).
- **Title punctuation** (§13.90–13.98): a colon separates title and subtitle, even if the title page uses a period, a dash or a line break. A generic subtitle such as ⟨A Novel⟩ can usually be omitted (§13.91). Exceptions: if the main title ends with a question mark or exclamation point, **no colon** follows (⟨*Where the Tide Turns? Essays on Coastal Memory*⟩); but if a closing quotation mark follows the ⟨?⟩/⟨!⟩, the colon stays (⟨*“Lights Out!”: Keepers in Wartime*⟩). Other punctuation after ⟨?⟩/⟨!⟩ stays (⟨“Who Kept the Light?,” 45⟩), but a period after it is dropped. In a short title, a ⟨?⟩/⟨!⟩ that makes no sense out of context may be dropped (§13.98). **Two subtitles:** colon before the first, semicolon before the second (⟨*Harbor Lights: A History; With a Catalog of Lamps*⟩). Double titles with "or": follow the title page, otherwise ⟨*The Keeper, or The Long Night*⟩. **Emojis and other symbols in titles** of articles, books or talks are kept as in the source, as for social media posts; punctuation follows as usual (⟨“Can Lighthouses Talk? 🗼”⟩) [derived from §14.106]. A symbol that has **no character code** is described in brackets, roman (⟨[untitled symbol]⟩), and explained in the notes. Brackets or parentheses that are **part of a title** stay as printed (⟨*[sic] Harbor*⟩); say in the notes that they belong to the title, because brackets otherwise mark additions. A period that is part of a title stays (⟨*STILL.*⟩); no second period follows, a comma does. A title the author deliberately sets **in lowercase** keeps it (⟨*low tide*⟩); say so in the notes [derived].
- **Capitalization:** English titles in headline style; titles in other languages in sentence case, capitalizing what the language capitalizes (German nouns), and never converted to headline style (§13.100).
- **Translated titles** (§13.101): if readers need an English translation of a title, add it after the original in square brackets, roman, sentence case: ⟨*Kystens stillhet* [The silence of the coast]⟩. If only the translation is given, name the language: ⟨[in Norwegian]⟩. In a German-language paper, the bracketed translation is German (⟨*Kystens stillhet* [Die Stille der Küste]⟩) [derived]. A published translation is cited as a translation (section 4), not with brackets.
- **Other scripts:** titles and names in non-Latin scripts (Cyrillic, Greek, Arabic, Japanese, Chinese, etc.) are normally transliterated, usually with a bracketed translation of the title; name the system and use it consistently (CMOS uses the Library of Congress romanization, ALA-LC; Japanese in Hepburn with macrons; Chinese in pinyin). In German-language papers, follow the system the discipline uses (e.g., scientific transliteration in Slavic studies: ⟨Jurij⟩ instead of ALA-LC ⟨Iurii⟩). Alphabetize by the transliterated form. Keep East Asian names in their original order (below). **Korean:** Revised Romanization or McCune-Reischauer are both used; name the system and keep it (§11.95–11.96). **Chinese, Japanese and Korean characters** may follow the romanized title or name, mainly in bibliographies (§11.99). Well-known names and official Latin-script titles keep their familiar form rather than a strict transliteration (a film or game released with its own Latin-script title, a person with an established English spelling) [derived].
- In notes ⟨ed.⟩/⟨eds.⟩/⟨trans.⟩, in the bibliography ⟨Edited by⟩/⟨Translated by⟩. Editor in author position: ⟨Okafor, Ruth, ed.⟩

### Names and "et al." (18th ed., §13.23)

| Persons | Note, short note, in text | Bibliography, reference list |
|---|---|---|
| 1 | Lindqvist | Lindqvist, Marta. |
| 2 | Lindqvist and Ehrenberg | Lindqvist, Marta, and Jonas Ehrenberg. |
| 3+ | Moriyama et al. | list all up to 6 persons |
| 7+ | Moriyama et al. | first three, then ⟨et al.⟩: ⟨Moriyama, Aiko, Teodor Halvorsen, Ruth Okafor, et al.⟩ |

Confirmed in §13.23 and §13.107 (18th ed.): et al. in notes and text from **3** persons; in the bibliography all names up to 6, from 7 the first three + et al. Without a bibliography, the first full note lists up to 6 names as in the bibliography. (CMOS 17: et al. only from 4; bibliography lists all up to 10, from 11 the first seven + et al.)

Names as on the title page (but see “Earlier names” below); initials with periods and spaces (⟨R. T. Okafor⟩, §8.4, §13.76); do not supply given names the person does not use. Omit titles and degrees (for nobility and offices see the special cases below). Spell out repeated authors in the bibliography (no 3-em dash). Do not invert East Asian names given in their original order. Corporate authors are possible (⟨Northfield University.⟩), also when the organization is the publisher as well (§13.86). The et al. thresholds apply to editors and translators in the same way (§13.78): ⟨edited by Ruth Okafor, Ines Marr, Lou DeMarco, et al.⟩

**Special cases of names** (§13.78–13.86):
- **Same family name:** if two or more persons with the same family name are credited together, repeat the family name for each, even if the source prints it once: ⟨Marta Lindqvist and Jonas Lindqvist⟩ / ⟨Lindqvist, Marta, and Jonas Lindqvist.⟩ (§13.79).
- **Jr., Sr., III:** no comma in normal order (⟨Samuel Pike Jr.⟩, ⟨Teodor Halvorsen III⟩); inverted with a comma: ⟨Pike, Samuel, Jr.⟩ (§15.49).
- **No author** (§13.81): begin with the title; an initial article is ignored when alphabetizing. **Author-date** (§13.125): the reference list entry begins with the title, followed by the year; the text citation uses the title, shortened to at most its first four words (without an initial article) and always keeping the first word: ⟨*A Keeper’s Almanac*. 1844. Boston.⟩ / ⟨(*Keeper’s Almanac* 1844, 12)⟩. Do not write ⟨Anonymous⟩ unless the work is explicitly signed that way (then cite it so) or several anonymous works are grouped. An author who is known or guessed but not named on the title page goes in brackets: ⟨[Samuel Pike?], *A Keeper’s Almanac* (Boston, 1844).⟩
- **Pseudonyms** (§13.82–13.83): a widely used pseudonym is treated like a real name. Otherwise ⟨[pseud.]⟩ may follow the name (⟨Harbor Ghost [pseud.]⟩), or the real name follows in brackets (⟨Harbor Ghost [Lou DeMarco]⟩); if the real name is better known, use it and add the pseudonym in brackets if needed (⟨Pike, Samuel [Old Keeper, pseud.]⟩). In text citations and short notes ⟨pseud.⟩ is usually omitted. Keep the person's own spelling, including a name written entirely in lowercase. A pseudonym that is not a personal name (a phrase, a greeting, a word such as ⟨Harbor Ghost⟩) is **not inverted**; a pseudonym with a title is inverted under the name and keeps the title after it, as library catalogs do (⟨Puffin, Dr.⟩), because the title is part of the pseudonym [derived].
- **Earlier names** (§13.84): a person who published under different forms of their name is normally listed under the name on each work, with a cross-reference if needed. A person who no longer wants to be known by an earlier name (e.g., a deadname): CMOS calls this a matter of editorial discretion and suggests citing under the **current name only**, regardless of the name on the work; this skill does so and does not add the earlier name.
- **Corporate author with an abbreviation, author-date** (§14.104, §13.127): if the text cites the organization by its abbreviation, the reference list begins with the abbreviation and gives the full name in parentheses: ⟨NPA (Northfield Port Authority). 2026. *Annual Harbor Report 2025*. …⟩ / ⟨(NPA 2026)⟩; alphabetize under the abbreviation. In notes-bibliography, spell the name out.
- **Research collaborations and consortia** (e.g., a physics or astronomy collaboration named on the paper instead of, or before, individual authors): treat the collaboration as a corporate author, with the name as printed (⟨Northfield Tide Gauge Collaboration⟩); if persons are also listed, follow the byline order and the et al. rules [derived from §13.86].
- **Fictional characters as authors** (§13.82, derived): a book “written” by a character is treated like a pseudonym: the character's name as on the title page, the real author in brackets if known (⟨Captain Fogg [Lou DeMarco]⟩); if the real author is better known, list under the real author.
- **Known by a given name only** (§13.85): rulers, saints and persons known by a single name are listed under that name; titles such as “Saint” or “King” and place identifiers (“of Greystone”) are dropped unless needed to distinguish two persons (⟨Ellerios.⟩, ⟨Margrethe IV.⟩). Medieval and Renaissance names with a place or family element are often listed under the given name too; follow a biographical dictionary rather than the particle rule below [derived].
- **Nobility** (§15.46): princes and princesses are listed under the given name (⟨Edmund, Prince of Greystone⟩); dukes, earls and other peers under the title, with the family name in parentheses (⟨Greystone, 4th Earl of (Henry Ashcombe)⟩); ⟨Lord⟩, ⟨Lady⟩, ⟨Sir⟩ and ⟨Dame⟩ are usually omitted. A peer who published mainly under the family name before the title came may be listed there, with a cross-reference; follow a biographical dictionary. In German names, former titles of nobility have been part of the family name since 1919 and are kept, after the given name when inverted (⟨Falkenau, Marie Gräfin von⟩), as German library catalogs do [derived].
- **Persons known by an office** (§15.45): a pope is listed under the papal name (⟨Anselm III⟩, not the birth name); other holders of an office known by its title (e.g., a Dalai Lama) under the form a national library catalog uses, with the ordinal; say so in the notes [derived].

**Names with particles** (de, d’, de la, von, van, ten; §8.5, §8.8–8.12, §15.79): spelling and alphabetization vary widely; follow the person's own preference (if known) and a biographical dictionary (Merriam-Webster). Typical patterns (invented names), inverted: particle after the given name (⟨Brink, Hanna van den⟩ · ⟨Falkenau, Otto von⟩ · ⟨Tessier, Claire de⟩); a capitalized article stays in front (⟨La Salle, Yvonne de⟩ · ⟨Du Pré, Lucien⟩); anglicized names keep the particle in front (⟨Van Dyke, Ellen⟩ · ⟨DeMarco, Lou⟩); some persons use a lowercase particle in front (⟨de Ruiter, Fenna⟩). Real persons vary between reference works; check each one. A lowercase particle stays lowercase at the beginning of a bibliography entry but is capitalized at the beginning of a sentence or note (§8.4). For persons not in first position (not inverted), the name stays as is (⟨Hanna van den Brink⟩). If unsure, follow the person's own spelling and say so in the notes. Alphabetize by the first element of the inverted name.

**Surname used alone** (short notes, text citations, running text; §8.5, §8.8–8.12), unless the person's own usage differs. In general a particle is usually kept (§8.5); the following languages differ:
- French and Spanish ⟨de⟩ and German and Portuguese particles are usually dropped: ⟨Tessier⟩, ⟨Falkenau⟩. Kept: French ⟨d’⟩ (⟨Claire d’Aubry⟩ → ⟨d’Aubry⟩); ⟨du⟩, which is then capitalized (⟨Lucien du Pré⟩ → ⟨Du Pré⟩); ⟨La⟩ after ⟨de⟩ (⟨Yvonne de La Salle⟩ → ⟨La Salle⟩); ⟨Le⟩; and names that are conventionally kept with the particle (often monosyllabic French surnames).
- Dutch particles are kept and capitalized: ⟨Van den Brink⟩, ⟨Van Dyke⟩. Belgian (Flemish) names write the particle with a capital and keep it in front when inverted, alphabetized under V: ⟨Van Daele, Pieter⟩ (unlike Dutch ⟨Brink, Hanna van den⟩) [derived; Belgian practice].
- Italian particles are usually kept and capitalized (⟨Da Ponte⟩ type); older aristocratic names often drop them.
- The short form must match the name under which the bibliography entry is alphabetized or, for Dutch names, its particle form; do not write ⟨de Tessier⟩ in a short note when the entry reads ⟨Tessier, Claire de⟩.

**Compound surnames** (Spanish double surnames, hyphenated names, two-part surnames as in Italian or French usage): invert the whole surname, ⟨Ruiz Ortega, Luis⟩ · ⟨Brandt-Ender, Lena⟩ · ⟨Marchetti Della Torre, Paola⟩ (§15.80, §15.92), and keep every element in the short form (⟨Brandt-Ender⟩; §8.7). Spanish double surnames may be shortened to the first in running text if the person does so; using both is never wrong (§8.12). Do not mistake the first part of a compound surname for a middle name. For a lesser-known person whose usage cannot be determined and whose name is not hyphenated, CMOS uses only the last element (with any particle) (§8.7); say so in the notes.

**Portuguese and Brazilian names are different** (§15.91): they are listed under the **last** element, not the first: ⟨Ferreira, Ana Lúcia Duarte⟩ · ⟨Castro, Paulo Mendes de⟩ (normal order ⟨Ana Lúcia Duarte Ferreira⟩, short form ⟨Ferreira⟩). ⟨Filho⟩, ⟨Neto⟩, ⟨Sobrinho⟩ and ⟨Júnior⟩ always stay with the last family name: ⟨Duarte Neto, Paulo⟩ · ⟨Mendes Filho, Caio⟩ (not ⟨Neto, Paulo Duarte⟩ and not ⟨Duarte, Paulo, Neto⟩). A person with an established different form (check Merriam-Webster or a national library catalog) keeps it; say so in the notes.

**Name order in other traditions** (§15.84–15.94; the index rules are the basis for alphabetizing bibliographies too):
- **Chinese, Japanese, Korean:** family name first, not inverted, no comma (⟨Wang Lihua⟩); persons who use Western order are inverted (⟨Kim, Daniel⟩) (§15.85, §15.89–15.90).
- **Burmese:** no family name; not inverted, alphabetized under the first element; terms of respect (⟨U⟩, ⟨Daw⟩) are omitted or follow the name (⟨Hla Myint, U⟩) (§15.84).
- **Hungarian:** family name first in Hungarian; in English-language contexts usually given in Western order, so in a bibliography **inverted with a comma** (⟨Szalay, Margit⟩), even if the source prints ⟨Szalay Margit⟩ (§15.86).
- **Indonesian:** usage varies. Persons with a single name are listed under it; others are often not inverted; names with a Muslim name or a title are listed under the last element. Follow how the person is referred to (§15.88).
- **Malay:** most Malay names have no family name; ⟨bin⟩ or ⟨binti⟩ (“son of”, “daughter of”) joins the given name to the father's name. Not inverted, listed under the given name, short form the given name (⟨Rahman bin Yusof⟩ → ⟨Rahman⟩); do not apply the Indonesian rule for Muslim names [derived; library practice].
- **Tibetan (and Bhutanese):** no family name; not inverted, listed under the first element, short form the full name (⟨Tenzin Dorje⟩) [derived; library practice].
- **Thai:** persons are known by their given name, which comes first; often alphabetized under it, not inverted (§15.93). Practice varies; say so in the notes.
- **Vietnamese:** family name first; persons are referred to by the **last part of the given name**, so they are listed under that part: ⟨Lan, Tran Thi⟩ for ⟨Tran Thi Lan⟩, short form ⟨Lan⟩ (§15.94). Many Vietnamese authors writing in English use Western order; then invert as usual. Pen names are given as written and not inverted (⟨Hai Dang⟩) [derived].
- **Indian:** generally family name last, inverted as usual (§15.87).
- **Arabic** (§8.15, §15.83): ⟨Abu⟩, ⟨Abd⟩ and ⟨Ibn⟩ belong to the surname; they stay in the short form and determine alphabetical order (⟨Ibn Harun, Karim⟩, short form ⟨Ibn Harun⟩). ⟨al-⟩ or ⟨el-⟩ usually stays in the short form (⟨al-Masri⟩) but is placed after the name for alphabetizing, like French ⟨de⟩: ⟨Masri, Samir al-⟩. Some persons are better known without the prefix; follow a reliable reference work and the person's usage. Authors who write the prefix as a capitalized, hyphenated part of the surname (common for authors publishing in English or French) keep it in front, like a hyphenated name: ⟨Al-Hadi, Nour⟩, short form ⟨Al-Hadi⟩, alphabetized under A; check a library catalog [derived]. Classical and medieval Arabic authors are listed under the part of the name by which they are known, often in the full form without inversion (⟨Ibn Harun al-Basri⟩ under I); follow a reference work such as the *Encyclopaedia of Islam* or a library catalog and say so [derived].
- **Icelandic patronymics and Ethiopian names** (given name + father's name): not inverted, listed under the given name, as libraries do [derived; no CMOS paragraph]. In short notes and text citations use the **full name**, never the patronymic alone (⟨Sigrún Hallsdóttir⟩, not ⟨Hallsdóttir⟩) [derived]. **This applies only to patronymic names.** An Icelander with a family name is inverted as usual (⟨Hólmdal, Ari⟩), and so are Ethiopian or Eritrean authors who publish in Western order and are cataloged under the last element (common in the diaspora: ⟨Haile, Liya⟩). Check a national library catalog before deciding [derived].
- **Vietnamese Buddhist monastics:** ⟨Thich⟩ is the religious surname taken by monks and nuns, not part of a given name. Follow library catalogs: listed under the dharma name with ⟨Thich⟩ after the comma (⟨Quang Lam, Thich⟩); in notes and short notes the full form (⟨Thich Quang Lam⟩) [derived; Library of Congress practice].
- **Gikuyu and similar names with ⟨wa⟩ (“son of”, “daughter of”):** ⟨wa⟩ belongs to the name and is not a particle to move. Library catalogs list the whole name under the first element, not inverted (⟨Mwangi wa Kariuki⟩, short form ⟨Mwangi⟩); some English-language bibliographies list under the last element instead. Follow a national library catalog and the person's usage, and say so in the notes [derived; no CMOS paragraph].
- In all cases, follow the person's own usage and the form under which they publish; if unsure, keep the order of the source and say so in the notes.

### Citations in the text: several sources, see/cf., author named in the text

- **Several sources in one note** (§13.61, §13.37): separate them with semicolons, in the order of the text they support. The same author's next work follows without repeating the name: ⟨Lindqvist, *Lantern Years*, 230; *Salt and Credit*, 52.⟩ Full notes are combined the same way.
- **Several sources in one parenthesis** (§13.124): semicolons between authors; several works by the same author by year only, separated by commas (⟨(Lindqvist 2019, 2021; Okafor 2018)⟩); with page numbers, semicolons between all items (⟨(Lindqvist 2019, 214; 2021, 33; Okafor 2018, 9)⟩); ⟨see also⟩ follows the other references (⟨(Halvorsen 2018; see also Marr 2015; Ender 2020)⟩). The order is the author's choice (by relevance, alphabetical or chronological).
- **Author named in the running text** (§13.119): do not repeat the name in the parenthesis; the year follows the name directly, also in the possessive: ⟨Lindqvist (2019, 214–15) argues …⟩ · ⟨Lindqvist’s (2019) account …⟩ · ⟨As Lindqvist (2019, 214) puts it, “…”⟩. German: ⟨Lindqvist (2019, 214) zeigt …⟩. A comment inside the parenthesis follows a semicolon (⟨(Okafor 2018; tide tables are excluded here)⟩).
- **Same source again in a paragraph (author-date, §13.121):** after a full parenthetical reference, later references to other pages of the same source give only the page: ⟨(Lindqvist 2019, 47) … (56) … (101)⟩. The same page cited several times: one reference after the last mention.
- **et al. that would be ambiguous (author-date, §13.123):** if two works of the same year would both read ⟨Moriyama et al. 2023⟩ but have different coauthors (or a different order), give as many names as needed to tell them apart, then et al.: ⟨(Moriyama, Halvorsen, et al. 2023)⟩ / ⟨(Moriyama, Okafor, et al. 2023)⟩; alternatively add a short title in commas. Letters ⟨2023a⟩/⟨2023b⟩ are not used in this case (§13.114).
- **see, cf.** (§13.45): roman, not italic; ⟨see⟩ refers the reader to a source, ⟨cf.⟩ only means “compare”: ⟨See Lindqvist, *Lantern Years*, 49.⟩ · ⟨Others disagree; cf. Okafor, *Harbors and Hinterlands*, 101–3.⟩ Capitalized at the beginning of a note. German variant: ⟨Vgl.⟩ (common German practice, also for “see”; label it as such) and ⟨Siehe⟩.
- **Notes as locators** (§14.56): ⟨192n23⟩ (note 23 on page 192), ⟨201nn16–17⟩, ⟨45n⟩ for the only or an unnumbered note on the page; a space after a roman page number (⟨vii n3⟩). In author-date ⟨(Halvorsen 2019, 212n3)⟩. German variant: ⟨S. 192, Anm. 23⟩ is common practice.

### Online addresses, dates, place

- **DOI before online address before database.** Always give the DOI as a full link on the DOI resolver, never with the short ⟨doi⟩ prefix. In the examples, ⟨[full DOI]⟩ and ⟨[online address]⟩ stand for the real address; output the actual one. No short online addresses. Without a DOI, prefer another persistent identifier offered by the repository (a URN or handle, written as the resolver's full link) over the repository's ordinary page address. For database access without a stable online address, name the database (⟨Project MUSE⟩, ⟨JSTOR⟩).
- **Access date** (⟨accessed October 14, 2026⟩ / ⟨Accessed October 14, 2026.⟩) only for online sources **without** a publication or modification date, and then before the online address. Modification date: ⟨last modified March 3, 2025⟩; if the page uses its own wording for the date, follow it (⟨updated February 2025⟩, ⟨effective June 1, 2026⟩, ⟨last updated …⟩; §14.104, §14.131). Some publishers and universities require access dates for all online sources; follow them if the user says so (§13.15).
- **Place of publication** is omitted (18th ed., §13.22, §14.30). **Books published before 1900** (§14.31): give the place and year instead of the publisher, with a comma: ⟨(Boston, 1868)⟩ / ⟨Boston, 1868.⟩. Only if the publisher is given as well for some reason: ⟨(Boston: Pell & Sons, 1868)⟩. If the institution requires the place (common in German universities), use ⟨Place: Publisher⟩; first city only, in English form (⟨Munich⟩, ⟨Cologne⟩) except in the German variant.
- **Publisher names** (§14.33–14.35): shorten the name as printed on the title or copyright page. Omit an initial *The* and corporate endings such as *Inc.*, *Ltd.*, *LLC*, *S.A.*, *Co.*, *& Co.*, *Publishing Co.* (also when *Company* is spelled out), and likewise *GmbH*, *mbH*, *AG*: ⟨Harrow & Lane⟩, not ⟨Harrow & Lane Publishing Company, LLC⟩; ⟨Verlag am Deich⟩, not ⟨Verlag am Deich GmbH⟩. A given name or initials before the family name may stay, as may *Sons* or *Brothers* (⟨Pell & Sons⟩); *Books* stays (⟨Brightwater Books⟩). *Press* may go only where the name stays clear; it always stays with a university press (⟨Northfield University Press⟩). Keep *and* or *&* as on the title page (§14.34). Non-English publisher names are not translated. Use the name at the date of publication, not a later name. **Capitalization** follows the source: a publisher that writes its name in lowercase keeps it (⟨deichverlag⟩); a name printed in full capitals is set in title case (⟨HARROW & LANE⟩ → ⟨Harrow & Lane⟩), unless it is an abbreviation (§14.35). The rule for lowercase product names (§8.155) does not apply to publishers. **Parent companies** (§14.37): if the title or copyright page names a parent company besides the publisher or imprint (“a division of …”, “an imprint of …”, “a brand of …”), cite the imprint only, usually the first-listed name: ⟨Brightwater Books⟩, not ⟨Brightwater Books / Harrow & Lane Group⟩. Both names with a slash only for special academic imprints and consortia (§14.38, section 4).
- Journals: give the issue number whenever there is one, even with continuous pagination; month or season can usually be omitted (§13.26, §14.70). For journals with numbered volumes but **no issue numbers** (e.g., *Journal of Machine Learning Research*), give volume and year only, optionally the month: ⟨*Harbor Studies* 15 (June 2021): 62⟩ (§14.70). Do not insert an ⟨[issue?]⟩ placeholder in that case. In the 17th edition required if available: ⟨24, no. 3 (Fall 2020): 201–19⟩.
- **Author-date journal:** issue in parentheses, ⟨*Journal of Coastal Histories* 24 (3): 201–19.⟩ If a month is given, it replaces the issue: ⟨*Coastal Review* 9 (March): 44–58.⟩ (§13.110, §14.70). Notes-bibliography keeps ⟨24, no. 3 (2020): 201–19⟩.
- **Do not repeat the year in the reference list** with day-specific dates (18th ed., §14.87): ⟨*Northfield Courier*, August 2.⟩ The 17th edition repeated the year (⟨August 2, 2024⟩).
- **Chapter page ranges** are no longer needed in the bibliography or reference list (§13.25, §13.109). No page numbers at all for books and chapters in the reference list (§13.106).
- Undated: ⟨n.d.⟩, in text ⟨(Northfield University Library, n.d.)⟩. Approximate: ⟨ca. 1900⟩. A guessed date in brackets with a question mark, ⟨Boston, [1844?]⟩ or ⟨Boston, n.d., ca. 1844⟩; in author-date ⟨Pike, Samuel. [1844?].⟩ / ⟨(Pike [1844?])⟩ (§14.44). Several undated or forthcoming works by the same author: ⟨n.d.-a⟩, ⟨n.d.-b⟩, ⟨forthcoming-a⟩ (§13.114). Supplied information in ⟨[square brackets]⟩.
- Date format: ⟨March 7, 2024⟩ (no "7th"). For archival material with many specific dates, day-month-year (⟨4 May 1871⟩) is acceptable (§14.122), then consistently; month names may be abbreviated there if done consistently.

## 4. Books

All examples in this skill are invented (persons, works, publishers, DOIs and online addresses); they show the patterns, not real sources.

Book, 1 person

- N: Marta Lindqvist, *The Lantern Years: A Coastal Childhood* (Harrow & Lane, 2019), 214–15.
- SN: Lindqvist, *Lantern Years*, 230.
- B: Lindqvist, Marta. *The Lantern Years: A Coastal Childhood*. Harrow & Lane, 2019.
- RL: Lindqvist, Marta. 2019. *The Lantern Years: A Coastal Childhood*. Harrow & Lane.
- T: (Lindqvist 2019, 214–15)

Book, 2 persons

- N: Marta Lindqvist and Jonas Ehrenberg, *Salt and Credit: Merchants of the Northern Coast* (Northfield University Press, 2021), 48.
- SN: Lindqvist and Ehrenberg, *Salt and Credit*, 52.
- B: Lindqvist, Marta, and Jonas Ehrenberg. *Salt and Credit: Merchants of the Northern Coast*. Northfield University Press, 2021.
- T: (Lindqvist and Ehrenberg 2021, 48)

Edited volume

- N: Ruth Okafor, ed., *Harbors and Hinterlands: Essays in Maritime History* (Northfield University Press, 2018), 91.
- SN: Okafor, *Harbors and Hinterlands*, 95.   (no ⟨ed.⟩ in the short form, §13.35)
- B: Okafor, Ruth, ed. *Harbors and Hinterlands: Essays in Maritime History*. Northfield University Press, 2018.
- RL: Okafor, Ruth, ed. 2018. *Harbors and Hinterlands: Essays in Maritime History*. Northfield University Press.
- T: (Okafor 2018, 91)

Chapter in an edited volume

- N: Teodor Halvorsen, “Fog Signals and Their Keepers,” in *Harbors and Hinterlands: Essays in Maritime History*, ed. Ruth Okafor (Northfield University Press, 2018), 133–34.
- SN: Halvorsen, “Fog Signals,” 140.
- B: Halvorsen, Teodor. “Fog Signals and Their Keepers.” In *Harbors and Hinterlands: Essays in Maritime History*, edited by Ruth Okafor. Northfield University Press, 2018.
- RL: Halvorsen, Teodor. 2018. “Fog Signals and Their Keepers.” In *Harbors and Hinterlands: Essays in Maritime History*, edited by Ruth Okafor. Northfield University Press.
- T: (Halvorsen 2018, 133–34)

(Note: the page cited. Chapter page range no longer needed in the bibliography, §13.25; no pages in the reference list, §13.109. 17th ed.: ⟨edited by Ruth Okafor, 127–58.⟩)

Several chapters from the same edited volume (§14.10): in notes, give the book in full at first mention, then shortened, also inside the note of a second chapter; in the bibliography, list the book and point each chapter to its editor with a short form. **Author-date (new in the 18th ed.):** list only the volume as a whole; name the chapters in the text and cite the volume.

- N: Ines Marr, “Harbor Bells,” in Okafor, *Harbors and Hinterlands*, 201.
- B: Marr, Ines. “Harbor Bells.” In Okafor, *Harbors and Hinterlands*.
- B: Okafor, Ruth, ed. *Harbors and Hinterlands: Essays in Maritime History*. Northfield University Press, 2018.
- RL: Okafor, Ruth, ed. 2018. *Harbors and Hinterlands: Essays in Maritime History*. Northfield University Press.
- T: In her essay “Harbor Bells” (Okafor 2018), Ines Marr shows …

Chapter in a book by the same author (collected essays, a chapter of a monograph; §14.8): chapter title in quotation marks, ⟨in⟩, the book; **no** ⟨ed.⟩. The chapter number may be added when the chapter as a whole is meant. In the bibliography, either the chapter or the book may be listed.

- N: Teodor Halvorsen, “Fog Signals,” in *Lights of the North* (Harrow & Lane, 2019), 45.
- N: Teodor Halvorsen, “Fog Signals,” chap. 3 in *Lights of the North* (Harrow & Lane, 2019).
- SN: Halvorsen, “Fog Signals,” 47.
- B: Halvorsen, Teodor. “Fog Signals.” In *Lights of the North*. Harrow & Lane, 2019.
- RL: Halvorsen, Teodor. 2019. *Lights of the North*. Harrow & Lane.   (in author-date, usually the book)

**A work of book length inside a collection** (a novel, play or long poem in a collected or omnibus edition; §14.11): it may keep the italics it would have if published alone, instead of quotation marks; this skill does so. With an editor of the collection, ⟨ed.⟩ follows the collection title as for chapters.

- N: Ines Marr, *Winter Crossing*, in *Collected Novels* (Harrow & Lane, 2015), 45.
- SN: Marr, *Winter Crossing*, 47.
- B: Marr, Ines. *Winter Crossing*. In *Collected Novels*. Harrow & Lane, 2015.
- T: (Halvorsen 2019, 45)

Translation

- N: Aiko Moriyama, *The Quiet Ledger*, trans. Paul Ender (Harrow & Lane, 2020), 77.
- B: Moriyama, Aiko. *The Quiet Ledger*. Translated by Paul Ender. Harrow & Lane, 2020.

Translator and editor (§14.6): the same person once, with both roles in the order of the title page; different persons each with their role, also in that order. Phrases such as “Edited with an Introduction and Notes by” become ⟨Edited by⟩.

- N: Aiko Moriyama, *The Quiet Ledger*, trans. and ed. Ruth Okafor (Harrow & Lane, 2020), 77.
- B: Moriyama, Aiko. *The Quiet Ledger*. Translated and edited by Ruth Okafor. Harrow & Lane, 2020.
- N: Clara Ehrenberg and Friedrich Ahlers, *Letters across the Strait*, ed. Ines Marr, trans. Paul Ender (Harrow & Lane, 2014), 12.

(German variant: ⟨übers. und hg. von Ruth Okafor⟩ / ⟨Übersetzt und herausgegeben von Ruth Okafor.⟩)

Other contributors on the title page (§14.7): name them if they matter to the reader, after the title, with the wording of the title page. Ghostwritten books: ⟨with⟩; also ⟨as told to⟩, ⟨in collaboration with⟩, ⟨with contributions by⟩, ⟨with a foreword by⟩.

- B: Pike, Samuel. *Forty Years at the Lamp: A Keeper’s Life*. With Lou DeMarco. Brightwater Books, 2013.
- B: Reyes, Tomas. *Pier 9: A Dockworker’s Memoir*. As told to Ines Marr. Harrow & Lane, 2021.
- N: Samuel Pike, *Forty Years at the Lamp: A Keeper’s Life*, with Lou DeMarco (Brightwater Books, 2013), 88.

Ebook (format, database or online address at the end; without fixed pages: chap./doc.; §14.58–14.60). Reflowable formats are named (⟨Kindle⟩, ⟨Apple Books⟩, ⟨EPUB⟩); a PDF with the pagination of the print edition need not be mentioned.

- N: Ines Marr, *Winter Crossing* (Brightwater Books, 2015), chap. 4, Kindle.
- N: Jonas Ehrenberg, *Counting the Catch* (Northfield University Press, 2017), 63, ProQuest Ebook Central.
- B: Marr, Ines. *Winter Crossing*. Brightwater Books, 2015. Kindle.
- T: (Marr 2015, chap. 4)

Audiobook (§14.58: narrator after the title; time stamp instead of page in the note; total duration in the bibliography)

- N: Ines Marr, *Winter Crossing*, narrated by Lou DeMarco (Brightwater Audio, 2016), at 3 hr., 14 min.
- B: Marr, Ines. *Winter Crossing*. Narrated by Lou DeMarco. Brightwater Audio, 2016. 9 hr., 52 min.
- RL: Marr, Ines. 2016. *Winter Crossing*. Narrated by Lou DeMarco. Brightwater Audio. 9 hr., 52 min.   [derived]
- T: (Marr 2016, at 3 hr., 14 min.)   [derived]

(Author as narrator: ⟨Narrated by the author.⟩ Name the service at the end if useful, like an ebook format.)

**Multivolume works** (§14.19–14.22):

- Whole work: number of volumes after the title (and after the editor, if any); several years as a range
- B: Okafor, Ruth, ed. *The Harbor Papers*. 4 vols. Northfield University Press, 2010–16.

One volume, all volumes same year and title: volume number with a colon before the page, no space

- N: Teodor Halvorsen, *Lights of the North* (Harrow & Lane, 2019), 2:143.
- SN: Halvorsen, *Lights of the North*, 2:150.
- B: Halvorsen, Teodor. *Lights of the North*. 2 vols. Harrow & Lane, 2019.
- T: (Halvorsen 2019, 2:143)

One volume with its own title or year

- N: *The Harbor Papers*, ed. Ruth Okafor, vol. 3, *Storms and Salvage, 1850–1870* (Northfield University Press, 2014), 77.
- B: Okafor, Ruth, ed. *The Harbor Papers*. Vol. 3, *Storms and Salvage, 1850–1870*. Northfield University Press, 2014.
- RL: Okafor, Ruth, ed. 2014. *Storms and Salvage, 1850–1870*. Vol. 3 of *The Harbor Papers*. Northfield University Press, 2010–16.

German variant: ⟨2 Bde.⟩, ⟨Bd. 3⟩; in the note ⟨2:143⟩ stays.

**Introduction, foreword, afterword by someone other than the author** (§14.12): the generic term in lowercase (capitalized after a period) before the book title, the book's author after the title with ⟨by⟩. If the writer of the introduction is also the editor or translator, repeat the full name for each role.

- N: Ruth Okafor, introduction to *The Keeper’s Daughter*, by Samuel Pike, ed. Ruth Okafor (Harrow & Lane, 2012), xiv.
- B: Okafor, Ruth. Introduction to *The Keeper’s Daughter*, by Samuel Pike. Edited by Ruth Okafor. Harrow & Lane, 2012.
- N: Paul Ender, foreword to *Salt and Credit*, by Marta Lindqvist and Jonas Ehrenberg (Northfield University Press, 2021), ix.

**Letter in a published collection** (§14.13): sender and recipient, date (place if relevant), then the collection like a book. Words like ⟨letter⟩ are usually unnecessary; other kinds (⟨memorandum⟩, ⟨report⟩) are named. In the bibliography, list the collection; a single letter only under the writer's name. In author-date, cite the collection by its year; the date of the letter goes in the running text.

- N: Clara Ehrenberg to Friedrich Ahlers, May 4, 1871, in *Letters from the Northern Coast, 1860–1890*, ed. Ines Marr (Harrow & Lane, 2009), 112.
- SN: Ehrenberg to Ahlers, June 2, 1871, 118.
- B: Marr, Ines, ed. *Letters from the Northern Coast, 1860–1890*. Harrow & Lane, 2009.
- RL: Marr, Ines, ed. 2009. *Letters from the Northern Coast, 1860–1890*. Harrow & Lane.
- T: In her letter of May 4, 1871 (Marr 2009, 112), Ehrenberg wrote …

(If all letters are by one writer, the writer is the author: ⟨Ehrenberg, Clara. *Collected Letters*. Edited by …⟩)

**Exhibition catalog** (§14.134): like a book or edited volume, with ⟨exh. cat.⟩ after the title in the note; in the bibliography ⟨Exhibition catalog.⟩ at the end (details of the exhibition may be added). German variant: ⟨Ausst.-Kat.⟩ An essay in a catalog is cited like a chapter. A visitor brochure is treated the same way.

- N: Ilse Marquardt, “Painting the Fog,” in *Harbor at Dusk: Northern Painters, 1900–1940*, exh. cat., ed. Ruth Okafor (Northfield Museum of Art, 2022), 41.
- B: Okafor, Ruth, ed. *Harbor at Dusk: Northern Painters, 1900–1940*. Northfield Museum of Art, 2022. Exhibition catalog.

Other cases: multivolume works (above). **Self-published** (§14.36): ⟨Published by the author⟩ in the bibliography, ⟨pub. by author⟩ in a note (⟨(pub. by author, 2021)⟩); the platform (e.g., Amazon) and any place are omitted; before 1900 the place and year, optionally ⟨Printed by the author.⟩ at the end.

**Two publishers** — two different cases:
- **Copublication** (§14.39): two independent publishers, often in different countries. One is enough (the one more relevant to the readers); if both are on the title page, both may be given, separated by a **semicolon**: ⟨(Harrow & Lane; Verlag am Deich, 2020)⟩. Different years: give both.
- **Joint or special imprint** (§14.38): a special academic imprint or a publishing consortium or shared label together with its university or member publisher (e.g., a university-paperback label with its member publisher, a university press's division): give both names, in the form of the title page (shortened as in section 3, “Publisher names”), usually with a **slash and spaces**: ⟨(Brightwater Books / Northfield University Press, 2020)⟩. A label's series number is a series title (below) and may be omitted.

**Edition vs. reprint (important for German books):**
- ⟨2nd ed.⟩, ⟨rev. ed.⟩ only for a **genuinely new edition** (§1.28: substantial change, typically at least 20 percent new or revised material). Phrases like "Revised and Enlarged" are dropped: *Second Edition, Revised and Enlarged* → ⟨2nd ed.⟩; *Revised Edition* without a number → ⟨rev. ed.⟩ (§14.15). Placed after the title: ⟨*Title*, 2nd ed. (Publisher, Year)⟩ / ⟨*Title*. 2nd ed. Publisher, Year.⟩
- Mere reprints (impressions, printings) are not noted (§1.28, §1.30). In German, "3. Auflage" is often just a reprint: if the copyright page says "unveränderte Auflage", "Nachdruck" or only gives an impression number without mention of revision, give **no** ⟨ed.⟩; "2., überarbeitete Auflage" / "erweiterte Auflage" → ⟨2nd ed.⟩ (German variant: ⟨2., überarb. Aufl.⟩). If unclear, ask or say so in the notes.
- If the copyright page shows several years (first publication, special edition, new printing), give the year of the edition used; printing years are ignored.
- **Reprint or reissue by another publisher or as a paperback** (§14.16): normally cite only the edition used. Original publication details may be added if relevant; with page numbers, always name the edition cited unless the pagination is the same.

- N: Ines Marr, *Winter Crossing* (Pell & Sons, 1961; repr., Brightwater Books, 2004), 118–19.
- B: Marr, Ines. *Winter Crossing*. Pell & Sons, 1961. Reprint, Brightwater Books, 2004.
- B: Marr, Ines. *Winter Crossing*. Brightwater Books, 2004. Originally published in 1961 by Pell & Sons.
- RL: Marr, Ines. (1961) 2004. *Winter Crossing*. Pell & Sons. Reprint, Brightwater Books.
- T: (Marr [1961] 2004, 118–19)

- **Special or licensed edition** with its own publisher or pagination: give that publisher and year; the original optionally as above.

**Compilers** (§14.6): ⟨comp.⟩ / ⟨compiled by⟩ like ⟨ed.⟩ (never ⟨comps.⟩ after the title); in author position ⟨Okafor, Ruth, comp.⟩ A translator named as a group or collective is cited like a corporate author: ⟨trans. Northfield Translation Collective⟩ [derived].

**Comics and graphic novels** [derived]: the writer in author position; artists and others after the title with their roles as on the title page (⟨illustrated by⟩ or ⟨art by⟩, ⟨colors by⟩, ⟨lettered by⟩), or in author position with the role if the work is cited for the art (⟨Marr, Ines, artist⟩). An issue of a comic series: series title italic, ⟨no.⟩ and the cover date, like a magazine issue: ⟨Paul Ender (writer) and Ines Marr (artist), “The Drowned Bell,” *Harbor Tales*, no. 12 (Brightwater Comics, May 2021)⟩. A comic strip in a newspaper: strip title italic, artist, newspaper and date: ⟨Lou DeMarco, *Gull & Buoy*, *Northfield Courier*, June 2, 2024.⟩ A crossword: ⟨Ines Marr, “Low Tide” (crossword puzzle), *Northfield Courier*, June 2, 2024.⟩

**Pamphlets, reports and brochures** (§14.117) are cited like books, with whatever author and publisher details identify them: ⟨Northfield Port Authority, *Annual Harbor Report 2025* (Northfield Port Authority, 2026)⟩.

**Zines and works without page numbers** [derived; §14.59 for unpaginated electronic works]: cite like a book or periodical issue with the details available (⟨self-published⟩ or the distributor, ⟨[ca. 1994]⟩ for an inferred date); without page numbers use a section, a heading or a supplied count in brackets (⟨[6]⟩, the sixth unnumbered page) and say so in the notes.

**Facsimile editions** (§14.16): cite the facsimile you used and name the original: ⟨Samuel Pike, *A Keeper’s Almanac* (Boston, 1844; facsimile ed., Harrow & Lane, 2011), 12.⟩ / ⟨Pike, Samuel. *A Keeper’s Almanac*. Boston, 1844. Facsimile edition, Harrow & Lane, 2011.⟩

**Columns instead of pages** (older reference works, some editions and parliamentary records) [derived]: ⟨col.⟩ / ⟨cols.⟩ before the number (⟨cols. 412–14⟩); German variant ⟨Sp. 412–414⟩.

**Lines** (§14.55): write ⟨line⟩ / ⟨lines⟩ (⟨lines 12–16⟩), never ⟨l.⟩ / ⟨ll.⟩, which look like the numerals 1 and 11; once it is clear that lines are meant, the word may be omitted.

**Roman volume numbers in the source** [derived]: give volume numbers of books and journals in Arabic numerals (⟨vol. 4⟩, ⟨*Harbor Studies* 14⟩), even if the source prints ⟨IV⟩ or ⟨XIV⟩; roman page numbers of front matter stay roman (⟨xiv⟩).

**Dates in another calendar** (Hijri, Hebrew, Japanese era, French Republican; derived): give the year as printed and the Gregorian year in brackets: ⟨1352 [1933]⟩, or the double form used in the field (⟨1352/1933⟩); keep the form consistent. Sort and cite in author-date by the Gregorian year unless the field does otherwise.

**Older and very long titles** (§13.99): keep the original spelling and capitalization of the words (capitalization may be adjusted to headline style for English titles); a very long title may be shortened in the bibliography and notes, with omissions marked by ⟨[. . .]⟩ inside the title: ⟨Pike, Samuel. *A True Account of the Great Storm upon the Northern Coast [. . .]*. Boston, 1789.⟩

**Series titles** (§14.25; optional, may be omitted especially in notes; roman, title case, no quotation marks or parentheses, after the title; number directly after it without a comma unless ⟨vol.⟩/⟨no.⟩ is used; non-English series titles in sentence case of their language):

- N: Ruth Okafor, *Ports of Refuge: Shelter and Trade, 1700–1850*, Northfield Studies in Maritime History 12 (Northfield University Press, 2022), 55.
- B: Okafor, Ruth. *Ports of Refuge: Shelter and Trade, 1700–1850*. Northfield Studies in Maritime History 12. Northfield University Press, 2022.
- N: Lena Brandt, *Hafenstädte im Wandel: Eine Sozialgeschichte*, Studien zur Küstengeschichte (Verlag am Deich, 2016), 31.

## 5. Articles and periodicals

- Journal article: *Journal* Volume, no. Issue (Year): pages
- N: Jonas Ehrenberg, “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s,” *Journal of Coastal Histories* 24, no. 3 (2020): 207.
- SN: Ehrenberg, “Salt Money,” 211–12.
- B: Ehrenberg, Jonas. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” *Journal of Coastal Histories* 24, no. 3 (2020): 201–19.
- RL: Ehrenberg, Jonas. 2020. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” *Journal of Coastal Histories* 24 (3): 201–19.
- T: (Ehrenberg 2020, 207)

(Issue in parentheses in the reference list, confirmed in §13.110; notes and bibliography with ⟨no.⟩.)

With DOI, 3 persons

- N: Aiko Moriyama et al., “Tidal Records as Economic Evidence,” *Review of Maritime Economics* 41, no. 2 (2023): 88–89, [full DOI].
- SN: Moriyama et al., “Tidal Records,” 95.
- B: Moriyama, Aiko, Teodor Halvorsen, and Ruth Okafor. “Tidal Records as Economic Evidence.” *Review of Maritime Economics* 41, no. 2 (2023): 85–110. [full DOI].
- T: (Moriyama et al. 2023, 88–89)

Article number instead of pages (e-locator, §14.71): in the note, the page cited (of the PDF, which starts at 1) precedes the article number; the bibliography and reference list give only the article number, no page range

- N: Ruth Okafor et al., “Fog Frequency and Shipping Losses,” *Coastal Science Letters* 17, no. 2 (2022): 4–5, e2022417, [full DOI].
- B: Okafor, Ruth, Ines Marr, and Lou DeMarco. “Fog Frequency and Shipping Losses.” *Coastal Science Letters* 17, no. 2 (2022): e2022417. [full DOI].
- RL: Okafor, Ruth, Ines Marr, and Lou DeMarco. 2022. “Fog Frequency and Shipping Losses.” *Coastal Science Letters* 17 (2): e2022417. [full DOI].

Supplementary materials of an article [derived]: cite them as part of the article, with ⟨supplementary materials⟩ and their own locator (often ⟨S12⟩) after the article's pages: ⟨Ruth Okafor et al., “Fog Frequency and Shipping Losses,” *Coastal Science Letters* 17, no. 2 (2022): e2022417, supplementary materials, S12, [full DOI].⟩ A dataset deposited separately with its own DOI is cited as a dataset (section 6b).

(Without pages or a PDF, another locator such as a section heading may be used in the note: ⟨under “Methods”⟩. Do not insert a ⟨[pages?]⟩ placeholder for such articles.)

Journal numbered by issue only (no volume): comma and ⟨no.⟩ before the number; a month or season helps (§14.70)

- N: Lena Brandt, “The City as Archive,” *Harbor Quarterly*, no. 213 (Spring 2023): 51.
- B: Brandt, Lena. “The City as Archive.” *Harbor Quarterly*, no. 213 (Spring 2023): 45–60.
- RL: Brandt, Lena. 2023. “The City as Archive.” *Harbor Quarterly*, no. 213 (Spring): 45–60.
- RL without month or season: a comma instead of the colon, ⟨*Harbor Quarterly*, no. 213, 45–60.⟩ (§14.70)

(German variant: ⟨*Hafenhefte*, Nr. 213 (2023): 45–60⟩; do not treat the issue number as a volume.)

Page directly after the volume (§14.74): when nothing stands between volume and page (journal without issue or date in parentheses, reference list, shortened form), there is **no space** after the colon: ⟨*Harbor Studies* 15:62⟩ / RL: ⟨Okafor, Ruth. 2021. “Tidal Credit.” *Harbor Studies* 15:615–42.⟩ With parenthetical information in between, a space follows: ⟨15 (2021): 615–42⟩.

Special issue (§14.77): the issue title in quotation marks, its editors, ⟨special issue⟩, then the journal as usual

- N: Ines Marr, “Fog Bells in Port Towns,” in “Sounds of the Harbor,” ed. Paul Ender and Lena Brandt, special issue, *Journal of Coastal Histories* 26, no. 4 (2022): 412, [full DOI].
- B: Ender, Paul, and Lena Brandt, eds. “Sounds of the Harbor.” Special issue, *Journal of Coastal Histories* 26, no. 4 (2022).

Supplement (§14.78): numbered separately; may have its own title and editor

- B: Halvorsen, Teodor. “Lamp Oil Markets.” In “Coastal Trade,” ed. Ruth Okafor. Supplement, *Review of Maritime Economics* 40, no. S1 (2022): S31–S48. [full DOI].

Articles in installments (§14.79): cite a single part with ⟨pt. 1⟩, or all parts in one entry

- N: Paul Ender, “Ferries of the Northern Coast,” pt. 1, *Coastal Monthly* 12, no. 3 (1978): 40.
- B: Ender, Paul. “Ferries of the Northern Coast.” Pts. 1 and 2. *Coastal Monthly* 12, no. 3 (1978): 38–52; 12, no. 4 (1978): 61–70.

(A novel serialized in a magazine: same pattern, or the date range of the installments.)

New series (§14.83): ⟨n.s.⟩ (new series), ⟨2nd ser.⟩, etc., before the volume

- N: Samuel Pike, “On Harbor Lights,” *Proceedings of the Northfield Society*, 2nd ser., vol. 10 (January 1896): 414.

(German variant: ⟨N.F.⟩ / ⟨Neue Folge⟩, ⟨4. Folge⟩. Give the series whenever the volume number alone would be ambiguous.)

Ahead of print, forthcoming (§14.75): an article published online before its issue gets ⟨ahead of print⟩ and the posted date, volume and issue only if known; an accepted article not yet available gets ⟨forthcoming⟩ in place of the year. A paper not yet accepted is an unpublished manuscript (section 6a); one on a preprint server is a preprint (below).

- N: Ines Marr, “Harbor Towns and the Politics of Flooding,” *Journal of Coastal Histories*, ahead of print, April 5, 2026, [full DOI].
- RL: Marr, Ines. 2026. “Harbor Towns and the Politics of Flooding.” *Journal of Coastal Histories*, ahead of print, April 5. [full DOI].
- T: (Marr 2026)
- N: Teodor Halvorsen, “Lamp Oil and Ledger Books,” *Review of Maritime Economics* 44 (forthcoming).
- B: Halvorsen, Teodor. “Lamp Oil and Ledger Books.” *Review of Maritime Economics* 44 (forthcoming).
- RL: Halvorsen, Teodor. Forthcoming. “Lamp Oil and Ledger Books.” *Review of Maritime Economics* 44.
- T: (Halvorsen, forthcoming)

(Accepted with a DOI but not yet edited: ⟨*Journal*, accepted January 6, 2026, forthcoming, [full DOI].⟩ Update the citation when the final version appears.)

Retracted articles [derived; follow the journal's notice]: cite the article as published and add ⟨retracted⟩ with the date of the retraction notice, or cite the retraction notice itself if that is what you refer to: ⟨N: Lou DeMarco, “Fog and Shipping Losses Revisited,” *Coastal Science Letters* 15, no. 1 (2020): 4, [full DOI], retracted March 2, 2022.⟩ / ⟨N: “Retraction Notice: Fog and Shipping Losses Revisited,” *Coastal Science Letters* 17, no. 2 (2022): e2022101, [full DOI].⟩ Never cite a retracted article as valid evidence without saying so in the text.

Published peer review reports (open peer review) [derived]: the reviewer (or ⟨Anonymous reviewer⟩, ⟨Reviewer 2⟩), ⟨review of⟩ the article, the platform or journal, the date and the DOI of the report: ⟨Ruth Okafor, review of “Tidal Records as Economic Evidence,” by Aiko Moriyama et al., *Coastal Science Letters*, peer review report, May 4, 2023, [full DOI].⟩

Newspaper/magazine (full date; pages only in notes)

- N: Paul Ender, “The Last Ferry to Greystone Island,” *Coastal Monthly*, May 12, 2022, 36.
- N: Lena Brandt, “City Council Approves New Harbor Wall,” *Northfield Courier*, August 2, 2024, [online address].
- SN: Brandt, “Harbor Wall.”
- B: Brandt, Lena. “City Council Approves New Harbor Wall.” *Northfield Courier*, August 2, 2024. [online address].
- RL: Brandt, Lena. 2024. “City Council Approves New Harbor Wall.” *Northfield Courier*, August 2. [online address].
- T: (Brandt 2024)
- Print edition (§14.89): an edition (⟨Final Edition⟩) or section (⟨sec. A⟩, or its name, ⟨Opinion⟩) may be added; a page cited in a newspaper takes ⟨p.⟩ in this pattern, with a column if useful: ⟨N: Lena Brandt, “Harbor Wall Approved,” *Northfield Courier*, August 2, 2024, Final Edition, sec. A, p. 3.⟩ / ⟨B: Brandt, Lena. “Harbor Wall Approved.” *Northfield Courier*, August 2, 2024. Final Edition.⟩ (in the bibliography a **period** before the edition) / ⟨RL: Brandt, Lena. 2024. “Harbor Wall Approved.” *Northfield Courier*, August 2. Final Edition.⟩ / ⟨T: (Brandt 2024, p. 3)⟩. A section name such as ⟨Opinion⟩ may also stand before the newspaper title (⟨“…,” Opinion, *Northfield Courier*, …⟩). Most news articles need no page.
- Time stamp (§14.89): for a news article that is updated as a story unfolds, add the time as posted, with the time zone: ⟨*Northfield Courier*, January 21, 2026, 3:55 p.m. EST, [online address].⟩ Keep a copy of the version cited.
- **Initials or a short code instead of a byline** (common in German newspapers, e.g. ⟨hhb.⟩) [derived]: give them as printed in author position, not inverted, and say in the notes that the full name is not known; if the paper resolves the code (an editorial list), the full name may be added in brackets.
- **No author** (§14.89, §14.97): in a **note**, begin with the headline: ⟨“Ferry Fares to Rise in Spring,” *Northfield Courier*, March 6, 2026.⟩ In the **bibliography and reference list**, list it under the newspaper or magazine: ⟨*Northfield Courier*. “Ferry Fares to Rise in Spring.” March 6, 2026.⟩ / ⟨*Northfield Courier*. 2026. “Ferry Fares to Rise in Spring.” March 6.⟩; in text ⟨(*Northfield Courier* 2026)⟩. Typical for unsigned magazine articles as well.

Non-English newspapers: the city may be added in roman in parentheses if not part of the title, ⟨*Kystposten* (Bergen)⟩; an initial article in the title's language stays (§14.92). English-language papers with the same name in several countries may get the country or edition (⟨*Courier* (UK)⟩, ⟨*Courier* (UK edition)⟩; §14.91).

Letter to the editor, editorial (§14.93–14.94): described generically, usually without the headline: ⟨Lou DeMarco, letter to the editor, *Northfield Courier*, March 3, 2026.⟩ / ⟨“A Wall Worth Building,” editorial, *Northfield Courier*, August 3, 2024.⟩ Regular columns: column name roman, title case, no quotation marks.

Online reader comments: in the text or a note, cited to the article; the commenter's name as shown on the site: ⟨Harborwatcher (Greystone), August 3, 2024, comment on Lena Brandt, “City Council Approves New Harbor Wall,” *Northfield Courier*, August 2, 2024, [online address].⟩ Replies: ⟨reply to comment by Harborwatcher on Brandt, “Harbor Wall.”⟩

News services and press releases (§14.98): agency names roman (⟨Associated Press⟩); a press release (news release) gets the issuing body first, the title in quotation marks, ⟨news release⟩ (with its number, if any), date, online address.

- N: Associated Press, “Ferry Service to Greystone Resumes,” *Northfield Courier*, March 6, 2026.
- N: Northfield Port Authority, “Cargo Volume Rises for Third Year,” news release no. 14/2026, March 2, 2026, [online address].
- B: Northfield Port Authority. “Cargo Volume Rises for Third Year.” News release no. 14/2026, March 2, 2026. [online address].

(German variant: ⟨Pressemitteilung Nr. 14/2026⟩.)

Review

- N: Teodor Halvorsen, “A Ledger of Small Lives,” review of *The Quiet Ledger*, by Aiko Moriyama, *Coastal Monthly*, March 3, 2021.
- B: Halvorsen, Teodor. “A Ledger of Small Lives.” Review of *The Quiet Ledger*, by Aiko Moriyama. *Coastal Monthly*, March 3, 2021.

Interview (broadcast/podcast)

- N: Ruth Okafor, “What Lighthouses Tell Us about Trade,” interview by Ines Marr, *Harbor Hour*, Northfield Public Radio, June 9, 2023, audio, 41:10, [online address].
- B: Okafor, Ruth. “What Lighthouses Tell Us about Trade.” Interview by Ines Marr. *Harbor Hour*, Northfield Public Radio, June 9, 2023. Audio, 41:10. [online address].

Podcast episode (§14.168: like a television episode; host(s) first with ⟨host⟩, podcast title italic, the word ⟨podcast⟩, season and episode if numbered, episode title in quotation marks, producer or network, date)

- N: Ines Marr and Paul Ender, hosts, *Harbor Hour*, podcast, season 2, episode 5, “Fog and Freight,” Northfield Public Radio, April 4, 2025, [online address].
- SN: Marr and Ender, “Fog and Freight.”
- B: Marr, Ines, and Paul Ender, hosts. *Harbor Hour*. Podcast. Season 2, episode 5, “Fog and Freight.” Northfield Public Radio, April 4, 2025. [online address].   [derived]
- RL: Marr, Ines, and Paul Ender, hosts. 2025. *Harbor Hour*. Podcast. Season 2, episode 5, “Fog and Freight.” Northfield Public Radio, April 4. [online address].   [derived]
- T: (Marr and Ender 2025)

(A guest interviewed in the episode: use the interview pattern above.)

Blog post (blog italic like a periodical, followed by ⟨(blog)⟩ unless the name says so)

- N: Ines Marr, “Notes from a Rainy Archive,” *Footnote Diaries* (blog), November 18, 2025, [online address].
- B: Marr, Ines. “Notes from a Rainy Archive.” *Footnote Diaries* (blog), November 18, 2025. [online address].
- Blog of a larger publication (newspaper, university, institute; §14.105): add the publication after the blog: ⟨N: Ines Marr, “Notes from a Rainy Archive,” *Footnote Diaries* (blog), *Northfield Courier*, November 18, 2025, [online address].⟩

Dissertation (title in quotation marks; kind of thesis, institution and year in parentheses in the note, §14.113)

- N: Fenna de Ruiter, “Women Keepers of *The Silent Shore* Era” (PhD diss., Northfield University, 2014), 102–3.
- B: de Ruiter, Fenna. “Women Keepers of *The Silent Shore* Era.” PhD diss., Northfield University, 2014.

(Master's thesis: ⟨master’s thesis⟩, spelled out, §14.113; ⟨MA thesis⟩ only if the institution asks for it. From a commercial database: the database name with its document number in parentheses, ⟨ProQuest (28490261)⟩. Year: the year of the version consulted; if the examination year and the year of the published online or print version differ, use the version you cite. If the dissertation later appeared as a book, cite the book.)

Working paper (§14.116: like a dissertation); preprint (§14.76: like a journal article, with ⟨preprint⟩ and the server in place of the journal issue)

- N: Aiko Moriyama et al., “Tidal Records as Economic Evidence,” Working Paper No. 2024-07 (Northfield Institute for Coastal Economics, March 2024), 12.
- B: Moriyama, Aiko, Teodor Halvorsen, and Ruth Okafor. “Tidal Records as Economic Evidence.” Working Paper No. 2024-07. Northfield Institute for Coastal Economics, March 2024.
- N: Aiko Moriyama et al., “Tidal Records as Economic Evidence,” preprint, Coastal Science Archive, May 2, 2025, [full DOI].
- B: Moriyama, Aiko, Teodor Halvorsen, and Ruth Okafor. “Tidal Records as Economic Evidence.” Preprint, Coastal Science Archive, May 2, 2025. [full DOI].

(Prefer the peer-reviewed version if one exists. If the server numbers versions, the version used may be added after the server: ⟨version 2⟩. A paper not posted on a preprint server is an unpublished manuscript, section 6a.)

## 6. Web, video, social media, personal communication

Online page with modification date / without date

- N: “Visitor Information,” Harbor Light Museum, last modified March 3, 2025, [online address].
- N: “Opening Hours,” Northfield University Library, accessed October 14, 2026, [online address].
- N: “Privacy Notice,” Help Center, Harbor Light Museum, last modified June 1, 2026, [online address].
- SN: Harbor Light Museum, “Visitor Information.” / “Opening Hours.”
- B: Harbor Light Museum. “Visitor Information.” Last modified March 3, 2025. [online address].
- B: Harbor Light Museum. “Privacy Notice.” Help Center. Last modified June 1, 2026. [online address].
- B: Northfield University Library. “Opening Hours.” Accessed October 14, 2026. [online address].
- RL: Northfield University Library. n.d. “Opening Hours.” Accessed October 14, 2026. [online address].
- T: (Harbor Light Museum 2025) / (Northfield University Library, n.d.)
- No author: site owner in author position. Site name after the page title, owner after the site name if different.
- **Archived copies and vanished pages** (§14.104): a page that no longer exists or has changed: say so in the note, ⟨(site discontinued)⟩ at the end. If a public archived copy exists (Wayback Machine, Perma), cite it: ⟨“Visitor Information,” Harbor Light Museum, archived March 3, 2025, at [archive address].⟩ If the archive address does not contain the original address, give both: ⟨…, [original address], archived March 3, 2025, at [archive address].⟩

Online video / talk (§14.167): speaker or creator first, not the channel; the channel follows as ⟨posted [date] by [channel]⟩ (channel names roman); duration as ⟨12 min., 40 sec.⟩; a moderator or interviewer follows the title (⟨moderated by …⟩, ⟨interview by …⟩); without a named speaker, start with the title.

- N: Teodor Halvorsen, “How a Fresnel Lens Works,” moderated by Ines Marr, lecture, Harbor Light Museum, January 15, 2024, posted February 2, 2024, by Harbor Light Museum, YouTube, 12 min., 40 sec., [online address].
- N: “Keepers of the Northern Light,” interview by Lou DeMarco, March 3, 2023, posted March 10, 2023, by Northfield Talks, YouTube, 31 min., 2 sec., [online address].
- N: Ruth Okafor, “Ports as Archives,” Northfield Talks, Northfield, ME, May 2023, 17 min., 5 sec., [online address].
- B: Okafor, Ruth. “Ports as Archives.” Northfield Talks, Northfield, ME, May 2023. 17 min., 5 sec. [online address].
- RL: Okafor, Ruth. 2023. “Ports as Archives.” Northfield Talks, Northfield, ME, May. 17 min., 5 sec. [online address].   [derived]
- Comment on a video: ⟨Lou DeMarco, comment on “How a Fresnel Lens Works,” February 2024.⟩

If the uploader is the only identifiable creator, the channel may stand in author position. Copies posted without ties to the rights holder: cite with caution, prefer a better version.

Social media (§14.106): post text as title, **up to 280 characters including spaces**, original spelling, capitalization and **emojis retained**; then platform, date, online address. On federated networks (Mastodon, Bluesky with its own domain) the handle includes the server or domain as shown (⟨@inesmarr@[server]⟩). Posts on Twitter from before the 2023 rebranding stay "Twitter"; "(now X)" may be added. A period at the end of the post text is dropped before the comma of a note (⟨“… Funding is ready,”⟩) [derived]. Usually cited in text or notes only; no bibliography entry unless needed.

- N: Harbor Light Museum (@harborlightmuseum), “🌊 Our restored 1898 lens is lit again tonight—first time in 60 years! 💡 Come see it before the season ends,” Twitter (now X), September 30, 2022, [online address].
- N: Northfield Courier (@northfieldcourier), “Council votes yes on the harbor wall,” Facebook, August 2, 2024, [online address].
- N: Lena Brandt (@lenabrandt), “twelve photos from the harbor wall vote,” series of twelve Instagram photos, August 2, 2024, [online address].
- SN: Brandt, “twelve photos.”
- Text only: The museum announced that its lens was “lit again tonight” (@harborlightmuseum, September 30, 2022, 7:45 p.m. EDT).
- RL: Harbor Light Museum (@harborlightmuseum). 2022. “🌊 Our restored 1898 lens is lit again tonight—first time in 60 years! 💡 Come see it before the season ends.” Twitter (now X), September 30. [online address].
- T: (Harbor Light Museum 2022)
- Reply/comment: Paul Ender (@pender), “is that the same lens that was in the old Greystone tower?,” reply to Harbor Light Museum, September 30, 2022, [online address].

Comment in author-date: Paul Ender asked whether it was “the same lens” (September 30, 2022, reply to Harbor Light Museum 2022).

- Deleted post: add ⟨(post deleted)⟩ at the end. Advise the user to keep a copy, ideally in a public archive (Wayback Machine or a Perma archive; §13.17, §14.104).

Private accounts and direct messages: personal communication (below).

Chats and closed platforms [derived from §14.106–14.107, §14.111]: a message in a **public** server or channel (Discord, Telegram, Slack community) like a forum post, with server and channel: ⟨Harborwatcher, message in #lighthouses, Coastal History Discord server, March 4, 2025.⟩ A message in a closed or invite-only group is a personal communication. An article on a platform without stable public addresses (e.g., a WeChat official account) like a blog post, with the account as the blog and the platform: ⟨Lena Brandt, “Ferries in Winter,” Northfield Harbor Notes (WeChat official account), January 9, 2026.⟩ Keep a copy.

Customer reviews on retail or review platforms [derived]: the reviewer's name as shown, ⟨review of⟩ the product, the platform, the date: ⟨Harborwatcher, review of *Lights of the North*, by Teodor Halvorsen, [platform], March 3, 2025, [online address].⟩ Usually text or note only.

Forums and mailing lists (§14.107): ⟨Ines Marr, reply to “Best way to cite a ship’s logbook?,” Historians’ Forum, March 4, 2025, [online address].⟩

Social media profile or account as a whole [derived from §14.103–14.104; no CMOS example]: description instead of a title, access date (profiles have no publication date), online address; usually text or note only, no bibliography entry.

- N: Harbor Light Museum (@harborlightmuseum), Instagram profile, accessed December 1, 2026, [online address].
- T: in running text: the museum’s Instagram account (@harborlightmuseum) …

Recommend an archived copy, since profiles change constantly.

Personal communication (email, conversation, direct message, private account; §14.111): note/text only

- N: Ruth Okafor, email message to author, February 11, 2026.
- N: Instagram direct message to author, March 2, 2026.
- T: (Paul Ender, text message to author, June 5, 2026) / (Paul Ender, pers. comm.)

Never give a private person's email address or the like (only with their permission). Avoid et al. in such citations.

Interview conducted by the author, unpublished (§14.108–14.109): interviewee, brief identification if useful, ⟨in discussion with the author⟩ or ⟨interview by the author⟩, place if relevant, date; say where a transcript or recording can be found. Usually note/text only. Short form: ⟨Okafor, discussion.⟩ / ⟨Okafor, interview.⟩

- N: Ruth Okafor (archivist), in discussion with the author, Northfield, May 14, 2026. Transcript available on request.
- N: Interview with an archivist, Northfield, May 14, 2026.
- Anonymized interviews: cite in a neutral form as in the second note and explain the absence of names once in the text or a note (e.g., “All interviews were conducted in confidentiality; names are withheld by mutual agreement.”).

Indigenous Elders and Knowledge Keepers (§14.136–14.137): published works about Indigenous peoples are cited by their source type. Knowledge shared directly by an Elder or Knowledge Keeper is **not** reduced to a personal communication: give the name (and Traditional Name, if applicable), nation or community, treaty territory (if applicable), where they live (if applicable), the topic or teaching, the kind of exchange and the date. This form may go in the bibliography or reference list. Confirm the form, and whether the teaching may be published, with the person; some prefer to be listed by their Traditional Name only.

- N: Marie Running Water (Traditional Name [if applicable]), Northfield Nation, Treaty 9 territory, lives in Greystone, teachings on spring medicine gathering, interview, June 3, 2026.
- B: Running Water, Marie (Traditional Name [if applicable]). Northfield Nation. Treaty 9 territory. Greystone. Teachings on spring medicine gathering. Interview, June 3, 2026.
- RL: Running Water, Marie (Traditional Name [if applicable]). 2026. Northfield Nation. Treaty 9 territory. Greystone. Teachings on spring medicine gathering. Interview, June 3.
- T: (Running Water 2026)

(Names, nation and treaty number invented. The template follows the one CMOS adapts from an article by an Indigenous librarian; check the form your field or community uses.)

## 6a. Other source types (place of publication removed for the 18th ed.)

Secondary citation ("quoted in"; avoid if possible; name both sources)

- N: Clara Ehrenberg, “On Keeping a Light,” *Coastal Monthly* 3 (April 1889): 12, quoted in Fenna de Ruiter, *Women at the Lamp* (Harrow & Lane, 2016), 45.
- RL: de Ruiter, Fenna. 2016. *Women at the Lamp*. Harrow & Lane.
- T: name the original in the text: In Clara Ehrenberg’s essay “On Keeping a Light” (quoted in de Ruiter 2016, 45) …

Encyclopedia/dictionary (well-known works in notes only; §14.130–14.131). CMOS 18 no longer recommends ⟨s.v.⟩: in print, ⟨under⟩ may be added; online, the entry title in quotation marks suffices. Time stamp for frequently updated resources. Online encyclopedias and dictionaries are italic like their printed counterparts (e.g., *Britannica*, *Merriam-Webster Dictionary*); Wikipedia stays roman. **Author-date:** well-known reference works get no reference list entry either; cite them in the text, or in a note if the paper uses notes alongside author-date (§13.128): ⟨(Wikipedia, “Fresnel lens,” last modified May 14, 2026)⟩ · ⟨(*Coastal Dictionary Online*, “breakwater,” accessed January 20, 2026)⟩ [derived].

- N: *Northfield Encyclopedia of the Sea*, 3rd ed. (1992), under “lighthouse.”
- N: Wikipedia, “Fresnel lens,” last modified May 14, 2026, 08:17 (UTC), [online address].
- N: *Coastal Dictionary Online*, “breakwater,” accessed January 20, 2026, [online address].

(17th edition: ⟨s.v.⟩; use only on request.)

- Wikipedia time stamps: the page footer may show local time (the German-language Wikipedia, for example, shows Central European time). Take the time in UTC from the revision history, or name the time zone shown. The most reliable option is the permanent online address of the revision cited (with its revision number).

Online reference works with dated revisions (e.g., an encyclopedia that shows “first published … / substantive revision …”): give the latest revision date as ⟨last modified⟩; if the work offers citable archived editions, prefer the archived edition’s address.

Less well-known reference works: cite like books with full publication details; they may go in the bibliography. Signed article: like a chapter in an edited volume, listed under the author.

Lecture, conference paper, poster (title in quotation marks; CMOS 18 no longer puts the details of the presentation in parentheses, §14.115)

- N: Aiko Moriyama, “Salt Trade and Coastal Credit, 1780–1820,” lecture, Northfield University, Northfield, ME, May 6, 2024.
- N: Ines Marr, “Keepers’ Logs as Weather Data,” paper presented at the 9th Northfield Conference on Coastal Data, Portland, ME, October 10, 2025.
- B: Halvorsen, Teodor, Ines Marr, and Lou DeMarco. “Measuring Fog Frequency from Keepers’ Logs.” Poster presented at the 9th Northfield Conference on Coastal Data, Portland, ME, October 2025.

Published in proceedings: like a chapter; in a journal: like an article.

Lecture slides and course materials [derived]: like a lecture, with the course and the platform; usually note or text only: ⟨Aiko Moriyama, “Credit and Coastal Trade,” lecture slides, Maritime Economics (course), Northfield University, November 4, 2026, Moodle.⟩ Material only available to course participants is not retrievable for readers; ask whether the institution wants it cited at all.

Statistics portals and aggregators (e.g., Statista) [derived]: cite the **original source** named by the portal (agency, survey, report) and add the portal as the place where it was found: ⟨Northfield Port Authority, “Container Throughput 2015–2025,” in Statista, accessed March 2, 2026, [online address].⟩ If the portal itself compiled or estimated the figures, cite the portal as author.

(17th edition: ⟨(lecture, Northfield University, …)⟩ in parentheses; use only on request.)

Unpublished manuscript (§14.114; title in quotation marks, no parentheses; usually no bibliography entry if it was only shared with the author)

- N: Paul Ender, “Ferries of the Northern Coast,” unpublished manuscript, May 5, 2026.

Film / DVD / TV episode

- N: “The Harbor Scene,” *The Silent Shore*, directed by Mira Kovač (1964; Lantern Home Video, 2003), DVD.
- B: Kovač, Mira, dir. *The Silent Shore*. 1964; Lantern Home Video, 2003. DVD.
- B: Ortega, Luis, dir. *Night Ferry*. Season 2, episode 4, “Fog Warning.” Aired October 9, 1998, on Channel Nine.

Streaming (§14.165): name the service, or give the online address, at the end; for films in another language, add the language and subtitles.

- N: *Kystens stillhet*, directed by Mira Kovač (Lantern Pictures, 1964), Brightstream.
- B: Kovač, Mira, dir. *Kystens stillhet*. Lantern Pictures, 1964. In Norwegian, with English subtitles. Brightstream.
- B: Ortega, Luis, dir. *Night Ferry*. Season 2, episode 4, “Fog Warning.” Aired October 9, 1998, on Channel Nine. [online address].

Sound recording (album in italics, track in quotation marks; label + number)

- N: Lena Brandt, vocalist, “Low Tide,” by Paul Ender, recorded June 2, 1961, track 3 on *Coastline*, Meridian MR 2041, 33⅓ rpm.
- B: Harbour Five. *Lantern Songs*. Meridian MCD 7710, 1994, compact disc. Originally released in 1979.
- Streaming: name the service (⟨Spotify⟩). Liner notes: ⟨Author, “Title,” liner notes for …⟩ Recordings may go in a separate discography.
- Works between a short piece and a large work (a concept piece, a single long track, an untitled work known by its duration): decide by §8.196 (length and whether it was issued as a stand-alone work), keep the title's own form (⟨“12′40″”⟩ or *12′40″*), and say in the notes which treatment you chose [derived].
- Single (§14.163): the song in quotation marks, the label, then ⟨released as a single⟩ with the date: ⟨Harbour Five, “Low Tide,” Meridian MR 118, released as a single on May 3, 1979.⟩
- Bonus material on DVD or Blu-ray (§14.165): the feature's title, the disc, the film: ⟨“Filming the Fog,” disc 2, *The Silent Shore*, directed by Mira Kovač (1964; Lantern Home Video, 2003), DVD.⟩
- Advertisements: as a video like other online videos (§14.167); in print, described in roman with the advertiser and the periodical, like an unsigned article [derived]: ⟨Brightwater Ferries, advertisement, *Coastal Monthly*, May 1978, 12.⟩

Musical scores (like books; unpublished like archival material)

- B: Halvorsen, Teodor. *Nocturnes for Piano*. Edited by Ines Marr. Rev. ed. Harrow & Lane, 1988.
- B: Halvorsen, Teodor. Symphony No. 2 in D Minor, op. 31. Edited by Ines Marr. Harrow & Lane, 1990.   (generic title: roman, §8.197)
- N: Teodor Halvorsen, Symphony No. 2 in D Minor, op. 31, Northfield Philharmonic, conducted by Mira Kovač, Meridian MCD 8120, 2004, compact disc.

Performance (not retrievable: text or note only, no bibliography entry)

- N: *The Lighthouse Keeper*, music and lyrics by Paul Ender, dir. Mira Kovač, Northfield Playhouse, Northfield, ME, March 12, 2025.

Patent (§14.158; under the inventors, description in roman sentence case, patent number, dates; the reference list repeats the year because several dates follow)

- B: Halvorsen, Teodor, and Ines Marr. Fog signal with rotating horn. US Patent [number], filed March 2, 2021, and issued August 9, 2022. [online address].
- RL: Halvorsen, Teodor, and Ines Marr. 2022. Fog signal with rotating horn. US Patent [number], filed March 2, 2021, and issued August 9, 2022. [online address].

Standard (§14.159; in notes by title in italics with its designation; in the bibliography under the issuing organization)

- N: *Marine Signal Lamps: Requirements and Testing*, NSB 4471:2019, Northfield Standards Board, approved June 3, 2019.
- B: Northfield Standards Board. *Marine Signal Lamps: Requirements and Testing*. NSB 4471:2019. NSB. Approved June 3, 2019.

(If the organization is also the publisher, its abbreviation may stand for the publisher, §14.159; a reaffirmation follows the approval: ⟨approved June 3, 2019; reaffirmed May 2, 2024⟩.)

### Sacred and classical texts (§14.138–14.146, §14.153–14.154)

- **Bible and other sacred texts:** cite in the text or a note, normally not in the bibliography. Book in roman, usually abbreviated, chapter and verse with a colon, never a page number; name the version (spelled out at first mention for general readers): ⟨Ps. 23:1–4 (New Revised Standard Version)⟩, later ⟨Ps. 23:1–4 (NRSV)⟩. In a German-language paper, use German book names and the version, but keep the colon: ⟨Ps 23:1–4 (Lutherbibel 2017)⟩ (German comma form ⟨Ps 23,1–4⟩ only if the institution requires it). Koran: roman, Arabic numerals with a colon (⟨Koran 2:255⟩); name the translation used. Collective titles (Vedas, Upanishads) roman; individual parts italic. Other sacred and revered works (Talmud, Mishnah, the canons of other traditions) follow the same pattern; name the version or translator (§14.141). Talmud: tractate in roman with folio and side (⟨b. Berakhot 2a⟩; ⟨b.⟩/⟨y.⟩ for the Babylonian/Jerusalem Talmud); the *SBL Handbook of Style* has the standard abbreviations (§14.138). The Guru Granth Sahib is cited by **Ang**, the page of the standard 1,430-page edition, which is a standard division like a verse number: ⟨Guru Granth Sahib, Ang 1⟩ [derived].
- **Church documents** [derived]: papal and conciliar documents by issuing pope or council, *title* in italics (usually the Latin opening words), document type, date and paragraph number, without page numbers: ⟨[Pope], *[Title]*, encyclical letter, [date], para. [number], [online address]⟩; a bibliography entry, if any, under the pope or council like a book. Canon law by canon: ⟨Code of Canon Law, c. [number]⟩ (German ⟨CIC can. [Nr.]⟩); the *Catechism* by paragraph number.
- **Greek and Latin classics:** cite in the text or a note by the standard divisions (book, chapter, section, line; Bekker and Stephanus numbers), not by page; Arabic numerals separated by periods without spaces; a comma between author and title, no punctuation between title and number: ⟨Ellerios, *Harbor Laws* 3.2.14–16⟩. Titles italic. Standard abbreviations (Oxford Classical Dictionary) may be used but not when ambiguous. Name the edition or translation used at first citation; page numbers only for a modern editor's or translator's material. A bibliography entry only for the modern edition or translation used.
- **Fragments** (§14.150): ⟨frag.⟩ plus the number and the editor of the collection, without a comma; editors' names may be abbreviated in later citations: ⟨Ellerios, frag. 12 Marr-Ender⟩, later ⟨frag. 12 M.-E.⟩ Several editions: ⟨frag. 133 Marr (frag. 127 Ender)⟩ or ⟨= 127 Ender⟩. (German classical studies commonly write the Presocratics as ⟨DK 22 B 12⟩; acceptable in a German-language paper, labeled as such.)
- **Inscriptions and papyri** (§14.149): collection abbreviation, Arabic numerals, a period between volume and inscription number: ⟨*CIL* 6.1234⟩ (not ⟨CIL VI 1234⟩); the same for *IG*. An edition number is a superscript numeral after the volume (⟨*IG* 2².3274⟩ for the second edition of volume 2, §14.148); do not drop it. **Papyri** are cited by the collection's document number, which runs through all volumes, without the volume (⟨POxy. 1485⟩, not ⟨POxy. 12.1485⟩). Explain the abbreviation at first use or in a list of abbreviations.
- **Medieval texts** (§14.152) follow the classical pattern. **Other standard editions with their own reference system** (e.g., Kant cited by the A/B pagination of the first two editions of the *Critique of Pure Reason* or by the Academy edition, ⟨AA 4:421⟩): cite by that system, name the edition used at first citation, and say in the notes which system is used [derived; no CMOS example]: ⟨[Author], *[Title]*, A 51/B 75⟩.
- **Classic English poems and plays:** cite by act, scene and line or by book, canto and stanza (⟨Samuel Pike, *The Keeper’s Daughter* 3.2.45–50⟩); name the edition at first citation or in the bibliography, always when pages are cited. Later citations may drop act/scene labels once the system is clear.

- N: Ellerios, *Harbor Laws* 3.2.14–16, trans. Ruth Okafor (Northfield University Press, 2019).
- SN: Ellerios, *Harbor Laws* 4.1.2.
- B: Ellerios. *Harbor Laws*. Translated by Ruth Okafor. Northfield University Press, 2019.
- T: (Ellerios, *Harbor Laws* 3.2.14–16)

(All names and works in these examples are invented.)

### Legal and public documents (§14.170–14.171)

For court decisions, constitutions, statutes and similar legal sources, CMOS recommends a legal citation guide (*The Bluebook* or the *ALWD Guide to Legal Citation*), even in works that are not legal. The skill does not reproduce those systems. Proceed as follows:
- English-language work, US or international law: follow Bluebook form if the user knows it; otherwise give court, case name or document number, date and official reporter, and say that the form should be checked against the legal guide the institution uses.
- German-language work: use the usual German legal citation (court, type and date of the decision, docket number, official reporter with volume, first page and cited page), e.g. ⟨BVerfG, Urteil vom [Datum], [Aktenzeichen], BVerfGE [Band], [erste Seite] ([zitierte Seite])⟩; statutes by section and abbreviation (⟨§ [Nr.] [Gesetz]⟩). Label this as common German practice, not a CMOS rule. Parliamentary papers: ⟨BT-Drs. 20/1234, S. 5⟩ (Bundestagsdrucksache, with the date if useful); EU law in a German-language paper: ⟨Verordnung (EU) [Nummer] … , ABl. L [Nummer] vom [Datum], S. [Seite]⟩; the European Court of Human Rights: ⟨EGMR, Urteil vom [Datum], Nr. [Beschwerdenummer], [Fallname] ./. [Staat]⟩.
- Statutes and court decisions usually get no bibliography entry.
- **Typeface (§14.172–14.173):** in legal-style citations, case names are **roman** in the full citation in a note (⟨[Party] v. [Party], [volume] U.S. [page] ([year])⟩); they are italic in running text and in shortened citations. Statutes, constitutions and parliamentary documents are roman. Do not italicize case names in a full note citation.
- English-language work, typical Bluebook patterns (check against the guide): statute ⟨[Name] Act of [year], Pub. L. No. [number], [volume] Stat. [page]⟩; constitution ⟨U.S. Const. amend. [number], § [section]⟩; congressional debate ⟨[volume] Cong. Rec. [page] (daily ed. [date]) (statement of Sen. [name])⟩ (§14.172); treaty ⟨[Title], [date], [volume] U.N.T.S. [page]⟩; EU law in an English-language paper ⟨[Regulation (EU) number] …, [year] O.J. ([series and number]) [page]⟩; British law follows OSCOLA (⟨HC Deb [date], vol. [x], col. [x]⟩).
- **More Bluebook patterns** (check against the guide): US Supreme Court ⟨[Party] v. [Party], [volume] U.S. [page] ([year])⟩, later ⟨*[Party]*, [volume] U.S. at [page]⟩ (§14.178); lower federal courts ⟨[volume] F.3d [page] ([court] [year])⟩ (§14.179); executive orders and proclamations ⟨Exec. Order No. [number], 3 C.F.R. [page] ([year])⟩ or ⟨Proclamation No. [number], [volume] Fed. Reg. [page] ([date])⟩ (§14.190); treaties with the treaty series and the date of signing (§14.191); congressional hearings ⟨*[Title]: Hearing Before the [Committee]*, [number] Cong. [page] ([year]) (statement of [name])⟩.
- **International courts** (§14.206: elements as for US cases, details from the Bluebook): International Court of Justice ⟨[Case name] ([Party] v. [Party]), Judgment, [year] I.C.J. [page], ¶ [para.] ([date])⟩; European Court of Human Rights in an English-language paper ⟨[Party] v. [State], App. No. [number], ¶ [para.] (Eur. Ct. H.R. [date])⟩; Court of Justice of the EU by case number and ECLI ⟨Case C-[number]/[yy], [Party] v. [Party], ECLI:EU:C:[year]:[number], ¶ [para.]⟩. Name the reporter or the court's database if used.
- **Transcripts of hearings and trials** [derived]: ⟨Transcript of Proceedings at [page], [case name], No. [docket] ([court] [date])⟩ in Bluebook style; an unpublished transcript in an archive is cited like archival material (section 7).
- **German authority decisions** (e.g., a reply under the freedom of information act, IFG) [derived, German practice]: like a letter from the authority: ⟨[Behörde], Bescheid vom [Datum], Az. [Aktenzeichen], an die Verfasserin⟩; if published online (e.g., on a request portal), add the online address and cite it like an online document.
- **Court filings, amicus briefs and trademarks** [derived; check against the Bluebook]: ⟨Brief for [Amicus] as Amicus Curiae Supporting [Party], [case name], No. [docket] ([court] [date])⟩; a registered trademark ⟨[MARK], Registration No. [number]⟩ with the office and the date of registration. In a German-language paper, filings by party, court, docket number and date.
- **Loose-leaf commentaries** (German legal practice, not CMOS): ⟨[Bearbeiter], in: [Hg.], *[Titel]*, Art. [x] Rn. [y] (Stand: [Lieferung, Monat Jahr])⟩; in an English-language paper name the supplement or release: ⟨[author], in *[title]*, ed. [editor], loose-leaf (release [no.], [month year]), art. [x], para. [y]⟩ [derived].
- Author-date: legal sources go in the running text or in supplementary notes, not in the reference list (§14.172).
- Authenticated official online versions may be cited like print; name a commercial legal database if used.

### Artworks and photographs (§14.133, §8.200)

Usually presented in the text. If a formal citation is needed (note, bibliography, or a separate section for images, §13.67): artist, *title in italics* or a description in roman, date of creation, medium, dimensions, location (museum, city), accession/object number if available, online address for works consulted online.

- N: Ilse Marquardt, *Harbor at Dusk*, 1927, oil on canvas, 61 × 80 cm, Northfield Museum of Art, Northfield, inv. no. 1958.44, [online address].
- N: Tomas Reyes, *Night Shift, Pier 9*, 1952, printed 1970, gelatin silver print, 28 × 35 cm, Harbor Light Museum, acc. no. 2001.17.
- N: Mira Kovač, *Tide Clock*, 2019, video, 11 min., 30 sec. loop, Northfield Museum of Art, inv. no. 2020.3, [online address].
- N: Tomas Reyes, *Ferry in Ice*, February 1956, photograph, *Coastal Monthly*, cover, March 1956.
- SN: Marquardt, *Harbor at Dusk*.
- B: Marquardt, Ilse. *Harbor at Dusk*. 1927. Oil on canvas, 61 × 80 cm. Northfield Museum of Art, Northfield.
- RL: Marquardt, Ilse. 1927. *Harbor at Dusk*. Oil on canvas, 61 × 80 cm. Northfield Museum of Art, Northfield.   [derived]
- T: (Marquardt 1927), or in running text: Marquardt’s *Harbor at Dusk* (1927, Northfield Museum of Art)

- A photograph in an archive with only a catalog caption: the caption is a **description**, roman, not converted to headline style; mark it as taken from the catalog with ⟨[ ]⟩ if useful. A well-known title is italicized but must belong to the exact item cited.
- Artwork reproduced as a numbered illustration in a book: cite the book with ⟨fig.⟩/⟨plate⟩ (§14.57). Wall text in a museum: credit the museum in the text or note.
- A **citation is not a caption or credit line**. If the user needs a caption or credit for an image placed in their own work (e.g., ⟨Courtesy of …⟩, license such as CC BY 4.0), say so and give a credit line separately (CMOS chapter 3).
- Artist names with particles: see section 3 (e.g., Vincent van Gogh; if unsure between ⟨Gogh, Vincent van⟩ and ⟨Van Gogh, Vincent⟩, follow Merriam-Webster and say so in the notes).
- AI-generated images: see section 8.
- **Objects that are not artworks** [derived; §14.133 covers only artworks]: **buildings, typefaces and other products** have roman names, without italics or quotation marks (⟨Greystone Lighthouse⟩, ⟨Harbor Sans⟩ typeface, designer and year). **Coins and stamps** are cited by a roman description with issuer, date and catalog number (⟨[Issuing authority], [value] stamp, [year], [catalog] no. [number]⟩); an object in a museum adds the collection and object number as for artworks. Nicknames of objects go in quotation marks or the text, not in title position.
- **Fashion collections and runway shows** [derived]: designer or label in author position, collection title in italics, season and year, then the show (place, date) or, for a single garment, the museum object like an artwork: ⟨Ines Marr, *Tidewater*, autumn/winter 2019 collection, runway show, Northfield, March 4, 2019⟩; a recorded show as an online video (section 6).
- **Games beyond the basic pattern** [derived; §8.192]: a rulebook is a book (italic title, publisher, year); an expansion has its own title (italic for video games, roman for board games) and the base game follows: ⟨*Lantern Isle: Northern Waters*, expansion for *Lantern Isle*⟩; collectible cards are described in roman like objects (card name in quotation marks, set, number).

## 6b. Software, apps and code repositories (§14.169, §8.155–8.156, §8.192, §14.157)

Software and apps are usually cited in the text or notes only. Give the **version number** (with the build number if given) and **release date**, and the platform or operating system if relevant. If a bibliography entry is included (e.g., a separate section for software or games, §13.67), list it under the **publisher or developer**. Program names roman; video game titles italic; board and card games roman (§8.192), cited under the designer if named, with a description (⟨board game⟩) [derived]: ⟨Lou DeMarco, Harbor Masters, board game (Brightwater Games, 2019).⟩

- N: Notabene Desktop for macOS, v. 4.2.1, build 4.2.1.1187, released April 22, 2025.
- N: *Lantern Isle*, v. 1.8.0, Brightwater Games, released July 7, 2025, iOS 16 or later.
- B: Brightwater Games. *Lantern Isle*. V. 1.8.0. Released July 7, 2025. iOS 16 or later.
- RL: Brightwater Games. 2025. *Lantern Isle*. V. 1.8.0. Released July 7. iOS 16 or later.   [derived]
- T: (Brightwater Games 2025)   [derived]

**Datasets** (§14.157): cite data the claim depends on so that readers can find it. Data that appear in an article or book: cite that publication. Data in an independent repository or database: give the creators, the title shown with the data (or ⟨Data from “[article title]”⟩), the word ⟨dataset⟩ if not clear otherwise, the version, the repository, the date and the DOI. Datasets with their own DOI get their own bibliography or reference list entry. In the reference list only the year follows the name; the full date stays at the end. Without a date: ⟨n.d.⟩ plus an access date; if the data cover particular years, use those instead of ⟨n.d.⟩

- N: Anna Keller and Jonas Weber, “Harbor Traffic Counts, 1950–2020,” version 1.2, Northfield Data Archive, March 3, 2025, [full DOI].
- B: Keller, Anna, and Jonas Weber. “Harbor Traffic Counts, 1950–2020.” Version 1.2. Northfield Data Archive, March 3, 2025. [full DOI].
- RL: Keller, Anna, and Jonas Weber. 2025. “Harbor Traffic Counts, 1950–2020.” Version 1.2. Northfield Data Archive, March 3. [full DOI].
- B: Moriyama, Aiko, and Teodor Halvorsen. Data from “Tidal Records as Economic Evidence.” Coastal Data Repository dataset, April 8, 2023. [full DOI].
- RL: Northfield Port Authority. n.d. “Daily Vessel Arrivals.” Northfield Open Data. Accessed November 2, 2026. [online address].
- T: (Keller and Weber 2025) / (Northfield Port Authority, n.d.)

Records in scientific databases without a personal author (§14.157): begin with ⟨Data for⟩ and a description, then the identifier, the database and the institution, an access date and the online address. The same pattern fits sequence databases, trial registries, sound archives and herbarium or specimen records [derived beyond the CMOS examples]:

- N: Data for *Laminaria borealis* specimen NSA 4471, accession no. [number], Northern Coast Sequence Archive, Northfield Institute of Marine Biology, accessed March 2, 2026, [online address].
- N: Data for trial [registry number], “Cold-Water Exposure and Shipboard Fatigue,” Northfield Clinical Trials Register, last updated January 9, 2026, [online address].

**Code repositories (GitHub, GitLab, Codeberg)** [derived from §14.169 and §14.157; CMOS has no repository example]:
- Treat the repository as software: name (roman), version (release tag), developer or maintainer (person, organization, or "the … developers" as the project names itself), release date, platform (⟨GitHub⟩), online address.
- If a specific state of the code matters, give the release tag or the **commit hash** (first 7 characters) and its date; for a single file, the path plus commit.
- **DOI before online address:** if the release is archived with a DOI (Zenodo, Software Heritage, figshare), give the DOI. Software and datasets with their own DOIs belong in the bibliography/reference list (§14.157).
- **Check ⟨CITATION.cff⟩** (or a "Cite this repository" box, a "Citation" section on the project page). If it names a ⟨preferred-citation⟩ (often a paper), give that citation too and say why.
- No release and no version: commit hash and date; otherwise access date.

- N: Tidekit, v. 2.3.0, Tidekit developers, released September 1, 2026, GitHub, [online address].
- N: Tidekit, commit [hash], [date], file [path to file], GitHub, [online address] to file].   [pattern]
- B: Tidekit Developers. Tidekit. V. 2.3.0. Released September 1, 2026. GitHub. [online address].
- RL: Tidekit Developers. 2026. Tidekit. V. 2.3.0. Released September 1. GitHub. [online address].
- T: (Tidekit Developers 2026)

Preferred citation from CITATION.cff:

- B: Moriyama, Aiko, Teodor Halvorsen, Ruth Okafor, et al. “Tidekit: Tools for Tidal Time Series.” *Harbor Studies* 15 (2021): 615–42. [full DOI].

**AI programs used as tools** (not quoting their output): cite as software and offer a disclosure sentence (§14.112), e.g.

- N: Claude Code, v. [version?], Anthropic, released [date?].
- Text: Interview transcripts were coded with the help of Claude Code (v. […], Anthropic); all codes were checked manually.

## 7. Primary sources and archival material (LOC + CMOS 18 §14.119–14.135, 14.163–14.167)

Record (LOC checklist): creator with role, title or description, format word (Photograph, Map, Letter, Sound recording, Film), date and place of creation, collection, repository, call number/box/folder, online address. Put details taken from the catalog record rather than the object itself in ⟨[ ]⟩.

Rules:
- **Note:** the specific item first, then box/folder/call number, collection, repository, place, online address if any.
- **Bibliography:** the **collection** (or creator/repository); the individual item only if it is the only one cited from that collection.
- Letters: descriptive title in roman, ⟨Sender to Recipient, date⟩. Diary: ⟨diary entry, date⟩. Private ownership: ⟨in author’s possession⟩ / ⟨private collection⟩.
- Real titles of photographs, artworks, maps known by a formal title, films, albums, books: italics (§8.200, §14.133, §14.135); songs and other parts: quotation marks. Descriptive titles and catalog captions roman.
- Folio and page in manuscripts: ⟨fol. 12r⟩, ⟨fols. 12v–14r⟩ (German variant ⟨Bl. 12r⟩); also for printed books with numbered leaves (§14.54). **Books printed before about 1800 without page numbers** are cited by signature, leaf and side, **without** ⟨sig.⟩: ⟨G6v⟩, ⟨G6r–7v⟩ (§14.53). Well-known repositories may be abbreviated if a list of abbreviations explains them (§14.205: ⟨TNA⟩ for The National Archives, Kew; German archives such as ⟨BArch⟩); follow the repository's own reference format (e.g., department code + series + piece: ⟨FO 371/1234⟩).
- Access date only if the object has no date (CMOS); do **not** adopt LOC peculiarities (access date in parentheses at the end, file formats like "RealMedia", "c." instead of "ca.").
- Artworks/museum objects: see section 6a (artist, *Title*, date, medium, dimensions, museum, place, object number, online address).
- Inaccessible unpublished manuscripts: no bibliography entry.
- **Microform** (microfilm, microfiche; §14.17): cite the work in its original form; the format follows the publication details, with fiche and frame if useful: ⟨Ruth Okafor, *Harbor Dues in the Northern Ports* (Northfield, 1871), microfiche, p. 67, 3C12⟩ / ⟨Halvorsen, Teodor. “Fog Signals and Shipping.” PhD diss., Northfield University, 1958. Microfilm.⟩
- **Declassified government documents** (§14.16): add ⟨now declassified and available at⟩ before the repository or online address.

Archival letter

- N: Clara Ehrenberg to Friedrich Ahlers, 4 May 1871, box 3, folder 12, Ehrenberg Family Papers, Northfield State Archives, Northfield.
- SN: Ehrenberg to Ahlers, 4 May 1871.
- B: Ehrenberg Family Papers, 1840–1912. Northfield State Archives, Northfield.

Letter in a digital collection

- N: Jonas Ahlers to Clara Ehrenberg, June 18, 1874, Ahlers Correspondence, Greystone Historical Society, Greystone, ME, [online address].
- SN: Ahlers to Ehrenberg, June 18, 1874.
- B: Ahlers Correspondence, 1860–1899. Greystone Historical Society, Greystone, ME.

Photograph with a catalog description

- N: Tomas Reyes, [three dockworkers loading crates onto a steamer, Pier 9], photograph, Northfield, ca. 1950, Reyes Harbor Photographs, Northfield State Archives, [online address].
- B: Reyes Harbor Photographs. Northfield State Archives, Northfield.

(The title is a cataloger's description, so roman in brackets, not quotation marks; a real photo title would be italic, §8.200.)

Map (§14.135: cartographer if known, *title* in italics or a description in roman, scale and size if known, publication details or location; undated online maps with an access or revision date)

- N: Samuel Pike, *Chart of the Northern Coast from Greystone Point to Cape Ellery* (Boston, 1842), map, Northfield State Archives, [online address].
- N: Satellite view of Greystone harbor, Google Maps, accessed May 5, 2026, [online address].

(A description such as ⟨Satellite view of …⟩ is roman, without quotation marks.)

Historical newspaper (digital collection): like a newspaper, database/online address at the end

- N: “Steamer Lost off Cape Ellery,” *Greystone Gazette*, November 14, 1889, Historic Coast Newspapers, Northfield State Archives, [online address].

Sound recording / field recording

- N: Lena Brandt, performer, “Harbor Waltz,” sound recording, Greystone, ME, August 1938, recorded by Mira Kovač, Northern Coast Folk Recordings, Northfield State Archives, [online address].

Oral history

- N: Lou DeMarco, oral history interview by Fenna de Ruiter, Northfield, ME, April 3, 2019, video, Harbor Voices Project, Harbor Light Museum, [online address].

Early film

- N: *Ice on the Ferry Landing*, photographed by Samuel Pike (Coastal Film Company, 1904), 35 mm film, Early Harbor Films, Northfield State Archives, [online address].

Charters and documents known through a calendar (regesta) [derived]: cite the original by repository and shelfmark if you used it, otherwise the edition or calendar with its number: ⟨Charter of Count Ellery for Greystone Abbey, 4 May 1271, Northfield State Archives, Urk. 112; calendared in *Regesta of the Northern Coast*, ed. Ruth Okafor (Harrow & Lane, 1998), no. 245.⟩ German variant: ⟨Urk.⟩, ⟨Reg.⟩, ⟨Nr.⟩.

Cuneiform tablets and similar objects [derived, like inscriptions §14.149]: museum siglum and number, the edition (copy or transliteration) and line numbers: ⟨NMA 4471, obv. 5–9, in Ruth Okafor, ed., *Tablets from Greystone* (Northfield University Press, 2004), no. 18⟩; explain sigla in a list of abbreviations.

Wills and private contracts (§14.118): usually mentioned in the text (⟨in his will dated June 5, 1886, Samuel Pike left …⟩); a formal note gives the dates and the repository:

- N: Samuel Pike, will dated June 5, 1886, proved July 2, 1889, no. 46, box 70, Greystone County Registry of Probate, Greystone, ME.

Government document (issuing body from the largest unit to the smallest)

- N: Northfield State Legislature, *Report of the Commission on Harbor Lights* (State Printing Office, 1911), 23.
- B: Northfield State Legislature. *Report of the Commission on Harbor Lights*. State Printing Office, 1911.

International organization (§14.206–14.207: CMOS follows *The Bluebook*, e.g., ⟨G.A. Res.⟩ / ⟨S.C. Res.⟩ with number, title and date; alternatively, as here, issuing body and organ, title, document symbol, date of the document and online address; the date of adoption may be added)   [pattern derived from §14.207]

- N: Northern Coast Council, General Assembly, *Resolution on Shared Lighthouse Services*, NCC/RES/12/4 (adopted May 2, 2019; issued June 1, 2019), para. 3.
- B: Northern Coast Council. General Assembly. *Resolution on Shared Lighthouse Services*. NCC/RES/12/4. June 1, 2019.

**Author-date for archival material** (§14.128): the reference list gives the **collection**, with no year and no ⟨n.d.⟩; dates of individual items go in the running text, and the parenthetical reference names the collection (with folder if needed).

- RL: Ehrenberg Family Papers. Northfield State Archives, Northfield.
- RL: Ahlers Correspondence. Greystone Historical Society, Greystone, ME.
- T: Clara Ehrenberg wrote to Friedrich Ahlers on May 4, 1871 (Ehrenberg Family Papers), asking …
- T: In an undated memo from the late 1870s (Ehrenberg Family Papers, folder 14), Ahlers noted that …

If only one item from the collection is mentioned in the text, the entry may begin with the writer's name, then ⟨n.d.⟩ if appropriate:

- RL: Ahlers, Friedrich. n.d. Memorandum on the Greystone light station. Ehrenberg Family Papers. Northfield State Archives, Northfield.
- T: (Ahlers, n.d.)

Alternatively, the collection may be cited in a note instead of the reference list; then no parenthetical reference is needed (§14.128, §13.128). Details taken from the catalog rather than the object go in ⟨[ ]⟩ (e.g., ⟨[clipping from *Greystone Gazette*, May 6, 1871]⟩).

## 8. AI-generated content (CMOS 18 §14.112 + BUP guidance)

This section is for **content** generated by AI (quoted or paraphrased text, images). For an AI program used only as a tool, see section 6b.

Rules (checked against the printed 18th edition, §14.112):
- **Disclose use (CMOS):** an author who relied on a chatbot or similar AI tool must make clear how the tool was used, in the text or in a preface or similar. When citing AI, offer to draft such a sentence or paragraph.
- **Cite specific content where it occurs**, quoted or paraphrased, in the text or in a note.
- **Usually no bibliography/reference list entry** (like personal communications §14.111 and social media posts §14.106). If one is included for any reason, list it under the **publisher or developer** (OpenAI, Anthropic, Google), not the tool, and only with a **publicly available online address** (§14.104). Without a public share page: no entry.
- The tool counts as the author of the content, though not in the traditional sense; the developer is the publisher. The online address points to a publicly archived copy of the conversation (§13.6, §13.17).
- Give: tool + **version number**, developer, **date the content was generated**, online address if any. The prompt may be added to the note if it is not in the text; several prompts (an extended conversation) may be summarized.
- **Edited or adapted output** must be acknowledged in the text or the note: ⟨edited for style and accuracy⟩; BUP alternatively marks changes as in quotations with ⟨[ ]⟩ and ⟨…⟩.
- AI is never an author in the bibliographic sense. For publications with Berlin Universities Publishing (BUP), the **disclosure** goes in the methods section or introduction: what (which parts), with what (tool, provider, model), when (date, version), how (prompt, parameters; long transcripts in an appendix). Spell checkers, reference managers, translation tools: a general statement is recommended.

- Text: The following list of lighthouse terms was generated on March 4, 2026, by Claude Sonnet 4.5.
- N: Text generated by Claude Sonnet 4.5, Anthropic, March 4, 2026, [online address].
- N: Response to “Summarize the history of fog signals in three sentences,” ChatGPT-4o, OpenAI, February 17, 2026, edited for style and accuracy.
- B: Anthropic. Response to “Which terms describe parts of a lighthouse lantern?” Claude Sonnet 4.5, March 4, 2026. [online address].

(without a public share page: no entry)

- SN: Claude Sonnet 4.5, response, March 4, 2026.   [derived; no CMOS example]
- T: (ChatGPT-4o, February 17, 2026)   [derived from §14.111 author-date personal communications; no CMOS example]
- RL: Anthropic. 2026. Response to “Which terms describe parts of a lighthouse lantern?” Claude Sonnet 4.5, March 4. [online address].   [derived; not an official CMOS example]
- Image: Image generated by [tool, model], [date], from the prompt “[prompt].”   [derived from university library guides, not in the printed manual]

The N and B forms follow §14.112; SN, T, RL and the image form are derived.

BUP variant (when the user writes for Berlin Universities Publishing, in German), normalized:

- N (DE): Antwort von ChatGPT ([Modell]) auf den Prompt „…“, OpenAI, 7. März 2024.
- B (DE): ChatGPT ([Modell]). Antwort auf den Prompt „…“. OpenAI, 7. März 2024. [online address].
- T (DE): (ChatGPT, 7. März 2024)

Keep the prompt in its original language. Give the model or version as CMOS requires (§14.112); if the user's guide shows only the tool name, keep the version at least in the disclosure.

Further AI cases [derived]:
- **AI accounts on social media** (a chatbot that posts or replies in its own name on a platform): cite as a social media post under the account name (section 6); give the model in the notes if known, otherwise ⟨model not stated⟩.
- **No model stated by the service** (e.g., an AI summary shown above search results): write ⟨model not stated⟩ instead of a placeholder for the version, and give the service, the date and the query: ⟨AI overview for the search “[query],” [service], [developer], March 4, 2026, model not stated.⟩
- **AI named on the title page of a book:** the human author or editor stays in author position; the AI follows the title like another contributor (⟨With [tool]⟩, §14.7). If no person is named, begin with the title.
- **AI audio, music and video:** like AI images, with the format word (⟨audio⟩, ⟨video⟩) and the duration; published works (an album, a video on a platform) follow their source type and add the tool.
- **Manipulated or fake media (deepfakes):** never attribute the content to the person shown; describe it in brackets and cite the account or site that published it: ⟨[Manipulated video showing Ruth Okafor], posted March 3, 2026, by @harbornews, [platform], [online address].⟩

## 9. Variants and switches

- **Default:** CMOS 18. On request, **17th edition**: place of publication ⟨City: Publisher⟩; journals with month/season ⟨(Spring 2017)⟩; et al. in notes/text only from 4 persons; bibliography lists all up to 10, from 11 the first seven + et al.; repeated names with ⟨———.⟩; chapter page range required; repeat the year with day-specific dates in the reference list (⟨August 2, 2024⟩); lectures and unpublished manuscripts with details in parentheses (⟨(lecture, Northfield University, May 6, 2024)⟩).
- **German-language paper:** the structure stays Chicago; localize on request. This is a common adaptation, not a CMOS rule; label it as such. Do not convert German titles to English capitalization (sentence style of the original language, §13.100).
  - ⟨Hg.⟩ instead of ⟨ed./eds.⟩ **after** a name (⟨Okafor, Ruth, Hg.⟩); ⟨hg. von⟩ **before** a name, in notes as well (⟨in *Hafenstädte*, hg. von Ruth Okafor⟩); ⟨herausgegeben von⟩ instead of ⟨edited by⟩ in the bibliography; ⟨übers. von⟩/⟨übersetzt von⟩ instead of ⟨trans.⟩/⟨translated by⟩; ⟨Diss.⟩, ⟨Ebd.⟩ instead of ⟨Ibid.⟩
  - ⟨Bd.⟩/⟨Bde.⟩ instead of ⟨vol.⟩/⟨vols.⟩ (⟨2 Bde.⟩, ⟨Bd. 3⟩; ⟨2:143⟩ stays); ⟨Nr.⟩ for journals numbered only by issue; ⟨Interview von⟩ instead of ⟨interview by⟩; ⟨gelesen von⟩ instead of ⟨narrated by⟩; ⟨Ausst.-Kat.⟩ instead of ⟨exh. cat.⟩; ⟨Pressemitteilung⟩ instead of ⟨news release⟩; ⟨Leserbrief⟩ instead of ⟨letter to the editor⟩; ⟨Einleitung zu …, von …⟩ / ⟨Vorwort zu …, von …⟩ instead of ⟨introduction to …, by …⟩; ⟨mit Illustrationen von⟩ instead of ⟨illustrated by⟩; ⟨Ausstellungskatalog.⟩ at the end of a bibliography entry; ⟨Regie:⟩ / ⟨R.:⟩ instead of ⟨directed by⟩; ⟨Moderation⟩ instead of ⟨host⟩; ⟨Std., Min., Sek.⟩ instead of ⟨hr., min., sec.⟩; ⟨an die Verfasserin⟩/⟨an den Verfasser⟩ instead of ⟨to author⟩; ⟨Sinfonie Nr. 2 d-Moll op. 31⟩ for generic music titles; ⟨N.F.⟩ for a new series; ⟨Sonderheft⟩ instead of ⟨special issue⟩; ⟨zuletzt geändert am⟩ instead of ⟨last modified⟩; ⟨o. J.⟩ instead of ⟨n.d.⟩ (in the reference list and in the text ⟨(Hafenamt, o. J.)⟩); ⟨Masterarbeit⟩ / ⟨Bachelorarbeit⟩ / ⟨Diss.⟩ instead of ⟨MA thesis⟩ / ⟨PhD diss.⟩; ⟨Magisterarbeit⟩, ⟨Diplomarbeit⟩ for older degrees; ⟨als Single veröffentlicht am⟩ instead of ⟨released as a single⟩; ⟨gelesen vom Autor⟩ / ⟨gelesen von der Autorin⟩ for an audiobook narrated by its author; ⟨Taf.⟩ instead of ⟨plate⟩; ⟨Habil.⟩ (or ⟨Habilitationsschrift⟩) for a habilitation thesis, cited like a dissertation (⟨(Habil., Universität Hamburg, 1999)⟩); ⟨veröffentlicht am … von⟩ instead of ⟨posted … by⟩; ⟨Staffel 2, Folge 4⟩ and ⟨ausgestrahlt am … auf⟩ instead of ⟨season 2, episode 4⟩ and ⟨aired … on⟩; ⟨unter⟩ instead of ⟨under⟩ for reference entries; ⟨Sp.⟩ instead of ⟨col.⟩; ⟨V.⟩ for verse numbers in German texts (⟨V. 1224–37⟩); ⟨Rezension von⟩ instead of ⟨review of⟩; ⟨zit. nach⟩ instead of ⟨quoted in⟩; ⟨vgl.⟩ instead of ⟨see⟩/⟨cf.⟩ (section 3); ⟨übers. und hg. von⟩ for the same person in both roles; ⟨u. a.⟩ instead of ⟨et al.⟩ only if the institution asks for it (⟨et al.⟩ is not wrong).
  - ⟨f.⟩/⟨ff.⟩ after page numbers (⟨45 f.⟩) is German practice, not CMOS (section 3); use it only on request or when the institution requires it.
  - Transliteration: the system the discipline uses (section 3), consistently.
  - Issue: ⟨H. 3⟩ instead of ⟨no. 3⟩; without a month also ⟨30 (2): 17–49⟩.
  - No comma before "und" with several names: ⟨Lazardig, Jan, Viktoria Tkaczyk und Matthias Warstat.⟩
  - Access date: ⟨aufgerufen am 1. Mai 2017⟩ (Cologne: "Aufgerufen am"; Scribbr: "Zugriff"). Date ⟨7. März 2024⟩ or ⟨07.03.2024⟩, consistent within a paper.
  - Quotation marks „…“ and ‚…‘; in English-language papers “…”. With German quotation marks, commas and periods follow the closing mark, as German typography requires: ⟨Ender, Paul. „Nebelhörner an der Nordsee“. *Zeitschrift für Küstenforschung* …⟩.
  - Subtitles: a subtitle separated on the title page by a period or dash gets a colon in every variant (⟨*Hafenstädte im Wandel: Eine Sozialgeschichte*⟩), except after a question mark or exclamation point; a second subtitle follows a semicolon (section 3). The word after the colon follows the capitalization of the title's language.
  - ⟨in Vorbereitung⟩ instead of ⟨forthcoming⟩, ⟨im Druck⟩ instead of ⟨in press⟩.
- **Profile "Köln MeKuTh"** (Institute for Media Culture and Theatre, University of Cologne, as of 2019): author-date only; footnotes only for comments; place of publication ⟨Place: Publisher⟩; in text ⟨(Lastname Year, page)⟩, same source again only ⟨(page)⟩ or ⟨(ebd.)⟩; secondary citation ⟨(Butler 2004, 5, zit. nach Beil 2013, 123)⟩; online sources **always** with publication and access date; objects of analysis (film, series, game, comic, staging) in a separate **media list**, e.g., ⟨*Blade Runner*. USA/UK/HK 1982. R: Ridley Scott. Final-Cut, DVD Warner, D 2007.⟩; timecode in text ⟨(00:59:23–01:01:06)⟩.
- **Profile "Religionswissenschaft"** (Department of the Study of Religions, Cologne): prefers footnotes with a full citation in bibliography form with the year after the name, page at the end with ⟨S.⟩: ⟨Otto, Rudolf. 1991. *Das Heilige: Über das Irrationale …* München: C. H. Beck. S. 65.⟩; article titles without quotation marks; ⟨S. 0–0⟩ before place/publisher for chapters; second given name abbreviated; page ranges may be abbreviated (⟨S. 102–15⟩); parenthetical reference before the sentence period.
- **Other university style guides** (e.g., Western Sydney, CIT): often 17th edition with place of publication and ⟨Ibid.⟩; if in doubt, ask which edition is required.
- **Sorting a bibliography/reference list:** alphabetically by the first element (last name, corporate author, or title ignoring an initial article); same author in author-date by year, same year ⟨2016a⟩, ⟨2016b⟩. Same-year works by different author teams that shorten to the same ⟨et al.⟩ form get no letters; distinguish them in the text instead (§13.123). Undated works: ⟨n.d.-a⟩, ⟨n.d.-b⟩ (§13.114).

## 10. Self-check before output

- Only the first name inverted? Comma before ⟨and⟩ with names in the bibliography (⟨Lindqvist, Marta, and Jonas Ehrenberg.⟩)?
- Note: commas and parentheses; bibliography: periods, no parentheses around the publisher?
- Italics vs. quotation marks correct, punctuation inside quotation marks?
- et al. threshold (3+ in notes/text; 7+ in the bibliography)?
- DOI given as a full resolver link (section 3)? Access date only when there is no date?
- No place of publication (except before 1900 or by institutional requirement)? Before 1900 place and year without the publisher (⟨Boston, 1868⟩)? Issue number for journals present?
- Reference list: year **not** repeated with day-specific dates (⟨August 2.⟩), journal issue in parentheses (⟨24 (3):⟩), no chapter pages?
- Initials with spaces (⟨R. T. Okafor⟩)? Name particles placed correctly?
- Page ranges abbreviated the Chicago way (⟨415–19⟩, ⟨104–9⟩, ⟨2397–403⟩)?
- ⟨ed.⟩ only for a genuinely new edition, not for a mere reprint?
- Institutional profile or edition (17th/18th) named? Then apply its rules instead of the defaults.
- Photo and artwork titles italic, catalog descriptions roman (no quotation marks)?
- Software: version, release date, platform; under the developer; program roman, video game italic, board or card game roman? GitHub: tag/commit, DOI if any, ⟨CITATION.cff⟩ checked?
- AI: content (section 8) or tool (section 6b)?
- Social media: post text up to 280 characters with emojis, platform as it was then ("Twitter (now X)"), deleted posts marked?
- Online video: speaker first, ⟨posted … by [channel]⟩, duration as ⟨min., sec.⟩?
- No ⟨s.v.⟩ (CMOS 18)? Lectures and papers without parentheses (§14.115)?
- Particles: short form matches the entry (⟨Tessier⟩, ⟨Van den Brink⟩)? Compound surnames inverted as a whole?
- Podcast episode with ⟨host⟩ and ⟨podcast⟩? Patent with repeated year in the reference list? Dataset with version and DOI?
- Bible and classics by chapter and verse or standard divisions, not by page? Legal sources referred to a legal citation guide?
- German variant: punctuation after „…“? ⟨hg. von⟩ before names, ⟨Hg.⟩ after? ⟨Bd.⟩, ⟨Nr.⟩, ⟨Ausst.-Kat.⟩?
- Title punctuation: no colon after ⟨?⟩/⟨!⟩, semicolon before a second subtitle? Non-English titles in sentence case, with an initial article kept? Translation in ⟨[ ]⟩, transliteration system consistent?
- Article number (e-locator) instead of a page range? Journal numbered by issue only with ⟨, no.⟩? ⟨ahead of print⟩ / ⟨forthcoming⟩ placed correctly?
- Multivolume work: ⟨2 vols.⟩ for the whole work, ⟨2:143⟩ for a volume? Audiobook with narrator and time stamp? Introduction by someone else with ⟨introduction to … , by …⟩? Letter in a published collection cited to the collection (author-date: year of the collection)? Exhibition catalog with ⟨exh. cat.⟩?
- Press release with ⟨news release⟩; letters to the editor and reader comments described generically?
- Fragments ⟨frag. 12 Editor⟩, inscriptions with Arabic numerals (⟨*CIL* 6.1234⟩, edition superscript kept), papyri by document number only (⟨POxy. 1485⟩)? Well-known reference works in author-date cited in the text, without a reference list entry? Exact page range instead of ⟨ff.⟩?
- Indigenous Elders and Knowledge Keepers with nation, territory, topic and date, not as a mere personal communication?
- Title within an italic title in quotation marks? Generic music titles (Symphony No. 2 in D Minor, op. 31) roman?
- Same family name repeated? Jr. without comma? No author: title first? Pseudonyms and single-name persons handled (section 3)? Peers under the title, princes under the given name? Icelandic or Ethiopian name really a patronymic? Malay ⟨bin⟩ and Tibetan names not inverted?
- Novel or play in a collected edition kept italic? Microform after the publication details? Signatures without ⟨sig.⟩ (⟨G6v⟩)?
- Special issue, supplement (⟨S31–S48⟩, not abbreviated), installments, new series? No space in ⟨15:62⟩?
- Legal: case names roman in the full note citation, italic in the text?
- Short title: initial article kept where it governs the next word (German *Das kulturelle …*, also before an adjective used as a noun, *Die Fremden*), titles of four words or fewer left whole? No ⟨ed.⟩/⟨trans.⟩ in short notes?
- Publisher names shortened (no *Inc.*, *LLC*, *& Co.*, *GmbH*; *Press* kept for university presses)? Imprint without its parent company? Capitalization as in the source, full capitals in title case?
- Several sources in one note or parenthesis separated by semicolons, author not repeated? ⟨see also⟩ last? Author named in the text with the year right after the name? ⟨see⟩/⟨cf.⟩ roman, ⟨cf.⟩ only for “compare”?
- Portuguese names under the last element (⟨Duarte Neto, Paulo⟩)? Hungarian inverted, Burmese not, Vietnamese under the last given name? A person's current name, not a deadname?
- Chapter in a single-author book without ⟨ed.⟩? ⟨trans. and ed.⟩ for one person? ⟨with⟩/⟨as told to⟩ after the title? Notes as locators ⟨192n23⟩?
- Corporate abbreviation in author-date resolved in the reference list (⟨NPA (Northfield Port Authority). 2026.⟩)? Unsigned news article: headline first in the note, newspaper first in the bibliography?
- Vanished page marked ⟨(site discontinued)⟩ or cited via ⟨archived [date], at [archive address]⟩?
- Rare cases: comics with roles, facsimile with the original, ⟨comp.⟩, columns ⟨col.⟩, Arabic volume numbers, other calendars with the Gregorian year, retracted articles marked, legal sources outside the US in Bluebook form?
- Two publishers: copublication with a semicolon, joint imprint with a slash? ⟨master’s thesis⟩ spelled out? Newspaper edition after a period in the bibliography?
- Several chapters from one edited volume (cross-reference in the bibliography; only the volume in the reference list)? Arabic names with ⟨Ibn⟩/⟨al-⟩ (but ⟨Al-Hadi, Nour⟩ for a capitalized, hyphenated prefix), French ⟨d’⟩ kept in the short form? No author in author-date: title in the text citation? Ambiguous ⟨et al.⟩ of the same year resolved? Title with ⟨?⟩/⟨!⟩ inside quotation marks keeps the colon?
- Placeholders instead of invented details, open questions at the end?
