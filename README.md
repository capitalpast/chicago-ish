# Chicago-ish – Chicago-style citations for Claude

*Independent project, not affiliated with or endorsed by the University of Chicago Press.*

A Claude skill that turns a pasted **file, online address, photo/screenshot or copied text** into correct **Chicago-style citations**, following the rules of *The Chicago Manual of Style*, 18th edition:

- **Notes-bibliography:** full note, short note, bibliography entry
- **Author-date:** in-text citation, reference list entry

It covers books, edited volumes, chapters, translations, ebooks and audiobooks, multivolume works, introductions and forewords, published letters, exhibition catalogs, journal, newspaper and magazine articles (including article numbers, forthcoming and ahead-of-print articles, special issues, supplements, installments and new series), letters to the editor, press releases, reviews, interviews, podcasts, theses and dissertations, working papers and preprints, online pages, blogs, videos, films and streaming, music (recordings, scores, operas, songs and instrumental works), social media, personal communications, reference works, the Bible and other sacred texts, classical texts, fragments and inscriptions, knowledge shared by Indigenous Elders and Knowledge Keepers, patents, standards, datasets, software and code repositories, primary sources and archival material (letters, photographs, maps including online maps, sound recordings, films, historical newspapers, government and international documents), and AI-generated content. For legal sources it points to the legal citation guides that Chicago recommends and shows their basic patterns. Special cases of names are covered: works without an author, pseudonyms, persons known by one name, earlier names, shared family names, Jr./III, Portuguese compound surnames and name order in Burmese, Hungarian, Indonesian, Thai and Vietnamese. It also shows how citations are used in the text: several sources in one note or parenthesis, “see” and “cf.”, the author named in the running text, notes as locators and short notes for edited volumes. Titles in other languages and scripts get translated titles and a consistent transliteration.

## Getting started

Add Chicago-ish from the plugin directory in Claude. The skill is then used automatically whenever you ask Claude to cite a source.

## Usage

Give Claude a source, for example:

- "Cite this article" plus its DOI
- a photo of a book's title page plus "page 45"
- a PDF file
- a copied archival catalog record

Options you can add: "note only", "author-date only", "17th edition", "German-language paper", "for BUP" (Berlin Universities Publishing, with an AI disclosure paragraph), "sorted bibliography".

Example output for a journal article:

- Note: Jonas Ehrenberg, “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s,” *Journal of Coastal Histories* 24, no. 3 (2020): 207.
- Short note: Ehrenberg, “Salt Money,” 211–12.
- Bibliography: Ehrenberg, Jonas. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” *Journal of Coastal Histories* 24, no. 3 (2020): 201–19.
- In text: (Ehrenberg 2020, 207)
- Reference list: Ehrenberg, Jonas. 2020. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” *Journal of Coastal Histories* 24 (3): 201–19.

(An invented example source.)

Missing details are never invented: the skill inserts visible placeholders such as [page?] and asks for them.

## What the plugin does

The plugin contains one skill (written instructions for Claude) and nothing else that runs. It sends nothing anywhere by itself. When you give it an online address, DOI or ISBN, Claude may open that page or a library catalog with its normal web tools to complete the citation.

## Sources

1. The Chicago Manual of Style – Citation Quick Guide (official site of the manual)
2. Library of Congress – Citing Primary Sources, Chicago
3. Berlin Universities Publishing – AI guidance, Chicago

The same rules, with invented examples, are set out in the Chicago-ish rulebook (German and English, PDF), published with the promo page of the project.

## Checked against the 18th edition

Examples are set between angle brackets ⟨ ⟩; the brackets are not part of the citation.

The official CMOS Quick Guide pages for the 18th edition are behind a login, so the core rules were checked directly against the printed 18th edition (December 2026). Version 1.8.0 adds a complete review of chapters 13 and 14 and of the name rules in chapters 8 and 15:

