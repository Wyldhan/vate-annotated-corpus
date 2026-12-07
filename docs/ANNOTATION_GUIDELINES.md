# Zazaki Annotation Guidelines (VAC · UD v2 Summary)

1. **Orthography Standard:** All texts follow the **Vate** standard (`ç, ê, î, ş, û` are distinct phonemic letters; diacritic-sensitive search distinguishes e.g. `kerdene` vs. `kerdêne`).
2. **Tokenization:** Lossless tokenization preserving `space_after`. Cliticized/apostrophized prepositions (`d'`, `m'`, `r'`, `b'`) are kept as single annotated tokens.
3. **UPOS Tagset (17 UD v2 tags):**
   - `ADP` tokens do not carry `Case=` features.
   - `DET` vs. `PRON` is disambiguated by nominal modification (`DET` before noun, `PRON` standalone).
   - Copulas and auxiliaries (`o, a, yo, ya, bî, est`) are tagged `AUX`.
   - Non-Zazaki words (Turkish, Kurmanji, etc.) are marked with `Foreign=Yes` and `Lang=` in `MISC` (not in `FEATS`).
   - `X` is reserved for unanalyzed foreign scripts or residual segmentation fragments.
4. **Morphological Features (`FEATS`):** Marks Zazaki-specific grammatical distinctions including `Gender` (`Masc`/`Fem`), `Number` (`Sing`/`Plur`), `Case` (`Nom`/`Obl`), `Ezafe=Yes`, `Voice=Erg`, `Polarity=Neg`, `Tense`, and `Person`.
5. **Lemmatization:** Three-tier resolution: (1) lexicon + affix analysis constrained by UPOS, (2) edit-script generalization model, (3) surface form fallback.
6. **Quality & Provenance:** Every token tracks its provenance (`MANUAL`, `GOLD`, `MODEL`, `LEXAUTO`, `SUFAUTO`, `EKKURAL`, etc.). `MANUAL` and `GOLD` tokens are protected from automated overwrites.
