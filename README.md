# KANAAN 2027

A bilingual, static digital cultural archive of the Canaanite languages and their relationship to the history of writing. Russian is the initial reading language; English is available through the language control.

## Run locally

Open `index.html` in a browser, or serve this directory:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. No dependencies, build step, backend, paid APIs, tracking or account data are required. The site uses relative asset paths and can run on GitHub Pages from the repository root. Deployment depends on the repository's existing Pages configuration.

## Editorial scope

- Canaanite is a group of closely related Northwest Semitic languages/dialects, not a synonym for Phoenician. Six introductory entries are provided, not an exhaustive taxonomy.
- Five authentic photographs of inscriptions or inscribed monuments, with source and licensing information. Two records rely on Commons catalogue descriptions and need fuller museum verification before scholarly publication.
- The alphabet workbench displays the 22 standard Phoenician Unicode letters and provides a right-to-left character composer. It does **not** translate arbitrary text or reconstruct ancient pronunciation.
- The Mesha Stele sample is a short attested excerpt shown through normalized Unicode letterforms, not a facsimile.
- The local Noto Sans Phoenician font is provided under SIL OFL 1.1; the license is included in `assets/NOTO-LICENSE.txt`. The rendering check is an indicative browser diagnostic, not scholarly validation.
- Image attributions and licenses are listed in the web interface under Sources. Images are resized and compressed WebP versions of the cited photographs. Each image retains its original license; the CSS hero treatment is visual presentation only.

## Sources

The site cites the Unicode Standard, Cambridge University Press, University of Texas at Austin, the Louvre, Posen Library, the Metropolitan Museum of Art and other referenced materials. Editorial prose is newly written; full translations, transcriptions and palaeographic verification remain a future expansion.

## Structure

- `index.html` — static bilingual content, responsive styles and client-side interactions
- `assets/` — local web photographs, typeface and font license
- `archive/pre-kanaan-2027` — preserved branch containing the previous portfolio template (before KANAAN 2027)

## Roadmap

Expand the verified corpus, add scholarly editorial review, create durable language-specific URLs for international SEO, and explore licensable original educational modules and typography. No commerce or paid service is enabled in this MVP.
