# Chicago-ish – Chicago-style citations for Claude

*Independent project, not affiliated with or endorsed by the University of Chicago Press.*

A Claude skill that turns a pasted **file, online address, photo/screenshot or copied text** into correct **Chicago-style citations**, following the rules of *The Chicago Manual of Style*, 18th edition:

- **Notes-bibliography:** full note, short note, bibliography entry
- **Author-date:** in-text citation, reference list entry

It covers books, edited volumes, chapters, translations, ebooks and audiobooks, multivolume works, introductions and forewords, published letters, exhibition catalogs, journal, newspaper and magazine articles (including article numbers, forthcoming and ahead-of-print articles, special issues, supplements, installments and new series), letters to the editor, press releases, reviews, interviews, podcasts, theses and dissertations, working papers and preprints, online pages, blogs, videos, films and streaming, music (recordings, scores, operas, songs and instrumental works), social media, personal communications, reference works, the Bible and other sacred texts, classical texts, fragments and inscriptions, knowledge shared by Indigenous Elders and Knowledge Keepers, patents, standards, datasets, software and code repositories, primary sources and archival material (letters, photographs, maps including online maps, sound recordings, films, historical newspapers, government and international documents), and AI-generated content. For legal sources it points to the legal citation guides that Chicago recommends and shows their basic patterns. Special cases of names are covered: works without an author, pseudonyms, persons known by one name, shared family names and Jr./III. Titles in other languages and scripts get translated titles and a consistent transliteration.

## Getting started

**Claude directory:** once listed, add Chicago-ish from the plugin directory in Claude.

**Claude Code:** add this repository, `capitalpast/chicago-ish`, as a plugin marketplace and choose the plugin `chicago-ish` from it, as described in Claude Code's plugin documentation. The skill is then available as `/chicago-ish:cite` and is also used automatically whenever you ask Claude to cite a source. Updates arrive through the marketplace.

**Claude (claude.ai / desktop app) without the directory:** add the folder `skills/cite/` as a skill under *Settings → Skills*, or paste the contents of `SKILL.md` into a Claude project's instructions.

## Usage

Give Claude a source, for example:

- "Cite this: DOI 10.5555/rme.2023.0412"
- a photo of a book's title page plus "page 45"
- a PDF file
- a copied archival catalog record

Options you can add: "note only", "author-date only", "17th edition", "German-language paper", "for BUP" (Berlin Universities Publishing, with an AI disclosure paragraph), "sorted bibliography".

Example output for a journal article:

```
Note:           Jonas Ehrenberg, “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s,” Journal of Coastal Histories 24, no. 3 (2020): 207.
Short note:     Ehrenberg, “Salt Money,” 211–12.
Bibliography:   Ehrenberg, Jonas. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” Journal of Coastal Histories 24, no. 3 (2020): 201–19.
In text:        (Ehrenberg 2020, 207)
Reference list: Ehrenberg, Jonas. 2020. “Why ‘Salt Money’ Mattered: Coastal Credit in the 1820s.” Journal of Coastal Histories 24 (3): 201–19.
```

(An invented example source.)

Missing details are never invented: the skill inserts visible placeholders such as `[page?]` and asks for them.

## What the plugin does

The plugin contains one skill (instructions for Claude) and no code, hooks or MCP servers. It sends nothing anywhere by itself. When you give it an online address, DOI or ISBN, Claude may open that page or a library catalog with its normal web tools to complete the citation.

## Sources

1. The Chicago Manual of Style – Citation Quick Guide (official site of the manual)
2. Library of Congress – Citing Primary Sources, Chicago
3. Berlin Universities Publishing – AI guidance, Chicago

The same rules, with invented examples, are set out in the Chicago-ish rulebook (German and English, PDF), published with the promo page in the companion repository capitalpast/chicago-ish-site on GitHub.

## Checked against the 18th edition

The official CMOS Quick Guide pages for the 18th edition are behind a login, so the core rules were checked directly against the printed 18th edition (December 2026):