| Rule | Result | CMOS 18 |
|---|---|---|
| Place of publication omitted | confirmed; before 1900 place and year instead of the publisher (⟨Boston, 1868⟩) | §13.22, §14.30–14.31 |
| Publisher names | shortened: no ⟨Inc.⟩, ⟨LLC⟩, ⟨& Co.⟩; ⟨Press⟩ kept for university presses; ⟨and⟩/⟨&⟩ as on the title page; capitalization as in the source, full capitals in title case; imprint without its parent company | §14.33–14.35, §14.37 |
| et al. from 3 persons in notes/text; bibliography lists up to 6, from 7 the first three + et al. | confirmed | §13.23, §13.107 |
| Comma before "et al." in the bibliography | confirmed (⟨Moriyama, Aiko, Teodor Halvorsen, Ruth Okafor, et al.⟩) | §13.23, §14.71 |
| Month/season for journals may be omitted | confirmed | §13.26 |
| Chapter page range no longer needed in the bibliography; no pages in the reference list | confirmed | §13.25, §13.106, §13.109 |
| Journal in the reference list | ⟨127 (6): 1818–59⟩, with month ⟨17 (October): 108–13⟩ | §13.110, §14.70 |
| Year with day-specific dates in the reference list | not repeated (⟨Northfield Courier, August 2.⟩) | §14.87 |
| Repeated names spelled out instead of a 3-em dash | confirmed | §13.113 |
| Abbreviating page ranges | ⟨2397–403⟩, ⟨13995–4007⟩ | §9.63, §9.64 |
| Names with particles | follow the person's usage and a biographical dictionary (⟨Brink, Hanna van den⟩, ⟨La Salle, Yvonne de⟩); surname alone: French ⟨de⟩, German, Spanish particles usually dropped, French ⟨d’⟩ and ⟨du⟩ kept, Dutch kept and capitalized (⟨Van den Brink⟩); compound surnames inverted as a whole | §8.5, §8.7–8.12, §15.79–15.80 |
| New edition vs. reprint | "Revised and Enlarged" becomes just ⟨2nd ed.⟩ | §1.28, §14.15 |
| Reprint by another publisher | ⟨(Pell & Sons, 1961; repr., Brightwater Books, 2004)⟩; reference list ⟨(1961) 2004⟩ | §14.16 |
| Series titles | roman, title case, number without a comma | §14.25 |
| Site names | roman; italic only when equivalent to a book or periodical; blogs italic | §14.103 |
| Archival material in author-date | collection **without a year**, dates in the running text | §14.128 |
| Day-month-year dates for archival material | acceptable if consistent | §14.122 |
| AI-generated content | disclose how the tool was used; cite in text or note; bibliography only under the developer with a public online address; version and date required; edits acknowledged | §14.112 |
| Artworks and photographs | titles italic (also photographs), descriptions roman; medium, dimensions, museum, object number, online address | §8.200, §14.133 |
| Software and apps | version, release date, platform; bibliography under the developer; programs roman, video games italic, board and card games roman | §14.169, §8.156, §8.192 |
| Social media | post text up to 280 characters with emojis; "Twitter (now X)"; replies, deleted posts; reference list form | §14.106 |
| Online video | speaker first, ⟨posted … by [channel]⟩, duration ⟨9 min., 15 sec.⟩ | §14.167 |
| Reference works | no more ⟨s.v.⟩; ⟨under⟩ in print, entry title online; well-known works in notes, in author-date in the text, never in the bibliography | §14.130–14.131, §13.128 |
| Unpublished interviews | ⟨in discussion with the author⟩; anonymized interviews explained once | §14.108–14.109 |
| Dissertations, working papers | thesis details in parentheses in the note; working papers like dissertations | §14.113, §14.116 |
| Lectures, papers, unpublished manuscripts | details **no longer in parentheses** | §14.114–14.115 |
| Bible and sacred texts | book, chapter:verse, version; no page numbers, usually no bibliography entry | §14.138–14.141 |
| Classical and classic English texts | standard divisions, no page numbers; edition or translation at first citation | §14.142–14.146, §14.153–14.154 |
| Datasets | title, version, repository, date, DOI; own entry if it has a DOI; ⟨n.d.⟩ plus access date | §14.157 |
| Patents and standards | patent under the inventors, year repeated in the reference list; standards under the organization | §14.158–14.159 |
| Film and streaming | streaming service at the end; language and subtitles | §14.165 |
| Podcasts | like television episodes: host, podcast title, ⟨podcast⟩, episode | §14.168 |
| Legal sources | refer to a legal citation guide (Bluebook, ALWD) | §14.170–14.171 |
| Title punctuation | no colon after a title ending in ⟨?⟩ or ⟨!⟩; a second subtitle after a semicolon | §13.92, §13.98 |
| Titles in other languages | sentence case, initial article kept; English translation in brackets; transliteration | §13.100–13.101 |
| Page references | exact range instead of ⟨f.⟩/⟨ff.⟩; ⟨ff.⟩ and ⟨passim⟩ only as a last resort | §14.48 |
| Multivolume works, introductions, published letters | ⟨2 vols.⟩, ⟨2:143⟩; ⟨introduction to …, by …⟩; letters cited to the collection | §14.12–14.13, §14.19–14.22 |
| Audiobooks | narrator, time stamp in the note, duration in the bibliography | §14.58 |
| Article numbers, forthcoming articles, preprints | e-locator instead of pages; ⟨ahead of print⟩; ⟨forthcoming⟩ in place of the year; ⟨preprint⟩ with the server | §14.71, §14.75–14.76 |
| Newspapers | letters to the editor and reader comments described generically; press releases with ⟨news release⟩ | §14.92–14.98 |
| Exhibition catalogs, maps | ⟨exh. cat.⟩; online maps with a description in roman and an access date | §14.134–14.135 |
| Indigenous sources | Elders and Knowledge Keepers with nation, territory, topic and date, not as a mere personal communication | §14.136–14.137 |
| Fragments, inscriptions, papyri | ⟨frag. 12⟩ plus editor; inscriptions with Arabic numerals, edition as a superscript (⟨*IG* 2².3274⟩); papyri by document number only (⟨POxy. 1485⟩) | §14.148–14.150 |
| Archives, international documents | ⟨fol. 12r⟩, repository abbreviations; UN documents by symbol or resolution number | §14.205–14.207 |
| Titles within titles | a title normally italicized within an italic title goes in quotation marks; species names stay italic | §13.96–13.97 |
| Musical works | operas italic, songs in quotation marks, generic titles (⟨Symphony No. 2 in D Minor, op. 31⟩) roman | §8.196–8.198 |
| Special cases of names | same family name repeated; no author: title first; ⟨[pseud.]⟩; persons known by one name; organization as author and publisher | §13.78–13.86 |
| Special forms of journals | no space in ⟨15:62⟩; special issues, supplements (⟨S31–S48⟩), installments, ⟨n.s.⟩ / ⟨2nd ser.⟩ | §14.74, §14.77–14.79, §14.83 |
| Legal-style citations | case names roman in the full note citation, italic in the text; legal sources outside the reference list in author-date | §14.172–14.173 |
| Short titles | initial article usually dropped from longer English titles; in other languages never a word that governs a case ending (German ⟨*Das stille Ufer*⟩, not ⟨*Stille Ufer*⟩); titles of four words or fewer seldom shortened | §13.36 |
| Short notes | ⟨ed.⟩ and ⟨trans.⟩ omitted | §13.35 |
| Several sources, see/cf. | semicolons in one note; same author's next work without the name; ⟨see⟩/⟨cf.⟩ roman, ⟨cf.⟩ only for “compare” | §13.37, §13.45, §13.61 |
| Author-date in the text | author named in the text with the year right after the name, also in the possessive; several works in one parenthesis; ⟨see also⟩ last | §13.119, §13.124 |
| Contributors | ⟨trans. and ed.⟩ for one person; ⟨with⟩, ⟨as told to⟩; chapter in a single-author book without ⟨ed.⟩ | §14.6–14.8 |
| Notes as locators | ⟨192n23⟩, ⟨201nn16–17⟩, ⟨vii n3⟩ | §14.56 |
| Newspapers in print, unsigned articles | edition, section, ⟨p. 3⟩; note begins with the headline, bibliography under the paper | §14.89, §14.97 |
| Web: abbreviations, archives, blogs | ⟨NPA (Northfield Port Authority). 2026.⟩ / ⟨(NPA 2026)⟩; ⟨archived [date], at …⟩, ⟨(site discontinued)⟩; blogs of larger publications | §14.104–14.105 |
| Wills | ⟨will dated …, proved …⟩ with the registry | §14.118 |
| Legal sources beyond the basics | Supreme Court and federal courts, executive orders and proclamations, treaties; international courts with the same elements, details from the Bluebook | §14.177–14.181, §14.190–14.191, §14.206 |
| Compilers | ⟨comp.⟩ / ⟨compiled by⟩ like ⟨ed.⟩ | §14.6 |
| Names in other traditions | Portuguese under the last element (Filho, Neto stay with it); Burmese not inverted; Hungarian inverted; Indonesian varies; Thai under the given name; Vietnamese under the last given name; Icelandic and Ethiopian patronymics not inverted (family names and Western usage inverted); Malay and Tibetan names not inverted; current name instead of a deadname | §13.84, §15.84–15.94 |
| Two publishers | copublication with a semicolon; special academic imprints as on the title page, usually with a slash; ⟨Published by the author⟩, ⟨pub. by author⟩ in notes | §14.36, §14.38–14.39 |
| Theses | ⟨master’s thesis⟩ spelled out; database number in parentheses; German variant ⟨Diss.⟩, ⟨Habil.⟩, ⟨Masterarbeit⟩ | §14.113 |
| Newspapers in the bibliography | period before the edition (⟨August 2, 2024. Final Edition.⟩); time stamp for updated stories | §14.89 |
| Several chapters from one edited volume | cross-reference to the editor in the bibliography; only the volume in the reference list | §14.10 |
| Author-date special cases | title instead of a missing author in the text citation; ambiguous et al. of the same year; only the page for repeated references; ⟨n.d.-a⟩ | §13.114, §13.121, §13.123, §13.125 |
| Arabic names | ⟨Ibn⟩, ⟨Abu⟩, ⟨Abd⟩ part of the surname; ⟨al-⟩ kept in the short form, placed after the name for sorting | §8.15, §15.83 |
| Titles with ⟨?⟩ or ⟨!⟩ in quotation marks | colon before the subtitle stays; generic subtitle ⟨A Novel⟩ may go | §13.91, §13.98 |
| Lines, guessed dates, Jr. inverted | ⟨lines⟩ not ⟨ll.⟩; ⟨[1844?]⟩; ⟨Pike, Samuel, Jr.⟩ | §14.44, §14.55, §15.49 |
| Book-length works in collections | a novel or play in a collected edition may keep its italics | §14.11 |
| Microform, early printed books | format after the publication details (⟨Microfilm.⟩, ⟨microfiche, p. 67, 3C12⟩); signatures without ⟨sig.⟩ (⟨G6v⟩); ⟨now declassified and available at⟩ | §14.16–14.17, §14.53–14.54 |
| Nobility and offices | princes under the given name, peers under the title (⟨Greystone, 4th Earl of (Henry Ashcombe)⟩); popes under the papal name | §15.45–15.46 |

