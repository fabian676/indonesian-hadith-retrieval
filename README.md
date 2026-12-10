# Indonesian Hadith Retrieval

Test collection and code for comparing sparse (TF-IDF, BM25), dense (multilingual-E5-base, IndoSBERT), hybrid (weighted-sum and RRF), and cross-encoder re-ranked retrieval on Indonesian hadith translations.

Sistem temu kembali informasi (information retrieval) hadis berbahasa Indonesia dengan pendekatan leksikal, semantik, hibrida, dan re-ranking.

## Contents

| File | Description |
|---|---|
| `queries.csv` | 100 Indonesian queries. Columns: `qid`, `query`, `type` (everyday-language / matching-vocabulary), `split` (dev / test). |
| `qrels.csv` | 4,173 judged query–document pairs (1,685 relevant). Columns: `qid`, `kitab`, `nomor`, `rel_A`, `rel_B`, `rel_final`. Documents are identified by collection and hadith number. |
| `semanticSearchHadist.ipynb` | Colab notebook with preprocessing, indexing, retrieval systems, evaluation, and statistical tests. |

## Corpus

The corpus is 38,102 Indonesian hadith translations from nine collections (Bukhari, Muslim, Abu Dawud, Tirmidhi, Nasa'i, Ibn Majah, Ahmad, Darimi, Malik).
**The translation text is not included in this repository.** It can be obtained from the
[hadith-api](https://github.com/gadingnst/hadith-api) repository (folder `books`), whose translations originate from [tafsirq.com](https://tafsirq.com).
A document is identified by `kitab` and `nomor` as they appear in that repository.

## Relevance judgments

Judgments are topical (a hadith is relevant if its content directly addresses the topic of the query). They do not assess authenticity, legal ruling, or interpretation.
`rel_A` was assigned by the first author, `rel_B` by a second annotator on a random sample of 1,047 pairs (25.1%), and `rel_final` is the final label.
Cohen's κ on the double-judged sample is 0.929. Neither annotator is a hadith specialist, and no expert audit was performed.

## How to run

1. Download the hadith translations from hadith-api and build a CSV with columns `kitab`, `nomor`, `terjemahan_id`.
2. Open the notebook in Google Colab (GPU recommended for dense retrieval and re-ranking).
3. Set the data path in the setup cell and run the cells in order.

## Citation

`[Isi setelah artikel terbit: penulis, judul, jurnal, tahun, DOI.]`

## License

Code: `[MIT]`. Queries and relevance judgments: `[CC BY 4.0]`.
The hadith translations are not covered by this license and remain subject to their original source.
