# Vate Annotated Corpus of Zazaki (VAC)

[![Website](https://img.shields.io/badge/web-vacorpus.com-1b365d)](https://vacorpus.com)
[![Version](https://img.shields.io/badge/version-2.5.2--beta-blue)](https://vacorpus.com/en/surum)
[![Language](https://img.shields.io/badge/ISO_639--3-zza-green)](https://vacorpus.com/en)

**Vate Annotated Corpus of Zazaki (VAC)** is an open-access academic linguistic corpus and query platform for Zazaki (Kirmanckî / Kirdkî / Dimilkî) written in the Vate orthography standard, annotated following **Universal Dependencies v2 (UD v2)** principles.

- **Live Platform:** https://vacorpus.com (`/tr`, `/en`, `/zza`, `/kur`)
- **Director & Coordinator:** Dr. Veysel Yildizhan ([ORCID: 0000-0002-0419-2789](https://orcid.org/0000-0002-0419-2789) · `vyildizhan@outlook.com`)
- **Technical Infrastructure:** Built on Next.js and SQLite (`better-sqlite3`), with software engineering and corpus processing assistance from **Claude** and **Gemini** AI systems.

---

## Corpus Statistics (`v2.5.2-beta`)

| Metric | Value |
| --- | --- |
| **Total Tokens** | 6,642,494 (deduplicated: 6,220,655) |
| **Sentences** | 552,610 |
| **Documents** | 4,536 |
| — *Kovara Vate* (Journal) | 1,497 articles across 83 issues |
| — *Newepel* (Newspaper, 2011–2017) | 2,946 articles across 100 issues |
| — Books | 93 books |
| **Distinct Word Forms** | 264,285 |
| **Distinct Lemmas** | 148,020 |

---

## Repository Contents (Public Metadata & Guidelines Only)

This public repository distributes **non-copyrighted metadata, quality benchmarks, and annotation documentation**:

- [`data/sources_catalog.csv`](data/sources_catalog.csv) — Bibliographic catalog of all 4,536 corpus items (`doc_key`, `corpus_group`, `issue_no`, `title`, `author`, `publisher`, `year`, `genre`, `standard`, `sent_count`, `token_count`; **no full texts**).
- [`data/quality_summary.json`](data/quality_summary.json) — Gold-standard evaluation metrics (`721` sentences / `9,185` tokens evaluated; held-out representative test split: `88.25%` UPOS accuracy across `2,748` tokens, `87.84%` on fresh batch 5).
- [`docs/ANNOTATION_GUIDELINES.md`](docs/ANNOTATION_GUIDELINES.md) — Summary of Zazaki UD v2 morphological and syntactic annotation conventions.
- [`CITATION.cff`](CITATION.cff) — Machine-readable citation metadata.

## Copyright & Access Policy

Full texts in VAC are included with publisher and author permissions under strict non-redistribution terms. Full-text reading and corpus downloads are disabled; however, **KWIC concordance snippets (±10 tokens)**, **frequency lists**, **collocations**, **n-grams**, **keyness**, and **bibliographic metadata** on https://vacorpus.com are freely accessible for academic research.

## Citation

> Vate Working Group. (2026). *vacorpus.com: Vate Annotated Corpus of Zazaki* (Version 2.5.2-beta). https://vacorpus.com
