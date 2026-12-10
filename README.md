# Chicago-ish – Chicago-style citations for Claude

*Independent project, not affiliated with or endorsed by the University of Chicago Press. See [Disclaimer](#disclaimer).*

A Claude skill that turns a pasted **file, online address, photo/screenshot or copied text** into correct **Chicago-style citations**, following the rules of *The Chicago Manual of Style*, 18th edition:

- **Notes-bibliography:** full note, short note, bibliography entry
- **Author-date:** in-text citation, reference list entry

It covers books, edited volumes, chapters, translations, ebooks, journal, newspaper and magazine articles, reviews, interviews, theses and dissertations, online pages, videos, social media, personal communications, primary sources and archival material (letters, photographs, maps, sound recordings, films, historical newspapers, government documents), and AI-generated content.

## Getting started

**Claude directory:** once listed, add Chicago-ish from the plugin directory in Claude.

**Claude Code:** add this repository, `capitalpast/chicago-ish`, as a plugin marketplace and choose the plugin `chicago-ish` from it, as described in Claude Code's plugin documentation. The skill is then available as `/chicago-ish:cite` and is also used automatically whenever you ask Claude to cite a source. Updates arrive through the marketplace.

**Claude (claude.ai / desktop app) without the directory:** add the folder `skills/cite/` as a skill under *Settings → Skills*, or paste the contents of `SKILL.md` into a Claude project's instructions.

## Usage

Give Claude a source, for example:

- "Cite this: https://doi.org/10.5555/rme.2023.0412"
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

1. [The Chicago Manual of Style – Citation Quick Guide](https://www.chicagomanualofstyle.org/tools_citationguide.html)
2. [Library of Congress – Citing Primary Sources, Chicago](https://www.loc.gov/programs/teachers/getting-started-with-primary-sources/citing/chicago/)
3. [Berlin Universities Publishing – AI guidance, Chicago](https://www.berlin-universities-publishing.de/en/ueber-uns/policies/ki-leitlinie/ki-handreichung/chicago.html)

The full derivation with all evidence, the raw research notes and the promo page live in the companion repository [capitalpast/chicago-ish-site](https://github.com/capitalpast/chicago-ish-site) (research report in German, notes in English).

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
| Names with particles | follow the person's usage and a biographical dictionary (`Brink, Hanna van den`, `La Salle, Yvonne de`) | §8.5, §8.8–8.9, §15.79 |
| New edition vs. reprint | "Revised and Enlarged" becomes just `2nd ed.` | §1.28, §14.15 |
| Reprint by another publisher | `(Pell & Sons, 1961; repr., Brightwater Books, 2004)`; reference list `(1961) 2004` | §14.16 |
| Series titles | roman, title case, number without a comma | §14.25 |
| Site names | roman; italic only when equivalent to a book or periodical; blogs italic | §14.103 |
| Archival material in author-date | collection **without a year**, dates in the running text | §14.128 |
| Day-month-year dates for archival material | acceptable if consistent | §14.122 |
| AI-generated content | disclose how the tool was used; cite in text or note; bibliography only under the developer with a public online address; version and date required; edits acknowledged | §14.112 |
| Artworks and photographs | titles italic (also photographs), descriptions roman; medium, dimensions, museum, object number, online address | §8.200, §14.133 |
| Software and apps | version, release date, platform; bibliography under the developer; programs roman, games italic | §14.169, §8.156, §8.192 |
| Social media | post text up to 280 characters with emojis; "Twitter (now X)"; replies, deleted posts; reference list form | §14.106 |
| Online video | speaker first, `posted … by [channel]`, duration `9 min., 15 sec.` | §14.167 |
| Reference works | no more `s.v.`; `under` in print, entry title online | §14.130–14.131 |

Short notes and author-date forms for AI content have no example in the manual; the skill marks them as derived. The same applies to code repositories (GitHub), social media profiles, and author-date forms for software and artworks.

## Repository layout

- The plugin manifest (name, version, author, icon) and the marketplace catalog, in the hidden plugin folder at the repository root. This repository is also its own marketplace.
- `skills/cite/SKILL.md`: the skill (rules, patterns, workflow).

## Releasing a new version

1. Change the skill.
2. Increase the version number in the plugin manifest (e.g., `1.0.0` → `1.1.0`). Without a new version number, users don't receive the update.
3. Validate the plugin and merge into `main`.

## Privacy

Chicago-ish is a skill: plain instructions for Claude, with no code, no server, no connectors, no hooks and no tracking. It processes only the sources you give Claude in your conversation (text, files, online addresses, images), and only to build the citation you ask for. Those sources can contain personal data such as author names; the plugin reads them but does not store them, and the plugin's author receives nothing. When you give an online address, DOI or ISBN, Claude may look it up with its normal web tools, as it would without the plugin. How your conversations are handled is governed by Anthropic's privacy policy for the Claude product you use (https://www.anthropic.com/legal/privacy).

Questions: open an issue at https://github.com/capitalpast/chicago-ish/issues.

## Disclaimer

This is an independent project. It is not affiliated with, endorsed by or sponsored by the University of Chicago Press or *The Chicago Manual of Style*. "The Chicago Manual of Style" and "Chicago" as a style name are used only to describe the citation style the plugin follows. The plugin contains no text from the manual: the rules are summarized in our own words with paragraph references, and all example citations are invented (persons, works, publishers, DOIs and online addresses). For authoritative guidance, consult the manual itself.

Citations generated with this plugin can contain errors. Check them against the source and any requirements of your institution or publisher.

## License

MIT, see [LICENSE](LICENSE).
