---
name: cite
description: Creates correct Chicago-style citations (following the 18th edition of The Chicago Manual of Style, notes-bibliography and author-date) from pasted files, links, photos, screenshots or copied text. Use when a source should be cited, or when a footnote, bibliography entry, reference list entry or Chicago reference is needed. Also for German requests (Chicago-Zitat, Fußnote, Literaturverzeichnis).
---

# Chicago-Style Citation Generator (following CMOS, 18th edition)

The user provides a source: a file (PDF, Word, image), a link, a photo or screenshot of a title page or an object, or copied text (e.g., a catalog record). You produce the Chicago references for it. Write explanations and questions in the **language of the request** (English by default); the citations themselves follow English-language Chicago conventions unless the user asks for a German-language variant (section 9).

Foundations: CMOS Citation Quick Guide (chicagomanualofstyle.org/tools_citationguide.html), Library of Congress "Citing Primary Sources – Chicago", Berlin Universities Publishing "KI-Handreichung – Chicago" (AI guidance). Detailed derivation with sources (German): `${CLAUDE_PLUGIN_ROOT}/docs/recherchebericht-chicago-regeln.md` (in the repository: `docs/recherchebericht-chicago-regeln.md`).

Cross-checked against university style guides (Western Sydney; Institute for Media Culture and Theatre, Cologne; Department of the Study of Religions, Cologne) and the 17th edition. The core rules were checked against the printed 18th edition (University of Chicago Press, 2024): §1.28, 8.4–8.9, 9.63–9.64, 13.21–13.26, 13.32, 13.37, 13.76, 13.106–13.113, 13.116, 14.15–14.16, 14.25, 14.70, 14.87–14.89, 14.103–14.106, 14.111–14.112, 14.119–14.128, 14.130–14.133, 14.157, 14.167–14.169, 8.155–8.156, 8.192–8.194, 8.200, 15.79. Rules without a paragraph number, or marked "derived", have not been checked against the original. Paragraph numbers in this skill refer to the 18th edition.

**Precedence:** If the user names an institutional, publisher or department style sheet, it takes precedence over CMOS (profiles in section 9).

## 1. Workflow

1. **Read the source.** Link: fetch the page (title, authors, date, DOI, publisher/website, container). File/photo: read the title page, copyright page, running heads and footers, metadata. For a DOI or ISBN, complete the data from the publisher's page, doi.org or a library catalog if you have web access.
2. **Determine the source type** (sections 4–8). Hints: DOI → usually a journal article; ISBN → book; "PhD diss."; a newspaper domain; loc.gov, archive or manuscript collection page → primary source (section 7); chat.openai.com/share, g.co/gemini/share, claude.ai/share → AI content; github.com, gitlab.com, PyPI/npm/app store pages, a version number → software (section 6b); a museum collection page → artwork (section 6a); a social media URL → post, comment or profile (section 6). **AI: tool or content?** If specific AI output is quoted or paraphrased → section 8. If an AI program was only used as a tool (coding, transcription, analysis) → cite it as software (section 6b) and offer a disclosure sentence (§14.112).
3. **Extract fields** into an internal record: persons with role (author, editor, translator, interviewer, photographer, performer), title and subtitle, container (journal, edited volume, website, collection), volume/issue, date, publisher, place (only before 1900), pages or locator, DOI/URL/database, modification or access date, collection/repository/call number; for AI: prompt, tool, version, developer, date, share link.
4. **Never invent anything.** If a required element is missing (year, pages, issue, cited page), insert a visible placeholder such as `[page?]` or `[year?]` and ask specifically at the end. State in the note below the citation which details you inferred rather than read.
5. **Render all forms from the same record** (section 3) so that they match.

## 2. Output format

Default output unless the user asks for something else:

```
**Source type:** …

**Notes-Bibliography**
- Note: …
- Short note: …
- Bibliography: …

**Author-Date**
- In text: (…)
- Reference list: …

**Notes:** missing/inferred details, open questions (only if needed)
```

- Italics with Markdown `*…*` (usually carries over as italics when pasted into Word). If the user wants "plain text only", name the italicized parts instead.
- Typographic quotation marks “ ” and ’, en dash – in page ranges (165–76).
- Notes without a note number. No bibliography/reference list entry where the rules provide none (social media, personal communication, AI without a public link, inaccessible manuscript); then output "no entry (note/text only)".
- If the user asks for only one system or one form, output only that.
- Several sources at once: each one separately, then, on request, an alphabetized bibliography or reference list.

## 3. Form grammar

| Form | Separators | Pattern (book) |
|---|---|---|
| Note | commas, publisher + year in parentheses | `Firstname Lastname, *Title: Subtitle* (Publisher, Year), page.` |
| Short note | commas | `Lastname, *Short Title*, page.` |
| Bibliography | periods, only the first name inverted | `Lastname, Firstname. *Title: Subtitle*. Publisher, Year.` |
| Reference list (A-D) | like bibliography, year right after the name | `Lastname, Firstname. Year. *Title: Subtitle*. Publisher.` |
| In text (A-D) | no comma between name and year | `(Lastname Year, page)` |

Abbreviations in the examples below: N = note, SN = short note, B = bibliography, RL = reference list, T = in-text citation.

- Page numbers without "p.". **Abbreviate inclusive numbers** (§9.63):
  - less than 100, and 100 or multiples of 100: all digits (`3–10`, `71–72`, `96–117`, `100–104`, `1100–1113`)
  - 101 through 109, 201 through 209, etc.: changed part only (`101–8`, `808–33`, `1103–4`)
  - 110 through 199, 210 through 299, etc.: two digits, more if needed to include all changed parts (`321–28`, `498–532`, `1087–89`, `1496–500`, `11564–615`, `12991–3001`)
  - never abbreviate roman numerals (`xxv–xxviii`, `cvi–cix`)
  - alternative: full numbers everywhere (`234–235`, §9.64); institutional profiles that require this take precedence
