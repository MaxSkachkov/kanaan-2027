<div align="center">

<a href="https://maxskachkov.github.io/kanaan-2027/"><img src="docs/media/kanaan-cover.webp" alt="KANAAN 2027 — The languages that shaped writing. An archival photograph of the sarcophagus of Ahiram." width="100%"></a>

# KANAAN 2027

**A digital cultural archive of the Canaanite languages and the heritage of writing.**

Ancient inscriptions · Historical linguistics · Interactive typography

[**Explore the live project →**](https://maxskachkov.github.io/kanaan-2027/)  
[Русская версия README](docs/README.ru.md) · [Roadmap](docs/ROADMAP.md) · [Editorial standards](docs/EDITORIAL.md)

`EN / RU` · `HTML / CSS / JavaScript` · `GitHub Pages` · `Editorial MVP`

</div>

---

## Writing as a living heritage

KANAAN explores the languages of the ancient Levant and their place in world culture. It brings historical records, letterforms and language relationships into a contemporary museum-inspired digital experience.

The project is designed for curious readers, designers, educators, and people interested in ancient scripts. It aims to make the subject accessible without disguising gaps in the historical record.

## Explore the collection

| [**Languages**](https://maxskachkov.github.io/kanaan-2027/#languages) | [**Inscriptions**](https://maxskachkov.github.io/kanaan-2027/#archive) | [**Alphabet laboratory**](https://maxskachkov.github.io/kanaan-2027/#alphabet) |
| :--- | :--- | :--- |
| Six introductory entries: Phoenician, Punic, Hebrew, Moabite, Ammonite and Edomite. | Five historical objects with authentic photographs, contextual notes and source links. | Explore 22 Phoenician letters, Unicode values, conventional sound values and Hebrew counterparts. |
| [Discover the atlas →](https://maxskachkov.github.io/kanaan-2027/#languages) | [Browse the archive →](https://maxskachkov.github.io/kanaan-2027/#archive) | [Compose a line →](https://maxskachkov.github.io/kanaan-2027/#alphabet) |

<br>

<table>
  <tr>
    <td width="46%" align="center"><img src="assets/mesha.webp" width="270" alt="Mesha Stele, Louvre"><br><small>Mesha Stele · Louvre, AO 5066</small></td>
    <td width="54%">
      <h3>From an object to its inscription</h3>
      <p>The collection connects historical objects with a readable account of their significance. The Moabite Mesha Stele introduces how a brief attested excerpt can be presented in normalized Unicode alongside transliteration and meaning.</p>
      <p><strong>ʾnk mšʿ — “I am Mesha.”</strong></p>
      <p><a href="https://maxskachkov.github.io/kanaan-2027/#archive">Read the inscription →</a></p>
    </td>
  </tr>
</table>

_Photo credits: cover — Matson Photo Service, 1936, Library of Congress (public domain); Mesha Stele — Paterm, 2008 (CC BY-SA 4.0). [Full credits and licenses](assets/LICENSES.md)._

## Design & technology

KANAAN is an independent, static web experience. Its visual language draws on mineral surfaces, archival photography, generous typography and a restrained gold accent.

- Responsive, museum-inspired interface with Russian and English content.
- Local WebP photographs and a bundled Noto Sans Phoenician font.
- Interactive alphabet, RTL text composition, clipboard support and glyph-rendering diagnostics.
- Filterable inscription collection with detail views.
- No build system, backend, tracking, paid APIs or runtime package dependencies.

### Run locally

```bash
git clone https://github.com/MaxSkachkov/kanaan-2027.git
cd kanaan-2027
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). You can also open `index.html` directly; local serving is recommended for consistent browser behaviour.

### Repository

```text
kanaan-2027/
├── index.html             Site, responsive CSS and client-side interactions
├── assets/                Photographs, Phoenician typeface and asset credits
├── docs/                  Editorial standards, roadmap and Russian README
│   └── media/             Repository cover artwork
├── .github/               Contribution and issue templates
├── CONTRIBUTING.md        How to report corrections or propose changes
├── README.md              Project overview
└── .nojekyll              Static GitHub Pages configuration
```

The public site is served from the repository's `master` branch. The previous portfolio template is preserved in [archive/pre-kanaan-2027](https://github.com/MaxSkachkov/kanaan-2027/tree/archive/pre-kanaan-2027).

## Editorial integrity

KANAAN distinguishes historical evidence, modern editorial explanation, and typographic representation. An ancient language is not interchangeable with its writing system. The alphabet composer **is not a translator**; normalized glyphs are not facsimiles of individual inscriptions.

Introductory materials are not a substitute for scholarly editions. Two collection entries still require fuller museum-catalogue verification. The project cites the Unicode Standard, Cambridge University Press, the University of Texas at Austin, the Louvre, Posen Library and other referenced materials.

[Read the editorial standards →](docs/EDITORIAL.md) · [Sources on the website →](https://maxskachkov.github.io/kanaan-2027/#sources)

## Development

- **Now:** editorial MVP, bilingual interface, introductory atlas, collection and typography laboratory.
- **Next:** expand the verified corpus, improve mobile QA, add dedicated language URLs and editorial review.
- **Later:** original educational modules, open research collaborations, and carefully scoped commercial or licensing experiments.

[View the 2027 roadmap →](docs/ROADMAP.md)

Corrections and proposals are welcome through [GitHub Issues](https://github.com/MaxSkachkov/kanaan-2027/issues). Please include a reliable reference when suggesting historical or linguistic corrections. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Rights and attribution

This repository is publicly visible, but no blanket open-source license has been assigned to the original project code, texts or branding. Third-party material retains its applicable license. The bundled typeface is under SIL OFL 1.1.

See [asset credits and licenses](assets/LICENSES.md) for individual photograph credits and [font license](assets/NOTO-LICENSE.txt) for the included typeface.

---

<div align="center">

**KANAAN** · An independent digital cultural project

[Live archive](https://maxskachkov.github.io/kanaan-2027/) · [Project documentation](docs/ROADMAP.md) · [GitHub Issues](https://github.com/MaxSkachkov/kanaan-2027/issues)

</div>
