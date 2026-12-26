[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001169-blue)](https://doi.org/10.82901/nemar.nm001169)

# Raw data-Stacked autoencoders as new models for an accurate Alzheimer's disease classification support using resting-state EEG and MRI measurements

Eyes-closed resting-state EEG recordings released by the IRCCS SDN unit, converted to BIDS: 10 subject labels, 10 EDF recordings, about 0.9 hours in total (from the file headers).

## Source

Direzione Scientifica SDN (individual contributor listed on the Mendeley Data page: Giuseppe Noce). Mendeley Data, Version 1. https://doi.org/10.17632/xpx7x9zh4w.1 (CC-BY-4.0), https://data.mendeley.com/datasets/xpx7x9zh4w/1. The record's full description is "Raw data of the research work (unit SYNLAB SDN)". It links the article Ferri et al. (2021), Clinical Neurophysiology 132:232-245, https://doi.org/10.1016/j.clinph.2020.09.015.

All 10 upstream files (`SDN_001.edf` to `SDN_017.edf`, with gaps in the numbering) were converted, one per subject label. The MRI measurements named in the title are not part of the upstream record or of this dataset.

## Recordings

- Task: `task-rest`. The article reports that participants stayed relaxed with eyes closed
- Channels: 22 channels per recording (19 EEG in the 10-20 system, 2 EOG, 1 ECG)
- Deposited sampling rate: 128 Hz. The article reports recording rates of 128 to 1024 Hz across clinical units and offline band-pass filtering, down-sampling to 128 Hz and re-referencing for its analysis. The record does not say whether these files were processed before release
- No event files are provided
- The record does not say which subjects are patients or controls; `participants.tsv` lists labels only

## File layout

```text
dataset_description.json, participants.tsv, participants.json, README.md, CHANGES, LICENSE
sub-<label>/sub-<label>_scans.tsv
sub-<label>/eeg/sub-<label>_task-rest_eeg.edf, _eeg.json, _channels.tsv
derivatives/neuralreport/   automated quality-control report
```

## Conversion

The signal data were not filtered, resampled or re-referenced; the EDF header date, patient and recording fields were anonymised.

## Ethics

The linked article states, for its whole clinical, EEG and MRI data (several clinical units):

> Local institutional ethics committees have endorsed the information collection and the analysis for scientific reasons. In accordance with the World Medical Association Code of Ethics (Declaration of Helsinki), each participant or caregiver subscribed a written informed consent.

The statement does not name a committee or a protocol number, so `EthicsApprovals` is left out of `dataset_description.json`. The Mendeley record itself has no ethics statement.

## Licence

CC-BY-4.0; see `LICENSE`.