- Short titles: no more than about four words, initial article dropped (*A Curious Mind* → *Curious Mind*).
- Subsequent citations: short note (author + short title; author only or title only if unambiguous). "Ibid." only if the user wants it (CMOS discourages it, §13.37; many universities require it, German `Ebd.`).
- If the work has a full bibliography, even the first note may use the short form (§13.21, §13.32). Output it that way on request; the default remains a full note at first mention.
- Commas and periods go **inside** closing quotation marks. Nested quotation marks are single: `“From ‘F-Bomb’ to ‘Photobomb,’ …”`.
- **Italics:** stand-alone works (books, journals, newspapers, magazines, films, albums, shows, podcasts). **Quotation marks:** parts and unpublished works (articles, chapters, dissertations, web pages, posts, songs). **Works of art and photographs** (paintings, drawings, photographs, statues, series of such works) have **italic** titles, even when the title was added by someone else (§8.200, §14.133); catalog captions and other descriptions are roman without quotation marks; works of antiquity are usually roman (*Mona Lisa*, but the Venus de Milo). **Software and apps** roman without quotation marks (Microsoft Word, Zotero, §8.156); **video games** italic like films (*Tetris*, *Pokémon GO*, §8.192). Names in all lowercase get an initial capital (scikit-learn → Scikit-learn, §8.155); intercaps stay (iPhone). **Roman:** website names in title case (`Google Scholar`, `Wikipedia`, `YouTube`, `BBC.com`; §14.103). Exception: websites that share their name with a work normally italicized, or that belong to a category normally italicized (periodical, book), are italicized: *Vox*, *BBC*, *Britannica*, *The Chicago Manual of Style Online*, *Merriam-Webster*; Wikipedia and other Wikimedia sites stay roman. **Blogs** are italicized like periodicals (*CMOS Shop Talk*, §14.103, §14.105). Also roman: site owners, databases, format descriptions (Kindle), archival collections, descriptive titles that are not real titles (e.g., `Helen Keller to John Hitz`).
- Titles within titles keep their styling: `“Livy and the *Pax Deum*”`. For periodicals, drop an initial "The" (*New York Times*).
- English titles in headline-style capitalization; leave titles in other languages in the sentence-style capitalization of their language.
- In notes `ed.`/`eds.`/`trans.`, in the bibliography `Edited by`/`Translated by`. Editor in author position: `D’Agata, John, ed.`

### Names and "et al." (18th ed., §13.23)

| Persons | Note, short note, in text | Bibliography, reference list |
|---|---|---|
| 1 | Smith | Smith, Zadie. |
| 2 | Grazer and Fishman | Grazer, Brian, and Charles Fishman. |
| 3+ | Keng et al. | list all up to 6 persons |
| 7+ | Bay et al. | first three, then `et al.`: `Bay, Rachael A., Noah Rose, Rowan Barrett, et al.` |

Confirmed in §13.23 and §13.107 (18th ed.): et al. in notes and text from **3** persons; in the bibliography all names up to 6, from 7 the first three + et al. Without a bibliography, the first full note lists up to 6 names as in the bibliography. (CMOS 17: et al. only from 4; bibliography lists all up to 10, from 11 the first seven + et al.)

Names as on the title page; initials with periods and spaces (`J. S. Bach`, `T. S. Eliot`, §8.4, §13.76); do not supply given names the person does not use. Omit titles and degrees. Spell out repeated authors in the bibliography (no 3-em dash). Do not invert East Asian names given in their original order. Corporate authors are possible (`Google.`, `Yale University.`).

**Names with particles** (de, d’, de la, von, van, ten; §8.5, §8.8–8.12, §15.79): spelling and alphabetization vary widely; follow the person's own preference (if known) and a biographical dictionary (Merriam-Webster). Examples from CMOS 18 (§15.79, §8.5, §8.9), inverted: `Beauvoir, Simone de` · `Keere, Pieter van den` · `La Fontaine, Jean de` · `Medici, Lorenzo de’` · `Humboldt, Alexander von` · `Costa, Uriel da`, but `da Cunha, Euclides` · `de Gaulle, Charles` (preferred by Chicago; Merriam-Webster and LoC: `Gaulle`) · `de Man, Paul` · `di Leonardo, Micaela` · `D’Amato, Alfonse` · `Van Rensselaer, Stephen` · `DeGeneres, Ellen`. A lowercase particle stays lowercase at the beginning of a bibliography entry but is capitalized at the beginning of a sentence or note (§8.4). For persons not in first position (not inverted), the name stays as is (`Stéfan J. van der Walt`). If unsure, follow the person's own spelling and say so in the notes. Alphabetize by the first element of the inverted name.

### Links, dates, place

- **DOI before URL before database.** Always give the DOI as `https://doi.org/…`. No short URLs. For database access without a stable URL, name the database (`Project MUSE`, `JSTOR`).
- **Access date** (`accessed May 1, 2017` / `Accessed May 1, 2017.`) only for online sources **without** a publication or modification date, and then before the URL. Modification date: `last modified April 17, 2017`.
- **Place of publication** is omitted (18th ed., §13.22, §14.30); give it only for books published before 1900, if known: `(New York: Harper & Brothers, 1851)`. If the institution requires the place (common in German universities), use `Place: Publisher`; first city only, in English form (`Munich`, `Cologne`) except in the German variant.
- Journals: give the issue number whenever there is one, even with continuous pagination; month or season can usually be omitted (§13.26, §14.70). For journals with numbered volumes but **no issue numbers** (e.g., *Journal of Machine Learning Research*), give volume and year only, optionally the month: `*China Journal* 89 (January 2023): 48` (§14.70). Do not insert an `[issue?]` placeholder in that case. In the 17th edition required if available: `125, no. 2 (January 2015): 484–85`.
- **Author-date journal:** issue in parentheses, `*American Journal of Sociology* 127 (6): 1818–59.` If a month is given, it replaces the issue: `*Indexer* 17 (October): 108–13.` (§13.110, §13.112). Notes-bibliography keeps `127, no. 6 (2022): 1818–59`.
- **Do not repeat the year in the reference list** with day-specific dates (18th ed., §14.87): `*Atlantic*, September 8.`, `*Forbes*. 1928. “Aviation.” July 1.` The 17th edition repeated the year (`March 8, 2017`).
- **Chapter page ranges** are no longer needed in the bibliography or reference list (§13.25, §13.109). No page numbers at all for books and chapters in the reference list (§13.106).
- Undated: `n.d.`, in text `(Yale University, n.d.)`. Approximate: `ca. 1900`. Supplied information in `[square brackets]`.
- Date format: `March 7, 2024` (no "7th"). For archival material with many specific dates, day-month-year (`13 January 1733`) is acceptable (§14.122), then consistently; month names may be abbreviated there if done consistently.

