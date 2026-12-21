[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001561-blue)](https://doi.org/10.82901/nemar.nm001561)

# A large electroencephalographic motor imagery dataset for electroencephalographic brain computer interfaces (Experiment FREEFORM-2States subset)

Raw EEG recording from 1 participant (`sub-01`) making voluntary left or right hand key strokes, with 0 sessions and 1 continuous BrainVision EEG recording (`sub-01_task-FREEFORM_eeg.vhdr`/`.vmrk`/`.eeg`, 25.15 MB binary). The recording is 0.3969 hours (1,428.995 s) long, uses task `FREEFORM`, contains 22 EEG channels (0 EOG/ECG/EMG/MISC/TRIG channels), and was sampled at 200 Hz.

This subset is the FREEFORM item of the Kaya et al. (2018) collection: voluntary left or right hand key strokes, not motor imagery. It belongs to that motor imagery EEG collection, and the dataset Name keeps the collection title.

This copy has no event markers: the `.vmrk` file lists no markers and there is no `events.tsv`, so the left and right key-stroke states are not labelled.

## Source
- Upstream record: https://doi.org/10.6084/m9.figshare.5554552.v1 (version 1), part of the 75-session motor imagery EEG BCI collection (`doi:10.6084/m9.figshare.c.3917698`) described in Kaya et al. (2018, *Scientific Data*, `doi:10.1038/sdata.2018.211`, `PMC6190745`).
- License: CC0-1.0

## Conversion
- Converted 1 `.mat` recording file (FreeForm two-state paradigm: voluntary left or right hand key strokes) to BIDS using MNE (`MNE-BIDS`), signals unchanged, anonymized as `sub-01`.
- Participants: 1 (`sub-01`; `age`/`sex`/`handedness`/`weight`/`height` recorded as `n/a`); sessions: 0.
- Recordings: 1 continuous BrainVision EEG recording (`task-FREEFORM`), 0.3969 hours (1,428.995 s).
- Channels: 22 `EEG` channels (`EEG001`–`EEG022`) per recording; sampling rate: 200 Hz; `PowerLineFrequency`, `EEGReference`, `EEGGround`: `n/a`.

## Ethics
- Kaya et al. (2018, *Scientific Data*, `doi:10.1038/sdata.2018.211`, `PMC6190745`) explicitly documents the FreeForm recording sessions in Figshare collection `doi:10.6084/m9.figshare.c.3917698` (linked from `doi:10.6084/m9.figshare.5554552.v1`) and states:
  > "All experiments were approved by the Ethics Committees of Toros University and Mersin University in the city of Mersin, Turkey. 13 individuals between the ages of 20 and 35 participated in the study. The participants were all healthy volunteers from students studying in the engineering and science programs of Toros University and Mersin University. ... All participants were informed about the purpose and the procedures of the experiments and had given written consent to the collection of data. The names of all participants have been hereby anonymized."

## Directory layout

```text
LICENSE
dataset_description.json
participants.tsv
participants.json
CHANGES
derivatives/
└── neuralreport/
    ├── README.md
    ├── dataset_description.json
    ├── report.html
    └── summary.json
sub-01/
├── sub-01_scans.tsv
└── eeg/
    ├── sub-01_task-FREEFORM_channels.tsv
    ├── sub-01_task-FREEFORM_eeg.eeg
    ├── sub-01_task-FREEFORM_eeg.json
    ├── sub-01_task-FREEFORM_eeg.vhdr
    └── sub-01_task-FREEFORM_eeg.vmrk
```
