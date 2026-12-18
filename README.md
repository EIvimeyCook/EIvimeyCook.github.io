<div align="center">
 <h1>EIvimeyCook.github.io</h1>
</div>

<!-- badges: start -->
[![Website](https://img.shields.io/badge/website-eivimeycook.github.io-brightgreen)](https://eivimeycook.github.io/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE.md)
<!-- badges: end -->

Source for [eivimeycook.github.io](https://eivimeycook.github.io/): a single-page
academic site.

## Structure

```text
EIvimeyCook.github.io/
├── index.html    # the whole site: markup, styles and scripts
├── ed-1600.jpg   # photograph used in the header
├── ed-800.jpg    # smaller variant, picked by the browser via srcset
├── CITATION.cff  # citation metadata for GitHub's "Cite this repository"
├── LICENSE.md    # MIT licence
└── README.md
```

## Sections

| No. | Section | Anchor | Contents |
| --: | :------ | :----- | :------- |
| 01 | About | `#about` | Name, roles, links, photograph, biography, timeline |
| 02 | Map of papers | `#papers` | Network of works, joined by shared authorship |
| 03 | Map of co-authors | `#people` | Network of collaborators |
| 04 | Research | `#research` | The three research strands |
| 05 | Output | `#output` | Totals, works per year, and the spread across themes |
| 06 | Publications | `#record` | The full filterable record, with Altmetric scores |
| 07 | Open science | `#open` | SORTEE roles, editing, and an auto-filled paper list |
| 08 | Writing & media | `#media` | Blogs, interviews and features, by year |
| 09 | Tools & apps | `#tools` | Shiny and web apps |
| 10 | Contact | `#contact` | Email, profile links |

## The record

Publications are not stored by hand. Each time the page loads, the browser fetches
the works in my public [ORCID record](https://orcid.org/0000-0003-4910-0443), so a
new ORCID entry appears with no rebuild. If ORCID cannot be reached within 9
seconds, the page shows `FALLBACK`, a saved copy inside `index.html`, with a note
saying so. That copy has to be refreshed by hand.

Themes come from keywords in the title and journal (`RULES`). `OVERRIDES` sets them
by hand for a work the keywords cannot reach.

**Output totals.** Above the year bars, three counts give the total, published and
preprint records. They follow the theme bars, the search box and a picked year
(the label then reads "Total in 2025"); picking Published or Preprint in the key
leaves them alone, so the split stays in view. They count records, so a paper with
both a preprint and a published version counts once in each column.

**Altmetric scores.** Each work with a DOI can show a small "Altmetric 42 ↗" label
under its journal, linking to its Altmetric page. Altmetric's data API needs a
private key (since November 2025), which a public page cannot keep, so the page
loads Altmetric's free [badge script](https://docs.altmetric.com/badges/) instead:
the badges are drawn off-screen in `#amProbe`, and each score and link is read back
and shown in the page's own type. Scores are live on every visit, so nothing needs
updating. A work with no attention shows no label. If Altmetric changes its badge
script, the labels quietly disappear and the rest of the page is unaffected; the
code is the `altmetrics()` function in `index.html`.

## Writing & media

Blogs I've written, interviews I've given, and places my work has been featured
(newsletters, magazine pieces about my papers), grouped by year, newest first.
Press releases are left out. Unlike Publications, this list is kept by hand in
`index.html`: to add an item, copy an `<a class="osw">` block into the right year,
or a whole `<div class="oy">` for a new year, change the link, title and the line
underneath, and update the count in the year's heading. The bold word is the role:
Author, Co-author, Interview or Featured.

## The two maps

After the record loads, one batched request goes to
[Crossref](https://api.crossref.org/), filtered to the DOIs the record already
holds, and returns the author lists Crossref has. A work Crossref holds no author
list for (such as a DataCite DOI) still gets a node, drawn alone. A further
single-work request is made for each preprint that has no source name in ORCID and
a DOI prefix the page does not recognise, to fetch the server's name. If Crossref
cannot be reached, both maps are replaced by a message and the works stay listed in
Publications.

- **Map of papers** puts one node per work and joins two works that share at least one co-author besides me.
  Node size is the number of authors. Colour shows the work's themes: a work with
  more than one theme is split into equal slices, one per theme, and a work with no
  theme is grey. Works are pulled together by their first theme, so the map groups
  by subject. **Preprints are their
  own group** whatever their subject, and are drawn hollow. The
  button under the panel takes them out of the layout and puts them back; hidden
  nodes are skipped by the forces, the edges and the hit test alike, so the rest
  redistributes into the space instead of leaving holes. A **dashed line joins a preprint
  to its published version**, and the same pair get buttons in the Publications list.
  Pairs come from identical titles, Crossref's preprint links, and the hand-kept
  `VERSIONS` table for retitled papers Crossref does not link. Only papers are listed:
  software, datasets and Zenodo, Dryad or figshare deposits in the ORCID record are left out.
- **Map of co-authors** puts one node per person and joins two people who appear on
  the same work. Node size is the number of works shared. **Clicking a person lists
  what we've written together**, and clicking any title in that list hands off to the
  Publications list below, which finds and flashes the row. Escape, the close button, or a
  press on the canvas dismisses the list.

## The background

The curve behind the page is a survivorship simulation tied to scroll position — one of five textbook mortality models, picked at random each time the page loads: Gompertz, Gompertz–Makeham, Weibull, Exponential, and Siler. A cohort of individuals, their lifespans sampled from whichever model was picked, thins out as you descend, and l(x) is traced across the viewport. The colophon at the foot of the page names and describes the model this load landed on. Each model is also rescaled at load time so its own "95% dead" point lands at the foot of the page — otherwise the Gompertz-shaped models finish early and Exponential barely starts by the time you've actually scrolled to the bottom. 

## Citation

A machine-readable [`CITATION.cff`](CITATION.cff) is included, so GitHub's
"Cite this repository" button gives formatted APA and BibTeX.

## Contact

Edward R. Ivimey-Cook, <e.ivimeycook@gmail.com>,
[ORCID 0000-0003-4910-0443](https://orcid.org/0000-0003-4910-0443)

## License

Released under the [MIT License](LICENSE.md).