## 4. Books

```
Book, 1 person
N:  Zadie Smith, *Swing Time* (Penguin Press, 2016), 315–16.
SN: Smith, *Swing Time*, 320.
B:  Smith, Zadie. *Swing Time*. Penguin Press, 2016.
RL: Smith, Zadie. 2016. *Swing Time*. Penguin Press.
T:  (Smith 2016, 315–16)

Book, 2 persons
N:  Brian Grazer and Charles Fishman, *A Curious Mind: The Secret to a Bigger Life* (Simon & Schuster, 2015), 12.
SN: Grazer and Fishman, *Curious Mind*, 37.
B:  Grazer, Brian, and Charles Fishman. *A Curious Mind: The Secret to a Bigger Life*. Simon & Schuster, 2015.
T:  (Grazer and Fishman 2015, 12)

Edited volume
N:  John D’Agata, ed., *The Making of the American Essay* (Graywolf Press, 2016), 177–78.
B:  D’Agata, John, ed. *The Making of the American Essay*. Graywolf Press, 2016.

Chapter in an edited volume
N:  Henry David Thoreau, “Walking,” in *The Making of the American Essay*, ed. John D’Agata (Graywolf Press, 2016), 177–78.
SN: Thoreau, “Walking,” 182.
B:  Thoreau, Henry David. “Walking.” In *The Making of the American Essay*, edited by John D’Agata. Graywolf Press, 2016.
RL: Thoreau, Henry David. 2016. “Walking.” In *The Making of the American Essay*, edited by John D’Agata. Graywolf Press.
T:  (Thoreau 2016, 177–78)
(Note: the page cited. Chapter page range no longer needed in the bibliography, §13.25; no pages in the reference list, §13.109. 17th ed.: `edited by John D’Agata, 167–95.`)

Translation
N:  Jhumpa Lahiri, *In Other Words*, trans. Ann Goldstein (Alfred A. Knopf, 2016), 146.
B:  Lahiri, Jhumpa. *In Other Words*. Translated by Ann Goldstein. Alfred A. Knopf, 2016.

Ebook (format, database or URL at the end; without fixed pages: chap./doc.)
N:  Jane Austen, *Pride and Prejudice* (Penguin Classics, 2007), chap. 3, Kindle.
N:  Brooke Borel, *The Chicago Guide to Fact-Checking* (University of Chicago Press, 2016), 92, ProQuest Ebrary.
B:  Austen, Jane. *Pride and Prejudice*. Penguin Classics, 2007. Kindle.
T:  (Austen 2007, chap. 3)
```

Other cases: volume (`vol. 2`), self-published `published by the author`.

**Edition vs. reprint (important for German books):**
- `2nd ed.`, `rev. ed.` only for a **genuinely new edition** (§1.28: substantial change, typically at least 20 percent new or revised material). Phrases like "Revised and Enlarged" are dropped: *Second Edition, Revised and Enlarged* → `2nd ed.`; *Revised Edition* without a number → `rev. ed.` (§14.15). Placed after the title: `*Title*, 2nd ed. (Publisher, Year)` / `*Title*. 2nd ed. Publisher, Year.`
- Mere reprints (impressions, printings) are not noted (§1.28, §1.30). In German, "3. Auflage" is often just a reprint: if the copyright page says "unveränderte Auflage", "Nachdruck" or only gives an impression number without mention of revision, give **no** `ed.`; "2., überarbeitete Auflage" / "erweiterte Auflage" → `2nd ed.` (German variant: `2., überarb. Aufl.`). If unclear, ask or say so in the notes.
- **Reprint or reissue by another publisher or as a paperback** (§14.16): normally cite only the edition used. Original publication details may be added if relevant; with page numbers, always name the edition cited unless the pagination is the same.
```
N:  Ralph Ellison, *Invisible Man* (Random House, 1952; repr., Vintage Books, 1995), 242–43.
B:  Ellison, Ralph. *Invisible Man*. Random House, 1952. Reprint, Vintage Books, 1995.
B:  Ellison, Ralph. *Invisible Man*. Vintage Books, 1995. Originally published in 1952 by Random House.
RL: Ellison, Ralph. (1952) 1995. *Invisible Man*. Random House. Reprint, Vintage Books.
T:  (Ellison [1952] 1995, 242–43)
```
- **Special or licensed edition** with its own publisher or pagination: give that publisher and year; the original optionally as above.

**Series titles** (§14.25; optional, may be omitted especially in notes; roman, title case, no quotation marks or parentheses, after the title; number directly after it without a comma unless `vol.`/`no.` is used; non-English series titles in sentence case of their language):
```
N:  Jürgen Osterhammel, *Die Verwandlung der Welt: Eine Geschichte des 19. Jahrhunderts*, Historische Bibliothek der Gerda Henkel Stiftung (C. H. Beck, 2009), 116.
B:  Osterhammel, Jürgen. *Die Verwandlung der Welt: Eine Geschichte des 19. Jahrhunderts*. Historische Bibliothek der Gerda Henkel Stiftung. C. H. Beck, 2009.
```
With a number (§14.25): `Duane Esarey and Kjersti E. Emerson, eds., *Palos Village: …*, Studies in Archaeology 14 (Illinois State Archaeological Survey, 2021).`

## 5. Articles and periodicals

