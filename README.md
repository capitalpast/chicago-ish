# Chicago-ish – Chicago-style citations for Claude

*Independent project, not affiliated with or endorsed by the University of Chicago Press. See [Disclaimer](#disclaimer).*

A Claude skill that turns a pasted **file, link, photo/screenshot or copied text** into correct **Chicago-style citations**, following the rules of *The Chicago Manual of Style*, 18th edition:

- **Notes-bibliography:** full note, short note, bibliography entry
- **Author-date:** in-text citation, reference list entry

It covers books, edited volumes, chapters, translations, ebooks, journal, newspaper and magazine articles, reviews, interviews, theses and dissertations, web pages, videos, social media, personal communications, primary sources and archival material (letters, photographs, maps, sound recordings, films, historical newspapers, government documents), and AI-generated content.

## Installation

**Claude Code (as a plugin):** in a Claude Code session, run:

```
/plugin marketplace add capitalpast/chicago-ish
/plugin install chicago-ish@chicago-ish
```

With Claude Code 2.1.275 or later, one step is enough:

```
/plugin install chicago-ish --marketplace capitalpast/chicago-ish
```

The skill is then available as `/chicago-ish:cite` and is also used automatically whenever you ask Claude to cite a source. Get updates with `/plugin marketplace update chicago-ish`.

**Try it without installing:** clone this repository and start `claude --plugin-dir .` in its folder.

**Claude (claude.ai / desktop app):** zip the folder `skills/cite/` and upload it under *Settings → Skills*, or paste the contents of `SKILL.md` into a Claude project's instructions.

## Usage

Give Claude a source, for example:

- "Cite this: https://doi.org/10.1086/690235"
- a photo of a book's title page plus "page 45"
- a PDF file
- a copied archival catalog record

Options you can add: "note only", "author-date only", "17th edition", "German-language paper", "for BUP" (Berlin Universities Publishing, with an AI disclosure paragraph), "sorted bibliography".

Example output for a journal article:

```
Note:           Susan Satterfield, “Livy and the Pax Deum,” Classical Philology 111, no. 2 (2016): 170.
Short note:     Satterfield, “Livy,” 172–73.
Bibliography:   Satterfield, Susan. “Livy and the Pax Deum.” Classical Philology 111, no. 2 (2016): 165–76.
In text:        (Satterfield 2016, 170)
Reference list: Satterfield, Susan. 2016. “Livy and the Pax Deum.” Classical Philology 111 (2): 165–76.
```

Missing details are never invented: the skill inserts visible placeholders such as `[page?]` and asks for them.

## What the plugin does

The plugin contains one skill (instructions for Claude) and no code, hooks or MCP servers. It sends nothing anywhere by itself. When you give it a link, DOI or ISBN, Claude may fetch that page or a library catalog with its normal web tools to complete the citation.

## Sources

1. [The Chicago Manual of Style – Citation Quick Guide](https://www.chicagomanualofstyle.org/tools_citationguide.html)
2. [Library of Congress – Citing Primary Sources, Chicago](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/)
3. [Berlin Universities Publishing – AI guidance, Chicago](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)

The full derivation with all evidence is in [`docs/recherchebericht-chicago-regeln.md`](docs/recherchebericht-chicago-regeln.md) (German), raw research notes in [`docs/recherche-notizen/`](docs/recherche-notizen/).

## Checked against the 18th edition

The official CMOS Quick Guide pages for the 18th edition are behind a login, so the core rules were checked directly against the printed 18th edition (December 2026):

| Rule | Result | CMOS 18 |
|---|---|---|
| Place of publication omitted | confirmed | §13.22, §14.30 |
| et al. from 3 persons in notes/text; bibliography lists up to 6, from 7 the first three + et al. | confirmed | §13.23, §13.107 |
| Comma before "et al." in the bibliography | confirmed (`Tanaka, et al.`) | §14.85 |
| Month/season for journals may be omitted | confirmed | §13.26 |
| Chapter page range no longer needed in the bibliography; no pages in the reference list | confirmed | §13.25, §13.106, §13.109 |
| Journal in the reference list | `127 (6): 1818–59`, with month `17 (October): 108–13` | §13.110, §13.112 |
| Year with day-specific dates in the reference list | not repeated (`Atlantic, September 8.`) | §14.87 |
| Repeated names spelled out instead of a 3-em dash | confirmed | §13.113 |
| Abbreviating page ranges | `1496–500`, `12991–3001` | §9.63, §9.64 |
| Names with particles | CMOS examples (`de Gaulle, Charles`, `Keere, Pieter van den`) | §8.5, §8.8–8.9, §15.79 |
| New edition vs. reprint | "Revised and Enlarged" becomes just `2nd ed.` | §1.28, §14.15 |
| Reprint by another publisher | `(Random House, 1952; repr., Vintage Books, 1995)`; reference list `(1952) 1995` | §14.16 |
| Series titles | roman, title case, number without a comma | §14.25 |
| Website names | roman; italic only when equivalent to a book or periodical; blogs italic | §14.103 |
| Archival material in author-date | collection **without a year**, dates in the running text | §14.128 |
| Day-month-year dates for archival material | acceptable if consistent | §14.122 |
| AI-generated content | disclose how the tool was used; cite in text or note; bibliography only under the developer with a public URL; version and date required; edits acknowledged | §14.112 |
| Artworks and photographs | titles italic (also photographs), descriptions roman; medium, dimensions, museum, object number, URL | §8.200, §14.133 |
| Software and apps | version, release date, platform; bibliography under the developer; programs roman, games italic | §14.169, §8.156, §8.192 |
| Social media | post text up to 280 characters with emojis; "Twitter (now X)"; replies, deleted posts; reference list form | §14.106 |
| Online video | speaker first, `posted … by [channel]`, duration `9 min., 15 sec.` | §14.167 |
| Reference works | no more `s.v.`; `under` in print, entry title online | §14.130–14.131 |

Short notes and author-date forms for AI content have no example in the manual; the skill marks them as derived. The same applies to code repositories (GitHub), social media profiles, and author-date forms for software and artworks.

## Repository layout

```
.claude-plugin/plugin.json                  Plugin manifest (name, version, author, icon path)
.claude-plugin/marketplace.json             Marketplace catalog (this repository is also the marketplace)
skills/cite/SKILL.md                        The skill (rules, patterns, workflow)
docs/recherchebericht-chicago-regeln.md     Research report (German)
docs/recherche-notizen/                     Notes on the three sources (English)
```

## Releasing a new version

1. Change the skill.
2. Increase `version` in `.claude-plugin/plugin.json` (e.g., `1.0.0` → `1.1.0`). Without a new version number, users don't receive the update.
3. Run `claude plugin validate --strict .` and merge into `main`.

## Privacy

Chicago-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, links, images), and only to build the citation you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give a link, DOI or ISBN, Claude may look it up with its normal web tools, as it would without the plugin. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use (https://www.anthropic.com/legal/privacy).

Questions: open an issue at https://github.com/capitalpast/chicago-ish/issues.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by the University of Chicago Press or *The Chicago Manual of Style*. "The Chicago Manual of Style" and "Chicago" as a style name are used only to describe the citation style the plugin follows. The plugin contains no text from the manual beyond short rule summaries and examples with paragraph references; for authoritative guidance, consult the manual itself.

Citations generated with this plugin can contain errors. Check them against the source and any requirements of your institution or publisher.

## License

MIT, see [LICENSE](LICENSE).