Short notes and author-date forms for AI content have no example in the manual; the skill marks them as derived. The same applies to code repositories (GitHub), social media profiles, the long form for documents of international organizations, board games, standard editions such as Kant's A/B pagination, bibliography forms for podcasts, author-date forms for software, artworks and audiobooks, and dropping the final period of a quoted post. Derived as well: comics and comic strips, zines and unpaginated works, facsimiles, columns, dates in other calendars, retracted articles, open peer review, public chat servers and closed platforms, customer reviews, charters known through regesta, cuneiform tablets, trial transcripts, German authority decisions, lecture slides, statistics portals, objects that are not artworks (buildings, typefaces, coins, stamps), game expansions and cards, AI output without a stated model, AI audio and video, manipulated media, Icelandic and Ethiopian names, and German legal and parliamentary patterns.

## Contents

The plugin consists of one skill, the citation rules with patterns and workflow, plus the plugin description and icon.

## Privacy

Chicago-ish is a skill: plain instructions for Claude, with no program code, no server, no connectors and no tracking. It processes only the sources you give Claude in your conversation (text, files, online addresses, images), and only to build the citation you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give an online address, DOI or ISBN, Claude may look it up with its normal web tools, as it would without the plugin. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use.

Questions: open an issue in this repository on GitHub.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by the University of Chicago Press or *The Chicago Manual of Style*. "The Chicago Manual of Style" and "Chicago" as a style name are used only to describe the citation style the plugin follows. The plugin contains no text from the manual: the rules are summarized in our own words with paragraph references, and all example citations are invented (persons, works, publishers, DOIs and online addresses). For authoritative guidance, consult the manual itself.

Citations generated with this plugin can contain errors. Check them against the source and any requirements of your institution or publisher.

## License

MIT.