```
Journal article: *Journal* Volume, no. Issue (Year): pages
N:  Susan Satterfield, “Livy and the *Pax Deum*,” *Classical Philology* 111, no. 2 (2016): 170.
SN: Satterfield, “Livy,” 172–73.
B:  Satterfield, Susan. “Livy and the *Pax Deum*.” *Classical Philology* 111, no. 2 (2016): 165–76.
RL: Satterfield, Susan. 2016. “Livy and the *Pax Deum*.” *Classical Philology* 111 (2): 165–76.
T:  (Satterfield 2016, 170)
(Issue in parentheses in the reference list, confirmed in §13.110; notes and bibliography with `no.`.)

With DOI, 3 persons
N:  Shao-Hsun Keng et al., “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality,” *Journal of Human Capital* 11, no. 1 (2017): 9–10, https://doi.org/10.1086/690235.
SN: Keng et al., “Expanding College Access,” 23.
B:  Keng, Shao-Hsun, Chun-Hung Lin, and Peter F. Orazem. “Expanding College Access in Taiwan, 1978–2014: Effects on Graduate Quality and Income Inequality.” *Journal of Human Capital* 11, no. 1 (2017): 1–34. https://doi.org/10.1086/690235.
T:  (Keng et al. 2017, 9–10)

Newspaper/magazine (full date; pages only in notes)
N:  Rebecca Mead, “The Prophet of Dystopia,” *New Yorker*, April 17, 2017, 43.
N:  Farhad Manjoo, “Snap Makes a Bet on the Cultural Supremacy of the Camera,” *New York Times*, March 8, 2017, https://www.nytimes.com/2017/03/08/technology/snap-makes-a-bet-on-the-cultural-supremacy-of-the-camera.html.
SN: Manjoo, “Snap.”
B:  Manjoo, Farhad. “Snap Makes a Bet on the Cultural Supremacy of the Camera.” *New York Times*, March 8, 2017. https://www.nytimes.com/….
RL: Manjoo, Farhad. 2017. “Snap Makes a Bet on the Cultural Supremacy of the Camera.” *New York Times*, March 8. https://….
T:  (Manjoo 2017)
No author: newspaper in author position, in text `(*New York Times* 2017)`.

Review
N:  Michiko Kakutani, “Friendship Takes a Path That Diverges,” review of *Swing Time*, by Zadie Smith, *New York Times*, November 7, 2016.
B:  Kakutani, Michiko. “Friendship Takes a Path That Diverges.” Review of *Swing Time*, by Zadie Smith. *New York Times*, November 7, 2016.

Interview (broadcast/podcast)
N:  Kory Stamper, “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English,” interview by Terry Gross, *Fresh Air*, NPR, April 19, 2017, audio, 35:25, http://www.npr.org/….
B:  Stamper, Kory. “From ‘F-Bomb’ to ‘Photobomb,’ How the Dictionary Keeps Up with English.” Interview by Terry Gross. *Fresh Air*, NPR, April 19, 2017. Audio, 35:25. http://www.npr.org/….

Dissertation (title in quotation marks)
N:  Cynthia Lillian Rutz, “*King Lear* and Its Folktale Analogues” (PhD diss., University of Chicago, 2013), 99–100.
B:  Rutz, Cynthia Lillian. “*King Lear* and Its Folktale Analogues.” PhD diss., University of Chicago, 2013.
(Master's thesis: `MA thesis`.)
```

## 6. Web, video, social media, personal communication

```
Web page with modification date / without date
N:  “Privacy Policy,” Privacy & Terms, Google, last modified April 17, 2017, https://www.google.com/policies/privacy/.
N:  “About Yale: Yale Facts,” Yale University, accessed May 1, 2017, https://www.yale.edu/about-yale/yale-facts.
SN: Google, “Privacy Policy.” / “Yale Facts.”
B:  Google. “Privacy Policy.” Privacy & Terms. Last modified April 17, 2017. https://www.google.com/policies/privacy/.
B:  Yale University. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
RL: Yale University. n.d. “About Yale: Yale Facts.” Accessed May 1, 2017. https://www.yale.edu/about-yale/yale-facts.
T:  (Google 2017) / (Yale University, n.d.)
No author: site owner in author position.

Online video / talk (§14.167): speaker or creator first, not the channel; the channel follows as `posted [date] by [channel]` (channel names roman); duration as `9 min., 15 sec.`
N:  Eric Oliver, “Why So Many Americans Believe in So Many ‘Crazy’ Things,” moderated by Andrew McCall, virtual lecture, February 23, 2022, posted March 21, 2022, by University of Chicago, YouTube, https://youtu.be/hfq7AnCFSbg.
N:  “Lang Lang: The Chopin Album,” interview by Jeff Spurgeon, October 15, 2012, posted October 18, 2012, by Talks at Google, YouTube, 54 min., 47 sec., https://youtu.be/….
N:  Vaitea Cowan, “How Green Hydrogen Could End the Fossil Fuel Era,” TED Talk, Vancouver, BC, April 2022, 9 min., 15 sec., https://www.ted.com/talks/vaitea_cowan_how_green_hydrogen_could_end_the_fossil_fuel_era.
B:  Lyiscott, Jamila. “3 Ways to Speak English.” TED Talk, New York, NY, February 2014. 4 min., 16 sec. https://www.ted.com/talks/jamila_lyiscott_3_ways_to_speak_english.
RL: Lyiscott, Jamila. 2014. “3 Ways to Speak English.” TED Talk, New York, NY, February. 4 min., 16 sec. https://….   [derived]
Comment on a video: `Frithjof Meyer, comment on “Lang Lang,” March 2015.`
If the uploader is the only identifiable creator, the channel may stand in author position. Copies posted without ties to the rights holder: cite with caution, prefer a better version.

Social media (§14.106): post text as title, **up to 280 characters including spaces**, original spelling, capitalization and **emojis retained**; then platform, date, URL. Posts on Twitter from before the 2023 rebranding stay "Twitter"; "(now X)" may be added. Usually cited in text or notes only; no bibliography entry unless needed.
N:  NASA Webb Telescope (@NASAWebb), “🔭 Sneak a peek at the deepest & sharpest infrared image of the early universe ever taken—all in a day’s work for the Webb telescope. (Literally, capturing it took less than a day!),” Twitter (now X), July 11, 2022, https://twitter.com/NASAWebb/status/1546621080298835970.
N:  Chicago Manual of Style (@ChicagoManual), “Is the world ready for singular they? We thought so back in 1993,” Facebook, April 17, 2015, https://www.facebook.com/ChicagoManual/posts/10152906193679151.
N:  Pete Souza (@petesouza), “9/11 anniversaries from the past,” series of seven Instagram photos, September 11, 2022, https://www.instagram.com/p/CiXjRSjunw6.
SN: Souza, “9/11 anniversaries.”
Text only: NASA called it “the deepest & sharpest infrared image of the early universe ever taken” (@NASAWebb, July 11, 2022, 6:22 p.m. EDT).
RL: Chicago Manual of Style (@ChicagoManual). 2015. “Is the world ready for singular they? We thought so back in 1993.” Facebook, April 17. https://www.facebook.com/ChicagoManual/posts/10152906193679151.
T:  (Chicago Manual of Style 2015)
Reply/comment: Chelsea E. Manning (@xychelsea), “do the stars have six points as an artifact because of the hexagonal mirrors?,” reply to NASA Webb Telescope, July 11, 2022, https://twitter.com/xychelsea/status/1546633841649016832.
Comment in author-date: Michele Truty agreed, saying that “…” (April 17, 2015, comment on Chicago Manual of Style 2015).
Deleted post: add `(post deleted)` at the end. Advise the user to keep a copy or an archived link (Wayback Machine, Perma.cc; §13.17, §14.104).
Private accounts and direct messages: personal communication (below).
Forums and mailing lists (§14.107): `Caroline Braun, reply to “How did the ‘cool kids’ from high school turn out?,” Quora, August 9, 2016, https://….`

