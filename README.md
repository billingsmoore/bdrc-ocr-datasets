# bdrc-ocr-datasets

Notebooks and dataset cards for Tibetan OCR line-to-text datasets curated by the Buddhist Digital
Resource Center (BDRC), published to the Hugging Face Hub under the `openpecha/` and `BDRC/` orgs.

Each notebook builds and pushes its dataset to the Hub; the accompanying `DatasetCard.md` is the
dataset card describing its structure, source, and intended use.

- `Betsug/` — [openpecha/OCR-Betsug](https://huggingface.co/datasets/openpecha/OCR-Betsug), Betsug (Ume) script manuscript OCR
- `Drutsa/` — [openpecha/OCR-Drutsa](https://huggingface.co/datasets/openpecha/OCR-Drutsa), Drutsa script manuscript OCR
- `KhyentseWangpo/` — [BDRC/KhyentseWangpo](https://huggingface.co/datasets/BDRC/KhyentseWangpo), modern print OCR from the Collected Works of Jamyang Khyentse Wangpo
- `LhasaKanjur/` — [openpecha/OCR-Lhasakanjur](https://huggingface.co/datasets/openpecha/OCR-Lhasakanjur), Lhasa Kanjur woodblock print OCR
- `GoogleBooks/` — [openpecha/OCR-Google_Books](https://huggingface.co/datasets/openpecha/OCR-Google_Books), OCR sourced from Google Books scans

Local staging data (line images + transcriptions used to build the datasets before push) is not
tracked here — once a notebook has pushed to the Hub, that data is redundant with the published
dataset and can be re-downloaded via `datasets.load_dataset(...)` if needed.
