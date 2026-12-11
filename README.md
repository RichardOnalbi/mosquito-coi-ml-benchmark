# Mosquito COI machine learning benchmark

This repository distributes a compact, versioned package for *Machine learning
for species identification using COI barcode libraries: a benchmark with
mosquitoes (Diptera: Culicidae)*, by Richard Hoyos López.

**[Download the complete code and results package](mosquito-coi-ml-benchmark-v0.1.0.zip)** (v0.1.0;
10,398,116 bytes; SHA-256
`a5340991f0e053649db50c8f1c5b2cf541d1da1cc92d98a27b5c056758321047`). Download and extract the ZIP to browse its Python scripts,
two executed Colab notebooks (`CNN1D_COLAB.ipynb` and
`BARCODEBERT_COLAB.ipynb`), split manifests, predictions, audited summaries,
tables and figures. The archive contains 184 files, including the archive's
own README, data-provenance notes and release notes.

The candidate library drew on 135,693 BOLD and GenBank mosquito COI records
of 500–800 bp. A homologous 501-nt window passed checks for 92,029 records.
The closed-set benchmark evaluated BLAST and eight machine learning methods
on 1,880 test fragments from 225 species. An additional species-held-out test
examined abstention for three systems. These are internal library benchmarks,
not field validation.

**Data boundary:** The downloadable archive contains no nucleotide FASTA or
bulk original BOLD/GenBank downloads. Reconstruct source records by identifier
and verify their hashes as documented inside the archive. Do not upload the
separate local `SEQUENCE_HOLD` archive while redistribution terms remain under
review. The available Colab input ZIP is not byte-identical to the ZIP recorded
by the BarcodeBERT run, although its scored FASTA and split-table members
match; the exact hashes are in the archive's `RELEASE_NOTES.md`.

Code is licensed under the [MIT License](LICENSE); original derived tables,
figures and results under [CC BY 4.0](LICENSE-DERIVED-RESULTS.md). Neither
license is assigned here to third-party source records. Citation metadata is
in [CITATION.cff](CITATION.cff). No article or data DOI is claimed yet.