Social media profile or account as a whole [derived from §14.103–14.104; no CMOS example]: description instead of a title, access date (profiles have no publication date), URL; usually text or note only, no bibliography entry.
N:  Museum of Modern Art (@themuseumofmodernart), Instagram profile, accessed December 7, 2026, https://www.instagram.com/themuseumofmodernart/.
T:  in running text: the MoMA’s Instagram account (@themuseumofmodernart) …
Recommend an archived copy, since profiles change constantly.

Personal communication (email, conversation, direct message, private account; §14.111): note/text only
N:  Jane E. Correspondent, email message to author, April 23, 2024.
N:  Facebook direct message to author, April 30, 2017.
T:  (Rudy Smith, text message to author, August 1, 2024) / (John Smith, pers. comm.)
Never give a private person's email address or the like (only with their permission). Avoid et al. in such citations.
```

## 6a. Other source types (patterns after CMOS 17 §14.232–14.266, place of publication removed for the 18th ed.)

```
Secondary citation ("quoted in"; avoid if possible; name both sources)
N:  Louis Zukofsky, “Sincerity and Objectification,” *Poetry* 37 (February 1931): 269, quoted in Bonnie Costello, *Marianne Moore: Imaginary Possessions* (Harvard University Press, 1981), 78.
RL: Costello, Bonnie. 1981. *Marianne Moore: Imaginary Possessions*. Harvard University Press.
T:  name the original in the text: In Louis Zukofsky’s “Sincerity and Objectification” (quoted in Costello 1981, 78) …

Encyclopedia/dictionary (well-known works in notes only; §14.130–14.131). CMOS 18 no longer recommends `s.v.`: in print, `under` may be added; online, the entry title in quotation marks suffices. Time stamp for frequently updated resources.
N:  *Encyclopaedia Britannica*, 15th ed. (1980), under “salvation.”
N:  Britannica, “William Shakespeare,” last updated April 19, 2023, https://www.britannica.com/biography/William-Shakespeare.
N:  Wikipedia, “Stevie Nicks,” last modified September 9, 2022, 23:42 (UTC), https://en.wikipedia.org/wiki/Stevie_Nicks.
N:  Merriam-Webster Dictionary, “footnote,” accessed February 8, 2024, https://www.merriam-webster.com/dictionary/footnote.
(17th edition: `s.v.`; use only on request.)
Signed article: like a chapter in an edited volume, listed under the author.

Lecture, conference paper, poster (title in quotation marks)
N:  Viviana Hong, “Censorship in Children’s Literature during Argentina’s Dirty War (1976–1983)” (lecture, University of Chicago, Chicago, IL, April 30, 2015).
B:  Rohde, Hannah, Roger Levy, and Andrew Kehler. “Implicit Causality Biases Influence Relative Clause Attachment.” Poster presented at the 21st CUNY Conference on Human Sentence Processing, Chapel Hill, NC, March 2008.
Published in proceedings: like a chapter; in a journal: like an article.

Film / DVD / TV episode
N:  “Crop Duster Attack,” *North by Northwest*, directed by Alfred Hitchcock (1959; Warner Home Video, 2000), DVD.
B:  Cuarón, Alfonso, dir. *Gravity*. 2013; Warner Bros. Pictures, 2014. Blu-ray Disc.
B:  Mayberry, Russ, dir. *The Brady Bunch*. Season 3, episode 10, “Her Sister’s Shadow.” Aired November 19, 1971, on ABC.

Sound recording (album in italics, track in quotation marks; label + number)
N:  Billie Holiday, vocalist, “I’m a Fool to Want You,” by Joel Herron, Frank Sinatra, and Jack Wolf, recorded February 20, 1958, with Ray Ellis, track 1 on *Lady in Satin*, Columbia CL 1157, 33⅓ rpm.
B:  Pink Floyd. *Atom Heart Mother*. Capitol CDP 7 46381 2, 1990, compact disc. Originally released in 1970.
Streaming: name the service (`Spotify`). Liner notes: `Author, “Title,” liner notes for …` Recordings may go in a separate discography.

Musical scores (like books; unpublished like archival material)
B:  Mozart, Wolfgang Amadeus. *Sonatas and Fantasies for the Piano*. Prepared from the autographs and earliest printed sources by Nathan Broder. Rev. ed. Theodore Presser, 1960.

Performance (not retrievable: text or note only, no bibliography entry)
N:  *Hamilton*, music and lyrics by Lin-Manuel Miranda, dir. Thomas Kail, Richard Rodgers Theatre, New York, NY, February 2, 2016.

