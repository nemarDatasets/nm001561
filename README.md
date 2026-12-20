# FREEFORM motor imagery and idle-state 22-channel EEG recording (Figshare 4990364)

Raw EEG motor imagery recording from 1 participant (`sub-01`), with 0 sessions and 1 continuous BrainVision EEG recording. The recording is 0.3969 hours long, uses task `FREEFORM`, contains 22 EEG channels, and was sampled at 200 Hz.

## Source
- Upstream record: https://doi.org/10.6084/m9.figshare.5554552.v1 (version 1)
- License: CC0-1.0

## Conversion
- Converted 1 `.mat` recording file to BIDS using MNE, signals unchanged.
- Participants: 1 (`sub-01`); sessions: 0.
- Recordings: 1 continuous BrainVision EEG recording (`task-FREEFORM`), 0.3969 hours.
- Channels: 22 EEG channels per recording; sampling rate: 200 Hz.

## Ethics
- All experiments were approved by the Ethics Committees of Toros University and Mersin University in the city of Mersin, Turkey (Kaya et al., 2018, *Scientific Data*, `doi:10.1038/sdata.2018.211`).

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
