[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001279-blue)](https://doi.org/10.82901/nemar.nm001279)

# Phase-modulated Corticomuscular Coherence In Stroke

## Overview

Longitudinal 1,000 Hz 256-channel high-density scalp electroencephalography (`EEG`, EGI HydroCel Geodesic Sensor Net 256 1.0 + vertex `VREF`) and concurrent 8-channel bilateral upper-extremity surface electromyography (`EMG`, EGI Physio Box 1.0: bilateral first dorsal interosseous [`FDI`], extensor digitorum, flexor digitorum, and biceps brachii) recorded from 27 adults with radiologically confirmed ischemic or hemorrhagic hemiparetic stroke performing a sustained precision isometric grip task (`20%` MVC, `5 s` contractions across `2` blocks of `20` trials/block) with their stroke-affected hand near inpatient rehabilitation facility (`IRF`) admission (`ses-visit1`, `21` sessions) and discharge (`ses-visit2`, `26` sessions; `47` sessions / `56` continuous recording segments, `8.8954` hours total), curated into BIDS-EEG BrainVision (`IEEE_FLOAT_32`) format from version-pinned UNC Dataverse V1.0 (`doi:10.15139/S3/2MFWKR`; Mark, Gangwani, Riddle, & Cassidy, *IEEE Transactions on Neural Systems and Rehabilitation Engineering*, 2026, `10.1109/TNSRE.2026.3685567`, `PMC13220413`).

## Cohort, Longitudinal Sessions, and Upstream File Inventory (`UNC Dataverse V1.0`)

- **Participant coverage (`27` of `30` enrolled cohort members)**: Upstream `Participant_Table.tab` documents `30` enrolled stroke patients (`S001`–`S030`, age `51–85` years). Exactly `21` participants completed the affected-hand grip EEG/EMG recording at `ses-visit1` (`Visit1_raw_EEG_stroke_affected_hand.zip`) and `26` at `ses-visit2` (`Visit2_raw_EEG_stroke_affected_hand.zip`), spanning `27` unique participants (`sub-*` directories and `participants.tsv`). Enrolled participants `S012`, `S015`, `S021` have `"No"` for both `RawEEGAffectedHandVisit1` and `RawEEGAffectedHandVisit2` in `Participant_Table.tab` (no `.mff` recordings deposited upstream) and are therefore omitted from `participants.tsv`.
- **Format conversion & non-padded continuous blocks (`56` runs)**: Upstream EGI `.mff` bundles (`Net Amps 400`, `Net Station Acquisition 5.4.2`) were converted into date-scrubbed `IEEE_FLOAT_32` BrainVision triplets (`.vhdr`/`.eeg`/`.vmrk`) so all `56` recordings pass binary privacy screening while stripping internal Net Station XML acquisition timestamps, hardware serial numbers, and macOS `__MACOSX` resource forks. Where Net Station paused acquisition between the two 20-trial grip blocks (`epochs.xml` > 1 epoch), each continuous acquisition block is stored as `run-01`, `run-02`, etc., avoiding zero-padded gap inflation.
- **3D sensor coordinates & clinical phenotypes**: Per-session 3D HydroCel GSN 256 sensor coordinates and anatomical fiducials (`LPA`, `NAS`, `RPA`) from `coordinates.xml` are preserved in `*_electrodes.tsv` and `*_coordsystem.json`. Stroke etiology, lesion hemisphere/volume, affected extremity, IRF stay length, Upper Extremity Fugl-Meyer (`UEFM`), Montreal Cognitive Assessment (`MoCA`), and IRF Quality Indicators (`QI`) from `Participant_Table.tab` are integrated into `participants.tsv`. Downstream MATLAB scripts (`pmCMC_code.zip`, containing `pmCMC_distribute.m`, `sliding_coherence.m`, `PACz_all3_JR.m`, and `hilbertTransform_JR.m`) and `READ_ME.docx` are omitted from the raw BIDS tree and referenced via `SourceDatasets`.
- **Authors note**: `dataset_description.json` `Authors` matches the UNC Dataverse V1.0 creator metadata (`["Jessica Cassidy"]`), while the companion IEEE TNSRE article is authored by Jasper I. Mark, Rachana Gangwani, Justin Riddle, and Jessica M. Cassidy (`10.1109/TNSRE.2026.3685567`).

## Acquisition, Channels, and Task Label Key

- **Task (`task-grip`)**: Sustained precision isometric handgrip with the stroke-affected hand on a handheld dynamometer at `20%` MVC for `5 s` per trial with real-time visual force feedback across `2` blocks of `20` trials/block (`Mark et al., 2026`, Sec. II-B).
- **Channels (`257` `EEG` + `8` `EMG` = `265` channels at `1000 Hz`, `PowerLineFrequency = 60 Hz`)**: `E1`–`E256` (`HydroCel GSN 256 1.0`), `VREF` (online vertex `Cz` reference), and 8 Physio Box 1.0 bipolar surface `EMG` channels (`Left Extensor`, `Left Flexor`, `Left Interossei`, `Left Biceps`, `Right Extensor`, `Right Flexor`, `Right Interossei`, `Right Biceps`, all in `µV`).
- **Events (`*_events.tsv` / `events.json`)**: All `3550` Net Station digital input (`DIN`) stimulus markers (`D127` (`1658`), `D183` (`1`), `D251` (`111`), `D254` (`1`), `D255` (`1775`), `IBEG` (`2`), `IEND` (`2`)) from `Events_*.xml` are preserved at millisecond precision; because an explicit DIN-code lookup table is not provided in the upstream Dataverse V1.0 deposit, raw DIN codes are retained with `"not documented upstream"`.

## Ethics and Provenance

- **Ethics Approval** (`10.1109/TNSRE.2026.3685567`, Methodology — Participants): "The present study was a prospective observational study approved by the Institutional Review Board of the University of North Carolina at Chapel Hill. All participants provided written informed consent prior to enrollment."
- **Source Dataset (version-pinned V1.0)**: https://doi.org/10.15139/S3/2MFWKR (`10.15139/S3/2MFWKR`, Version `1.0`, `CC0-1.0`)
- **Companion Publication**: https://doi.org/10.1109/TNSRE.2026.3685567 (`PMC13220413`)

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).

