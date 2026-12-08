# Family Migration Story

**Provide your family tree and let Claude research every place your ancestors lived in its historical context, write a report with sources, and tell your family's migration story through a narrated map video in Turkish.**

`family-migration-story` is a skill and plugin for [Claude Code](https://code.claude.com). It accepts a Turkish e-Devlet "Alt-Üst Soy Bilgisi" (ancestry information) PDF, a GEDCOM file exported from MyHeritage / Ancestry / FamilySearch, or a handwritten list.

![From the example video: the population exchange route from Thessaloniki to İzmir](docs/ornek-rota.gif)

<sub>The images above come from the fictional Örnek family described below. The people are fictional; the places, dates and sources are real.</sub>

## What does it produce?

1. **Research dossier** (`research/dossier.json`): Each place where the family lived is researched for the years the family spent there. Sources include the Ottoman archive catalogue, provincial yearbooks (salnames), censuses, Wikidata, academic papers (OpenAlex, Crossref, DergiPark), and digitised books (Internet Archive, HathiTrust). Every finding is recorded with its sources and a confidence grade.
2. **HTML report** (`report.html`), containing:
   - ancestry distribution
   - people grouped by generation
   - each place then and now
   - a timeline combining family events with world events
   - open questions
   - bibliography
3. **Map video** (`video/out/*.mp4`), created with [Remotion](https://www.remotion.dev):
   - The maternal and paternal branches are interleaved in a single timeline rather than told separately.
   - Migration routes are drawn on a map and period photographs are displayed.
   - World and Turkish events, including wars, treaties, the population exchange and the Surname Law, are woven into the story.
   - Narration is generated on your computer; Turkish uses [yazgi-tts](https://huggingface.co/erkamk/yazgi-tts-1).

## Recommended model: Claude Opus 5.5, effort `xhigh`

This skill performs a long, multi-step task: it reads dozens of sources, makes hundreds of tool calls, grades findings, then builds and checks the story and video. The upstream project recommends **Claude Opus 5.5** with **xhigh** effort for the best results. A smaller model or lower effort reads fewer sources and produces shallower research.

Start Claude Code with these settings:

```bash
claude --model claude-opus-5-5 --effort xhigh
```

In an open session, you can achieve the same settings with `/model claude-opus-5-5` followed by `/effort xhigh`. Opus 5.5 requires an up-to-date version of Claude Code; run `claude update` first if necessary.

The skill itself specifies `model: claude-opus-5-5` and `effort: xhigh`. When invoked with `/family-migration-story`, Claude Code uses that model and effort for the turn. If the model is unavailable on your account, it continues with the session's model; in that case, select the most capable model and highest effort available to you.

## Installation

Run these two commands in a terminal:

```bash
claude plugin marketplace add f/family-migration-story
```

```bash
claude plugin install family-migration-story@family-migration-story
```

Alternatively, in an open Claude Code session:

```text
/plugin marketplace add f/family-migration-story
/plugin install family-migration-story@family-migration-story
```

After installation, restart Claude Code or enter `/reload-plugins` in the session.

To update and uninstall:

```bash
claude plugin update family-migration-story@family-migration-story
```

```bash
claude plugin uninstall family-migration-story@family-migration-story
```

If you prefer to use only the skill directory instead of the plugin system:

```bash
git clone https://github.com/f/family-migration-story.git && cp -R family-migration-story/skills/family-migration-story ~/.claude/skills/
```

These installation commands refer to the original upstream project.

### Requirements

| Purpose | Requirements |
|---|---|
| Everything | Up-to-date Claude Code with web search enabled |
| Reading e-Devlet PDFs | [uv](https://docs.astral.sh/uv/) (temporarily installs pypdf) |
| Research and reporting | Python 3.10+ (standard library only) |
| Video | Node.js 20+, ffmpeg/ffprobe, uv and approximately 5 GB of free disk space |

The models and browser required for video generation are downloaded once on first use:
- yazgi-tts model (~1.2 GB)
- faster-whisper for verification (~0.5 GB)
- the browser used by Remotion

The skill was developed and tested on macOS. Languages other than Turkish use the built-in macOS voices (`say`).

## Usage

Provide your family tree to Claude Code and describe what you want:

- "Research my attached e-Devlet family tree and prepare a report with sources and a map video with Turkish narration."
- "Research where my family came from using the `family.ged` file I exported from MyHeritage. Write a report with sources. No video is needed for now."
- "My maternal grandmother's family came from Kavala in 1924, and my father's side is from Rize. I have these names and birth years; let's make a migration video."

You can invoke the skill directly with `/family-migration-story`.

**How do I obtain an e-Devlet PDF?**
1. Open the "Alt-Üst Soy Bilgisi Sorgulama" (Ancestry Information Inquiry) service on turkiye.gov.tr.
2. Generate the document and download it as a PDF.
3. Drag the PDF into the conversation.

### Phases

Each phase produces files that the next phase reads. Work can stop at any phase and resume later.

| Phase | What happens | Output |
|---|---|---|
| 0. Intake | The family tree is converted to a common format and validated. Family stories (a ship, a trunk, why the family migrated) are requested. | `familytree.json` |
| 1. Research | Each place is researched for the years the family lived there. Findings are recorded with sources and confidence grades. World events and the "other side of the mirror" (for example, who left that village during the population exchange) are included. | `research/dossier.json` |
| 2. Report | Findings become a readable report. It is shown to you, and you are asked whether anything is missing or incorrect. | `report.html` |
| 3. Story | Scenes are written: a single timeline, "meanwhile…" transitions between branches, and chapter cards. The outline is shown to you before narration is generated. | `video/src/data/story.json` |
| 4. Video | Narration is generated locally and every sentence is checked using local speech recognition. The video is rendered, then audio levels and text jitter are checked. | 1080p and 720p `.mp4` |

### Confidence grades

Each finding has a confidence grade. The wording in the narration is chosen accordingly:

| Grade | Meaning | How it is expressed in the video |
|---|---|---|
| documented | Explicitly stated in a primary or reliable secondary source | Stated directly |
| probable | Strongly supported by the sources | "most likely", "the records indicate…" |
| tradition | Told within the family or village, but not documented | "according to family tradition" |
| speculative | Plausible but unsupported by evidence | "perhaps", "may have…" |

## Example: the Örnek family (fictional)

This family is entirely fictional and is included in the skill's [`assets/example/`](skills/family-migration-story/assets/example) directory. The places, dates and sources are real.

```mermaid
flowchart BT
  ali["Ali Örnek<br/>1895, Selanik"] --> hasan
  emine["Emine Örnek<br/>1900, Selanik"] --> hasan
  hasan["Hasan Örnek<br/>1925, İzmir"] --> murat
  fatma["Fatma Örnek<br/>1930, İzmir"] --> murat
  mehmet["Mehmet Yılmaz<br/>1935, Of"] --> ayse
  zehra["Zehra Yılmaz<br/>1938, Of"] --> ayse
  murat["Murat Örnek<br/>1960, İzmir"] --> deniz
  ayse["Ayşe Örnek<br/>1964, Of"] --> deniz
  deniz["Deniz Örnek<br/>1992, Kadıköy"]
```

This is all that is known: birthplaces, years and a single sentence passed down in the family:

> "In 1924, they boarded a steamship with a single trunk and came to İzmir."

Deniz writes:

> Prepare a migration video with Turkish narration and a report with sources from this family tree. Interleave the maternal and paternal branches in chronological order.

**Research findings** (each with its sources in the report):
- **Thessaloniki (Selanik):** At the beginning of the century, Jews were the city's largest community; Muslims, Greeks and Bulgarians also lived there. *(documented)*
- **Balkan War:** The Greek army entered the city on 8 November 1912. Ali was 17 at the time, and his birthplace now belonged to another state. *(documented)*
- **Great Fire:** The fire of 18 August 1917 destroyed much of the city's historic centre. *(documented)*
- **Population exchange:** Under the convention signed in Lausanne on 30 January 1923, Muslims in Greece and Greeks in Turkey were exchanged. *(documented)*
- **Steamship and trunk:** The family's story about the ship and trunk remains family tradition. The video introduces it accordingly: "According to family tradition…" *(tradition)*
- **Surname:** Under the 1934 Surname Law, the family takes the surname "Örnek". *(documented)*

**Report:**

![Example report: ancestry distribution, people and the history of places](docs/ornek-rapor.jpg)

**Video** (8 scenes, 18 sentences, 2 minutes and 15 seconds). [Watch the full video with audio (720p, 5.2 MB)](https://github.com/f/family-migration-story/releases/download/v1.0.0/ornek-aile-720p.mp4).

| | |
|---|---|
| ![1895, Thessaloniki](docs/ornek-selanik.jpg) | ![1923-1924, population exchange route](docs/ornek-mubadele.jpg) |
| **1895 · A port city.** The story begins in Thessaloniki; a period photograph and family information appear on screen. | **1923-1924 · A steamship, a trunk.** The Lausanne convention and the family's representative route to İzmir. |
| ![1935, Of](docs/ornek-of.jpg) | ![1895-present, the whole family](docs/ornek-hepsi.jpg) |
| **1935 · Meanwhile, on the Black Sea.** The narration switches branches: the maternal grandfather Mehmet is born in Of. | **1895-present · One map, one family.** All routes and the ancestry distribution together. |

Generating the example on your computer also tests the installation and takes a few minutes:

```bash
SKILL=~/.claude/skills/family-migration-story   # if installed as a plugin: ask Claude for the path to the skill directory
zsh $SKILL/scripts/new_project.sh /tmp/ornek/video && cd /tmp/ornek/video
cp $SKILL/assets/example/video-data/*.json src/data/
python3 -I $SKILL/scripts/research/commons_fetch.py $SKILL/assets/example/images.tsv public/img src/data/credits.json
zsh $SKILL/scripts/setup_tts.sh
npm run geo && npm run vo -- --engine yazgi && npm run check && npm run render
```

## Privacy

Family trees contain the names, birth dates and birthplaces of living people. The skill is designed to protect them as follows:

- **Names are not used in searches.** Web searches, archive and academic paper APIs, and image searches contain only places, years and topics.
- **Audio is generated and checked locally.** Narration (yazgi-tts, macOS `say`) and speech recognition (faster-whisper) run on your computer; narration is not sent to a cloud speech service.
- **Outputs remain local.** The report and video remain files on your computer and are not uploaded unless you request it.
- **Name-based record searches require your approval.** Searches of passenger lists, archive name indexes and services such as FamilySearch are performed only with your explicit permission.

Your family tree is processed as part of your conversation with Claude. The rules above are intended to prevent disclosure of family data beyond that conversation (to search engines, archives or speech services).

## Directory structure

```text
.claude-plugin/          plugin and marketplace definitions
skills/family-migration-story/
  SKILL.md               workflow (instructions read by Claude)
  references/            research guide, regional archives, story and video guides, data formats
  scripts/               e-Devlet and GEDCOM import, family tree tools, research tools, reporting, audio checks, delivery
  assets/template/       Remotion video project template
  assets/example/        fictional Örnek family
evals/                   two test scenarios run with `claude plugin eval`
docs/                    images used on this page
```

## Limitations

- This is a research assistant, not an official genealogical record. Check important findings yourself against the sources cited in the report.
- Some archives (Library of Congress, Gallica, the Turkish State Archives catalogue) restrict automated access. The skill provides links that you can open in a browser.
- Map borders are present-day borders. Dotted routes are representative; if the family's actual route is undocumented, the narration says so.

## Contributing

The upstream project welcomes bug reports and pull requests. Contributions in the following areas are especially useful:
- archive sources for other regions (`references/archives-by-region.md`)
- different e-Devlet PDF layouts
- local voices for other languages

Do not include real family data in contributions; examples must be fictional.

## License

The code is licensed under the [MIT](LICENSE) license. Third-party components have their own licenses:

- **Remotion** is distributed under its own license. It is free for individuals and small teams; larger companies require a company license ([remotion.dev/license](https://www.remotion.dev/license)).
- **yazgi-tts-1** is licensed under Apache-2.0 and **faster-whisper** under MIT. **Natural Earth** map data is in the public domain.
- **Wikimedia Commons images** are used under their respective licenses. Each video displays the author and license of the images on screen and in the closing credits. The photographs in the example frames on this page are in the public domain:
  - Thessaloniki (Selanik): Bain News Service
  - Trabzon: Dmitri Ermakov