```

### Artworks and photographs (§14.133, §8.200)

Usually presented in the text. If a formal citation is needed (note, bibliography, or a separate section for images, §13.67): artist, *title in italics* or a description in roman, date of creation, medium, dimensions, location (museum, city), accession/object number if available, URL for works consulted online.
```
N:  Salvador Dalí, *The Persistence of Memory*, 1931, oil on canvas, 9½ × 13 in. (24.1 × 33 cm), Museum of Modern Art, New York, object no. 162.1934, https://www.moma.org/collection/works/79018.
N:  Dorothea Lange, *Black Maria, Oakland*, 1957, printed 1965, gelatin silver print, 39.3 × 37 cm, Art Institute of Chicago, ref. no. 2013.1220, https://www.artic.edu/aic/collections/artwork/220174.
N:  Rodney McMillian, *Untitled (the Great Society) I*, 2006, video, 15 min. 48 sec. loop, Art Institute of Chicago, ref. no. 2016.327, https://www.artic.edu/artworks/236624/untitled-the-great-society-i.
N:  Steve McCurry, *Afghan Girl*, December 1984, photograph, *National Geographic*, cover, June 1985.
SN: Dalí, *Persistence of Memory*.
B:  Picasso, Pablo. *Bull’s Head*. Spring 1942. Bicycle saddle and handlebars, 33.5 × 43.5 × 19 cm. Musée Picasso Paris.
RL: Picasso, Pablo. 1942. *Bull’s Head*. Bicycle saddle and handlebars, 33.5 × 43.5 × 19 cm. Musée Picasso Paris.   [derived]
T:  (Picasso 1942), or in running text: Picasso’s *Bull’s Head* (1942, Musée Picasso Paris)
```
- A photograph in an archive with only a catalog caption: the caption is a **description**, roman, not converted to headline style; mark it as taken from the catalog with `[ ]` if useful. A well-known title (e.g., *Migrant Mother*) is italicized but must belong to the exact item cited.
- Artwork reproduced as a numbered illustration in a book: cite the book with `fig.`/`plate` (§14.57). Wall text in a museum: credit the museum in the text or note.
- A **citation is not a caption or credit line**. If the user needs a caption or credit for an image placed in their own work (e.g., `Courtesy of …`, license such as CC BY 4.0), say so and give a credit line separately (CMOS chapter 3).
- Artist names with particles: see section 3 (e.g., Vincent van Gogh; if unsure between `Gogh, Vincent van` and `Van Gogh, Vincent`, follow Merriam-Webster and say so in the notes).
- AI-generated images: see section 8.

## 6b. Software, apps and code repositories (§14.169, §8.155–8.156, §8.192, §14.157)

Software and apps are usually cited in the text or notes only. Give the **version number** and **release date**, and the platform or operating system if relevant. If a bibliography entry is included (e.g., a separate section for software or games, §13.67), list it under the **publisher or developer**. Program names roman; game titles italic.
```
N:  Microsoft Word for Microsoft 365 for Windows, v. 2306, build 16.0.16529.20226, released August 8, 2023.
N:  *Angry Birds Transformers*, v. 2.24.0, Rovio Entertainment, released June 28, 2023, Android 4.4 or later.
B:  Rovio Entertainment. *Angry Birds Transformers*. V. 2.24.0. Released June 28, 2023. Android 4.4 or later.
RL: Rovio Entertainment. 2023. *Angry Birds Transformers*. V. 2.24.0. Released June 28. Android 4.4 or later.   [derived]
T:  (Rovio Entertainment 2023)   [derived]
```

**Code repositories (GitHub, GitLab, Codeberg)** [derived from §14.169 and §14.157; CMOS has no repository example]:
- Treat the repository as software: name (roman), version (release tag), developer or maintainer (person, organization, or "the … developers" as the project names itself), release date, platform (`GitHub`), URL.
- If a specific state of the code matters, give the release tag or the **commit hash** (first 7 characters) and its date; for a single file, the path plus commit.
- **DOI before URL:** if the release is archived with a DOI (Zenodo, Software Heritage, figshare), give the DOI. Software and datasets with their own DOIs belong in the bibliography/reference list (§14.157).
- **Check `CITATION.cff`** (or a "Cite this repository" box, README "Citation" section). If it names a `preferred-citation` (often a paper), give that citation too and say why.
- No release and no version: commit hash and date; otherwise access date.
```
N:  Scikit-learn, v. 1.9.1, scikit-learn developers, released September 10, 2026, GitHub, https://github.com/scikit-learn/scikit-learn.
N:  Scikit-learn, commit [hash], [date], file sklearn/linear_model/_ridge.py, GitHub, https://github.com/scikit-learn/scikit-learn/blob/[hash]/sklearn/linear_model/_ridge.py.   [pattern]
B:  Scikit-learn Developers. Scikit-learn. V. 1.9.1. Released September 10, 2026. GitHub. https://github.com/scikit-learn/scikit-learn.
RL: Scikit-learn Developers. 2026. Scikit-learn. V. 1.9.1. Released September 10. GitHub. https://github.com/scikit-learn/scikit-learn.
T:  (Scikit-learn Developers 2026)
Preferred citation from CITATION.cff:
B:  Pedregosa, Fabian, Gaël Varoquaux, Alexandre Gramfort, et al. “Scikit-learn: Machine Learning in Python.” *Journal of Machine Learning Research* 12 (2011): 2825–30. https://jmlr.csail.mit.edu/papers/v12/pedregosa11a.html.
```

**AI programs used as tools** (not quoting their output): cite as software and offer a disclosure sentence (§14.112), e.g.
```
N:  Claude Code, v. [version?], Anthropic, released [date?].
Text: Interview transcripts were coded with the help of Claude Code (v. […], Anthropic); all codes were checked manually.
```

## 7. Primary sources and archival material (LOC + CMOS 18 §14.119–14.135, 14.163–14.167)

Record (LOC checklist): creator with role, title or description, format word (Photograph, Map, Letter, Sound recording, Film), date and place of creation, collection, repository, call number/box/folder, URL. Put details taken from the catalog record rather than the object itself in `[ ]`.

Rules:
- **Note:** the specific item first, then box/folder/call number, collection, repository, place, URL if any.
- **Bibliography:** the **collection** (or creator/repository); the individual item only if it is the only one cited from that collection.
- Letters: descriptive title in roman, `Sender to Recipient, date`. Diary: `diary entry, date`. Private ownership: `in author’s possession` / `private collection`.
- Real titles of photographs, artworks, maps known by a formal title, films, albums, books: italics (§8.200, §14.133, §14.135); songs and other parts: quotation marks. Descriptive titles and catalog captions roman.
- Access date only if the object has no date (CMOS); do **not** adopt LOC peculiarities (access date in parentheses at the end, file formats like "RealMedia", "c." instead of "ca.").
- Artworks/museum objects: see section 6a (artist, *Title*, date, medium, dimensions, museum, place, object number, URL).
- Inaccessible unpublished manuscripts: no bibliography entry.

```
Archival letter
N:  James Oglethorpe to the Trustees, 13 January 1733, Phillipps Collection of Egmont Manuscripts, 14200:13, University of Georgia Library.
B:  Egmont Manuscripts. Phillipps Collection. University of Georgia Library.

