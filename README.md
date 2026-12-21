[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001711-blue)](https://doi.org/10.82901/nemar.nm001711)

# Resting-state EEG recordings in 20-30-year-old and 65-75-year-old healthy humans

## What this dataset is

BIDS (derivative) EEG dataset: Resting-state EEG recordings in 20-30-year-old and 65-75-year-old healthy humans (DOI 10.5281/zenodo.3875159).
This deposit contains 33 participants; 33 EEG recordings (one per participant); task rest; 128-ch Biosemi ActiveTwo @512 Hz; approximately 4.23 h total.
Source record: https://zenodo.org/records/3875159 (CC-BY-4.0), associated publication https://doi.org/10.3389/fnagi.2021.704362.

## Conversion scope and participants reconciliation

- Source record Zenodo 3875159 (Version 1, DOI 10.5281/zenodo.3875159) contains 34 subject IDs in its file listing. 33 were converted to BIDS; sub-411 was omitted because its .vmrk marker file was missing (documented in original conversion log and retained from upstream).
- Paper J. et al. (2021) 10.3389/fnagi.2021.704362 recruited 48 participants (21 young 20-30 y plus 27 older 65-75 y), but the Zenodo deposit provides fewer recordings (34 IDs listed, 33 converted here). The difference between the paper's 48 and the deposit's 34/33 is therefore that the public record deposits fewer recordings than the paper reports.
- participants.tsv contains 33 rows = 33 converted participants; age_group column is all n/a because the upstream Zenodo metadata does not include per-participant age-group labels, only the overall title states two age groups. The title and task-rest description retain the age-group information from the record; participants.tsv does not assign age-group to avoid fabricating.
- Included: all BrainVision triplets (.vhdr/.vmrk/.eeg) found in the upstream record except sub-411 (missing .vmrk), renamed to BIDS with no signal alteration other than the depositors' offline downsampling to 512 Hz via Biosemi decimator (documented in dataset_description.json GeneratedBy).
- Not included: sub-411 (missing .vmrk) omitted, original un-decimated data (if any) not included, extra metadata files (e.g. demographics) not present in upstream record.

## Events handling and de-duplication

Upstream .vmrk files carry synonymous French/abbreviation markers at the same sample (e.g., `BegF1` + `BegRSf` both mark eyes-closed start; `EndF1` + `EndRSf` mark eyes-closed end; `BegO1` + `BegRSo` mark eyes-open start; `EndO1` + `EndRSo` mark eyes-open end). The initial converter mapped both synonymous raw markers to the same BIDS `trial_type` label (`eyes-closed-start`, `eyes-closed-end`, `eyes-open-start`, `eyes-open-end`) without deduplicating, producing exact duplicate `(onset, duration, trial_type)` rows (228 extra rows across 19 of 33 subjects).

Fix in this release: `*_events.tsv` files are deduplicated by `(onset, trial_type)` keeping the first occurrence (`396` rows total = `12` rows per subject across 6 alternating 1-minute blocks). Consistent raw marker mapping matching `task-rest_eeg.json` `Instructions` and `task-rest_events.json`:

- `BegF1` / `BegRSf` → `eyes-closed-start`
- `EndF1` / `EndRSf` → `eyes-closed-end`
- `BegO1` / `BegRSo` → `eyes-open-start`
- `EndO1` / `EndRSo` → `eyes-open-end`

Note that block transitions occur at the same sample (for example, `EndF1` + `EndRSf` ending an eyes-closed block and `BegO1` + `BegRSo` starting an eyes-open block share an onset, and `EndO1` + `EndRSo` ending an eyes-open block coincides with `BegF1` + `BegRSf` starting an eyes-closed block). The full definition is declared in `task-rest_events.json` and `task-rest_eeg.json`.

## Channels

128 EEG channels per recording (Biosemi ActiveTwo, 512 Hz, units µV, reference CMS/DRL; listed in each `*_channels.tsv`).

## Task

task-rest: resting-state eyes-open/eyes-closed alternating 1-min blocks (6 blocks). Instructions: "Rest with eyes closed/open as indicated". See task-rest_eeg.json for details.

## Ethics

Human subjects research was approved by the Cantonal Ethics Committee (Vaud, Switzerland, Protocol No 384/15).

## Citation

Adeline Jabès, Giuliana Klencklen, Paolo Ruggeri, Pamela Banta Lavenex, Pierre Lavenex. "Resting-state EEG recordings in 20-30-year-old and 65-75-year-old healthy humans". https://zenodo.org/records/3875159 (CC-BY-4.0).

## HowToAcknowledge

Please cite Zenodo DOI 10.5281/zenodo.3875159 and paper https://doi.org/10.3389/fnagi.2021.704362

## SourceDatasets

- DOI 10.5281/zenodo.3875159 Version 1

## Licence and ethics status (2026-12-15)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics: Human subjects research was approved by the Cantonal Ethics Committee (Vaud, Switzerland, Protocol No 384/15).

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: dataset overview, participant reconciliation, event deduplication notes, channels, ethics, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: official CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: participant table (33 participants).
- `task-rest_eeg.json` and `task-rest_events.json`: dataset-level EEG metadata and event level definitions.
- `sub-*/eeg/`: 33 continuous 128-channel 512 Hz BrainVision resting-state EEG recordings with sidecars, channel tables, and deduplicated event tables.
- `derivatives/neuralreport/`: automated NeuralReport quality-control summary.
- `.github/workflows/` and `.nemar/metadata.json`: repository validation workflows and NEMAR catalog metadata.
