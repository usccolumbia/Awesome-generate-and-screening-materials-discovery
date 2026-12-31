# Contributing

Contributions are welcome: new resources, corrections and updated links.

## What belongs here

- High-throughput screening and generate-and-screen studies of functional **inorganic** materials, and the components they rely on: databases and workflows, candidate generation, property surrogates, universal interatomic potentials, stability and novelty assessment, and experimental or autonomous high throughput.
- Out of scope: metal-organic and covalent-organic frameworks, hybrid perovskites, molecules, polymers and liquid electrolytes.
- Peer-reviewed papers, preprints with a stable identifier, maintained code, and open datasets. Prefer a DOI or arXiv link for papers.

## Entry format

One bullet per entry, in the matching section, in this form:

```
* [Name or title](https://link) - One sentence on what it is or does (First-author et al., Year, Venue)
```

- Describe what the resource does, not how good it is.
- For code with a paper, link the code and add the paper at the end as `[[paper](https://doi.org/...)]`.
- State access limits when they matter, for example `(subscription)`.
- Put the entry in alphabetical or chronological order within its subsection, matching the neighbours.

## Before you open a pull request

```bash
python scripts/lint_readme.py        # format and duplicate checks
python scripts/check_links.py        # optional: confirms every URL still resolves
```

Add the entry to `data/papers.csv` as well, and add BibTeX for new papers to `data/references.bib`.

## Materials tables

`data/validated_materials.csv` lists named materials that a screening or generate-and-screen study selected and that were then synthesized or measured. To add one, give the material, target property, how it was selected, what was reached (`synthesized`, `measured` or `device`), the key measured result with its unit, and the DOI of the selecting paper and of any later, independent confirmation. Negative results are welcome: use `partial` or `disputed` in the status column. In the superconductor and thermoelectric tables, always say whether a value is computed or measured, and give the pressure or temperature.

## Corrections

If an entry is wrong or a link is dead, open an issue or a pull request with the replacement. Please include a source for factual changes such as results, years and licences.