Letter in a digital collection (LOC)
N:  Helen Keller to John Hitz, August 29, 1893, Alexander Graham Bell Family Papers, Library of Congress, Washington, DC, https://www.loc.gov/item/magbellbib004020.
SN: Keller to Hitz, August 29, 1893.
B:  Alexander Graham Bell Family Papers, 1862–1939. Library of Congress, Washington, DC.

Photograph (LOC)
N:  Thomas E. Askew, [four African American women seated on steps of building at Atlanta University, Georgia], photograph, Atlanta, ca. 1899–1900, African American Photographs Assembled for 1900 Paris Exposition, Library of Congress, https://www.loc.gov/item/95507126/.
B:  African American Photographs Assembled for 1900 Paris Exposition. Prints and Photographs Division, Library of Congress, Washington, DC.
(The LOC title is a cataloger's description, so roman in brackets, not quotation marks; a real photo title would be italic, §8.200.)

Map
N:  Jehudi Ashmun, *Map of the West Coast of Africa from Sierra Leone to Cape Palmas, Including the Colony of Liberia* (Philadelphia: A. Finley, 1830), map, Library of Congress, https://www.loc.gov/item/96680499/.

Historical newspaper (Chronicling America): like a newspaper, database/URL at the end
N:  “Services Plan to Aid Returned Men in Securing Jobs,” *Stars and Stripes*, December 13, 1918, Chronicling America, Library of Congress, https://….

Sound recording / field recording
N:  Thomas Mann, performer, “Haste to the Wedding,” sound recording, Ortonville, IA, July 1937, recorded by Sidney Robertson Cowell, California Gold: Northern California Folk Music from the Thirties, Library of Congress, https://….

Oral history
N:  Gwendolyn M. Patton, oral history interview by Joseph Mosnier, Montgomery, AL, June 1, 2011, video, Civil Rights History Project, Library of Congress, https://www.loc.gov/item/afc2010039_crhp0020/.

Early film
N:  *Bargain Day, Fourteenth Street, New York*, photographed by Frederick S. Armitage (American Mutoscope and Biograph, 1905), 35 mm film, Early Motion Pictures, 1897–1920, Library of Congress, https://www.loc.gov/item/00694373/.

Government document
N:  US Congress, House, *Enlargement of the Capitol Grounds*, … (Government Printing Office, 1926), page.
B:  US Congress. House. *Enlargement of the Capitol Grounds*. … Government Printing Office, 1926.
```

The LOC examples are rendered here in CMOS 18 form (a synthesis, not LOC wording). **Author-date for archival material** (§14.128): the reference list gives the **collection**, with no year and no `n.d.`; dates of individual items go in the running text, and the parenthetical reference names the collection (with folder if needed).
```
RL: Egmont Manuscripts. Phillipps Collection. University of Georgia Library.
RL: Kallen, Horace. Papers. YIVO Institute for Jewish Research, New York.
T:  Oglethorpe wrote to the trustees on January 13, 1733 (Egmont Manuscripts), to say …
T:  Alvin Johnson, in a memorandum prepared sometime in 1937 (Kallen Papers, file 36), observed that …
```
If only one item from the collection is mentioned in the text, the entry may begin with the writer's name, then `n.d.` if appropriate:
```
RL: Dinkel, Joseph. n.d. Description of Louis Agassiz written at the request of Elizabeth Cary Agassiz. Louis Agassiz Papers. Houghton Library, Harvard University.
T:  (Dinkel, n.d.)
```
Alternatively, the collection may be cited in a note instead of the reference list; then no parenthetical reference is needed (§14.128, §13.128). Details taken from the catalog rather than the object go in `[ ]` (e.g., `[clipping from *Daily National Intelligencer*, August 23, 1862]`).

## 8. AI-generated content (CMOS 18 §14.112 + BUP guidance)

This section is for **content** generated by AI (quoted or paraphrased text, images). For an AI program used only as a tool, see section 6b.

Rules (checked against the printed 18th edition, §14.112):
- **Disclose use (CMOS):** an author who relied on a chatbot or similar AI tool must make clear how the tool was used, in the text or in a preface or similar. When citing AI, offer to draft such a sentence or paragraph.
- **Cite specific content where it occurs**, quoted or paraphrased, in the text or in a note.
- **Usually no bibliography/reference list entry** (like personal communications §14.111 and social media posts §14.106). If one is included for any reason, list it under the **publisher or developer** (OpenAI, Anthropic, Google), not the tool, and only with a **publicly available URL** (§14.104). Without a public link: no entry.
- The tool (e.g., ChatGPT) counts as the author of the content "though not in the traditional sense"; the developer is the publisher. The URL points to a publicly archived copy of the conversation (§13.6, §13.17).
- Give: tool + **version number**, developer, **date the content was generated**, link if any. The prompt may be added to the note if it is not in the text; several prompts (an extended conversation) may be summarized.
- **Edited or adapted output** must be acknowledged in the text or the note: `edited for style and accuracy` (CMOS); BUP alternatively marks changes as in quotations with `[ ]` and `…`.
- AI is never an author in the bibliographic sense. For publications with Berlin Universities Publishing (BUP), the **disclosure** goes in the methods section or introduction: what (which parts), with what (tool, provider, model), when (date, version), how (prompt, settings; long transcripts in an appendix). Spell checkers, reference managers, translation tools: a general statement is recommended.

```
Text: The following recipe for pizza dough was generated on December 9, 2023, by ChatGPT-3.5.
N:  Text generated by ChatGPT-3.5, OpenAI, December 9, 2023, https://chat.openai.com/share/90b8137d-ff1c-4c0c-b123-2868623c4ae2.
N:  Response to “Explain how to make pizza dough from common household ingredients,” ChatGPT-3.5, OpenAI, December 9, 2023, edited for style and accuracy.
B:  Google. Response to “How many copyeditors does it take to fix a book-length manuscript?” Gemini 1.0, February 10, 2024. https://g.co/gemini/share/cccc26abdc19.
    (without a public link: no entry)
SN: ChatGPT-3.5, response, December 9, 2023.   [derived; no CMOS example]
T:  (ChatGPT-3.5, December 9, 2023)   [derived from §14.111 author-date personal communications; no CMOS example]
RL: OpenAI. 2023. Response to “Explain how to make pizza dough from common household ingredients.” ChatGPT-3.5, December 9. https://chat.openai.com/share/….   [derived; not an official CMOS example]
Image: Image generated by Microsoft Bing Image Creator, DALL-E 3, August 26, 2024, from the prompt “…”.   [from a university library guide (McMaster), not in the printed manual]
```
The examples labeled N and B (and the text example) are the ones printed in §14.112.

BUP variant (when the user writes for Berlin Universities Publishing, in German), normalized:
```
N (DE): Antwort von ChatGPT auf den Prompt „…“, OpenAI, 7. März 2024.
B (DE): ChatGPT. Antwort auf den Prompt „…“. OpenAI, 7. März 2024. https://chat.openai.com/share/….
T (DE): (ChatGPT, 7. März 2024)
```
Keep the prompt in its original language.

## 9. Variants and switches

- **Default:** CMOS 18. On request, **17th edition**: place of publication `City: Publisher`; journals with month/season `(Spring 2017)`; et al. in notes/text only from 4 persons; bibliography lists all up to 10, from 11 the first seven + et al.; repeated names with `———.`; chapter page range required; repeat the year with day-specific dates in the reference list (`March 8, 2017`).
- **German-language paper:** the structure stays Chicago; localize on request. This is a common adaptation, not a CMOS rule; label it as such. Do not convert German titles to English capitalization (sentence style of the original language, §14.98).
  - `Hg.` instead of `ed./eds.`, `herausgegeben von` instead of `edited by`, `übersetzt von` instead of `translated by`, `Diss.`, `Ebd.` instead of `Ibid.`
  - Issue: `H. 3` instead of `no. 3`; without a month also `30 (2): 17–49`.
  - No comma before "und" with several names: `Lazardig, Jan, Viktoria Tkaczyk und Matthias Warstat.`
  - Access date: `aufgerufen am 1. Mai 2017` (Cologne: "Aufgerufen am"; Scribbr: "Zugriff"). Date `7. März 2024` or `07.03.2024`, consistent within a paper.
  - Quotation marks „…“ and ‚…‘; in English-language papers “…”.
  - `in Vorbereitung` instead of `forthcoming`, `im Druck` instead of `in press`.
- **Profile "Köln MeKuTh"** (Institute for Media Culture and Theatre, University of Cologne, as of 2019): author-date only; footnotes only for comments; place of publication `Place: Publisher`; in text `(Lastname Year, page)`, same source again only `(page)` or `(ebd.)`; secondary citation `(Butler 2004, 5, zit. nach Beil 2013, 123)`; online sources **always** with publication and access date; objects of analysis (film, series, game, comic, staging) in a separate **media list**, e.g., `*Blade Runner*. USA/UK/HK 1982. R: Ridley Scott. Final-Cut, DVD Warner, D 2007.`; timecode in text `(00:59:23–01:01:06)`.
- **Profile "Religionswissenschaft"** (Department of the Study of Religions, Cologne): prefers footnotes with a full citation in bibliography form with the year after the name, page at the end with `S.`: `Otto, Rudolf. 1991. *Das Heilige: Über das Irrationale …* München: C. H. Beck. S. 65.`; article titles without quotation marks; `S. 0–0` before place/publisher for chapters; second given name abbreviated; page ranges may be abbreviated (`S. 102–15`); parenthetical reference before the sentence period.
- **Other university style guides** (e.g., Western Sydney, CIT): often 17th edition with place of publication and `Ibid.`; if in doubt, ask which edition is required.
- **Sorting a bibliography/reference list:** alphabetically by the first element (last name, corporate author, or title ignoring an initial article); same author in author-date by year, same year `2016a`, `2016b`.

## 10. Self-check before output

- Only the first name inverted? Comma before `and` with names in the bibliography (`Grazer, Brian, and Charles Fishman.`)?
- Note: commas and parentheses; bibliography: periods, no parentheses around the publisher?
- Italics vs. quotation marks correct, punctuation inside quotation marks?
- et al. threshold (3+ in notes/text; 7+ in the bibliography)?
- DOI as https://doi.org/…? Access date only when there is no date?
- No place of publication (except before 1900 or by institutional requirement)? Issue number for journals present?
- Reference list: year **not** repeated with day-specific dates (`March 8.`), journal issue in parentheses (`127 (6):`), no chapter pages?
- Initials with spaces (`J. S. Bach`)? Name particles placed correctly?
- Page ranges abbreviated the Chicago way (`357–62`, `101–8`, `1496–500`)?
- `ed.` only for a genuinely new edition, not for a mere reprint?
- Institutional profile or edition (17th/18th) named? Then apply its rules instead of the defaults.
- Photo and artwork titles italic, catalog descriptions roman (no quotation marks)?
- Software: version, release date, platform; under the developer; program roman, game italic? GitHub: tag/commit, DOI if any, `CITATION.cff` checked?
- AI: content (section 8) or tool (section 6b)?
- Social media: post text up to 280 characters with emojis, platform as it was then ("Twitter (now X)"), deleted posts marked?
- Online video: speaker first, `posted … by [channel]`, duration as `min., sec.`?
- No `s.v.` (CMOS 18)?
- Placeholders instead of invented details, open questions at the end?