| Rule | Result | CMOS 18 |
|---|---|---|
| Place of publication omitted | confirmed | §13.22, §14.30 |
| et al. from 3 persons in notes/text; bibliography lists up to 6, from 7 the first three + et al. | confirmed | §13.23, §13.107 |
| Comma before "et al." in the bibliography | confirmed (`Moriyama, Aiko, Teodor Halvorsen, Ruth Okafor, et al.`) | §14.85 |
| Month/season for journals may be omitted | confirmed | §13.26 |
| Chapter page range no longer needed in the bibliography; no pages in the reference list | confirmed | §13.25, §13.106, §13.109 |
| Journal in the reference list | `127 (6): 1818–59`, with month `17 (October): 108–13` | §13.110, §13.112 |
| Year with day-specific dates in the reference list | not repeated (`Northfield Courier, August 2.`) | §14.87 |
| Repeated names spelled out instead of a 3-em dash | confirmed | §13.113 |
| Abbreviating page ranges | `2397–403`, `13995–4007` | §9.63, §9.64 |
| Names with particles | follow the person's usage and a biographical dictionary (`Brink, Hanna van den`, `La Salle, Yvonne de`); surname alone: French, German, Spanish particles usually dropped, Dutch kept and capitalized (`Van den Brink`); compound surnames inverted as a whole | §8.5, §8.8–8.12, §15.79 |
| New edition vs. reprint | "Revised and Enlarged" becomes just `2nd ed.` | §1.28, §14.15 |
| Reprint by another publisher | `(Pell & Sons, 1961; repr., Brightwater Books, 2004)`; reference list `(1961) 2004` | §14.16 |
| Series titles | roman, title case, number without a comma | §14.25 |
| Site names | roman; italic only when equivalent to a book or periodical; blogs italic | §14.103 |
| Archival material in author-date | collection **without a year**, dates in the running text | §14.128 |
| Day-month-year dates for archival material | acceptable if consistent | §14.122 |
| AI-generated content | disclose how the tool was used; cite in text or note; bibliography only under the developer with a public online address; version and date required; edits acknowledged | §14.112 |
| Artworks and photographs | titles italic (also photographs), descriptions roman; medium, dimensions, museum, object number, online address | §8.200, §14.133 |
| Software and apps | version, release date, platform; bibliography under the developer; programs roman, video games italic, board and card games roman | §14.169, §8.156, §8.192 |
| Social media | post text up to 280 characters with emojis; "Twitter (now X)"; replies, deleted posts; reference list form | §14.106 |
| Online video | speaker first, `posted … by [channel]`, duration `9 min., 15 sec.` | §14.167 |
| Reference works | no more `s.v.`; `under` in print, entry title online | §14.130–14.131 |
| Unpublished interviews | `in discussion with the author`; anonymized interviews explained once | §14.108–14.109 |
| Dissertations, working papers | thesis details in parentheses in the note; working papers like dissertations | §14.113, §14.116 |
| Lectures, papers, unpublished manuscripts | details **no longer in parentheses** | §14.114–14.115 |
| Bible and sacred texts | book, chapter:verse, version; no page numbers, usually no bibliography entry | §14.138–14.141 |
| Classical and classic English texts | standard divisions, no page numbers; edition or translation at first citation | §14.142–14.146, §14.153–14.154 |
| Datasets | title, version, repository, date, DOI; own entry if it has a DOI; `n.d.` plus access date | §14.157 |
| Patents and standards | patent under the inventors, year repeated in the reference list; standards under the organization | §14.158–14.159 |
| Film and streaming | streaming service at the end; language and subtitles | §14.165 |
| Podcasts | like television episodes: host, podcast title, `podcast`, episode | §14.168 |
| Legal sources | refer to a legal citation guide (Bluebook, ALWD) | §14.170–14.171 |
| Title punctuation | no colon after a title ending in `?` or `!`; a second subtitle after a semicolon | §13.92, §13.98 |
| Titles in other languages | sentence case, initial article kept; English translation in brackets; transliteration | §13.100–13.101 |
| Page references | exact range instead of `f.`/`ff.`; `ff.` and `passim` only as a last resort | §14.48 |
| Multivolume works, introductions, published letters | `2 vols.`, `2:143`; `introduction to …, by …`; letters cited to the collection | §14.12–14.13, §14.19–14.22 |
| Audiobooks | narrator, time stamp in the note, duration in the bibliography | §14.58 |
| Article numbers, forthcoming articles, preprints | e-locator instead of pages; `ahead of print`; `forthcoming` in place of the year; `preprint` with the server | §14.71, §14.75–14.76 |
| Newspapers | letters to the editor and reader comments described generically; press releases with `news release` | §14.92–14.98 |
| Exhibition catalogs, maps | `exh. cat.`; online maps with a description in roman and an access date | §14.134–14.135 |
| Indigenous sources | Elders and Knowledge Keepers with nation, territory, topic and date, not as a mere personal communication | §14.136–14.137 |
| Fragments and inscriptions | `frag. 12` plus editor; inscriptions with Arabic numerals | §14.149–14.150 |
| Archives, international documents | `fol. 12r`, repository abbreviations; UN documents by symbol or resolution number | §14.205–14.207 |
| Titles within titles | a title normally italicized within an italic title goes in quotation marks; species names stay italic | §13.96–13.97 |
| Musical works | operas italic, songs in quotation marks, generic titles (`Symphony No. 2 in D Minor, op. 31`) roman | §8.196–8.198 |
| Special cases of names | same family name repeated; no author: title first; `[pseud.]`; persons known by one name; organization as author and publisher | §13.78–13.86 |
| Special forms of journals | no space in `15:62`; special issues, supplements (`S31–S48`), installments, `n.s.` / `2nd ser.` | §14.74, §14.77–14.79, §14.83 |
| Legal-style citations | case names roman in the full note citation, italic in the text; legal sources outside the reference list in author-date | §14.172–14.173 |

Short notes and author-date forms for AI content have no example in the manual; the skill marks them as derived. The same applies to code repositories (GitHub), social media profiles, the long form for documents of international organizations, board games, standard editions such as Kant's A/B pagination, bibliography forms for podcasts, author-date forms for software, artworks and audiobooks, the inverted form of names with Jr., and dropping the final period of a quoted post.

## Repository layout

- The plugin manifest (name, version, author, icon) and the marketplace catalog, in the hidden plugin folder at the repository root. This repository is also its own marketplace.
- `skills/cite/SKILL.md`: the skill (rules, patterns, workflow).

## Releasing a new version

1. Change the skill.
2. Increase the version number in the plugin manifest (e.g., `1.0.0` → `1.1.0`). Without a new version number, users don't receive the update.
3. Validate the plugin and merge into `main`.

## Privacy

Chicago-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, online addresses, images), and only to build the citation you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give an online address, DOI or ISBN, Claude may look it up with its normal web tools, as it would without the plugin. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use.

Questions: open an issue in this repository on GitHub.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by the University of Chicago Press or *The Chicago Manual of Style*. "The Chicago Manual of Style" and "Chicago" as a style name are used only to describe the citation style the plugin follows. The plugin contains no text from the manual: the rules are summarized in our own words with paragraph references, and all example citations are invented (persons, works, publishers, DOIs and online addresses). For authoritative guidance, consult the manual itself.

Citations generated with this plugin can contain errors. Check them against the source and any requirements of your institution or publisher.

## License

MIT.
