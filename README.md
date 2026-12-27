# Le Steen d'Anvers: a digital edition

## About

This repository holds a digital edition of *Le Steen d'Anvers. 12 eaux-fortes d'après nature, notice et plan*, a French manuscript by Julien Boutry from 1878. Boutry leads the reader through the Steen, an old castle and former prison of Antwerp. He also illustrates the tour with twelve etchings.

The manuscript is written in ink. Boutry later revised it in pencil, before the text was printed. A note in the volume describes it as the original manuscript, from before the last corrections made for printing. The printed text appeared in 1880 as *Notice sur le Steen d'Anvers*. This edition encodes ink and pencil separately, so that both stages of the text stay visible.

The edition is made for the course Text as Data (University of Antwerp, 2026-2027). The online version is in progress.

## Data

| Folder | Content |
|---|---|
| `data/steen/` | 48 scans of the manuscript (JPG), the IIIF manifest and the source of the images |
| `data/htr_raw/` | Uncorrected output of the handwritten text recognition (PAGE XML) |
| `data/htr_corrected/` | The same pages, corrected by hand (PAGE XML) |
| `data/tei/steen.xml` | TEI file generated from the corrected pages |
| `data/tei/steen_annotated.xml` | The edited TEI file: structure, tour stops, etchings, deletions and additions, people and places |
| `data/images/` | Metadata of historical photographs from the FelixArchief, that may be used on the site |

The scripts are in `scripts/`:

- `page_to_tei.ipynb` converts the corrected pages to TEI.
- `checking_refs.ipynb` checks that every person and place reference points to an entry in the TEI file.
- `cer.ipynb` calculates the character error rate.
- `tei_all.rng` is the TEI schema used for validation.

## HTR quality

The text was transcribed in eScriptorium with the model HTR-United Manu McFrench V1 ([Zenodo 6657809](https://zenodo.org/records/6657809)) and then corrected by hand.

The character error rate (CER) of the raw output is **14.2%**, measured over the 32 pages that contain text. The corrected pages serve as the reference. Before the comparison, both versions were normalised to Unicode NFC, with the same apostrophes and spacing. Accents were kept, so a wrong accent counts as an error. The rate covers ink and pencil together. On scans 29 and 43 it is higher (32% and 37%), partly because the lines were exported in a different order.

## Licence

The images are provided by the University of Antwerp Libraries under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
