[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001522-blue)](https://doi.org/10.82901/nemar.nm001522)

# Spontaneous mimicry of live facial expressions: A biological mechanism for emotional contagion

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1098%2Frstb.2021.0472-blue)](https://doi.org/10.1098/rstb.2021.0472)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.
## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. The values are those of the release, unchanged.
- The repository record (doi:10.5061/dryad.dz08kps16) says: "Raw optical density variations were acquired at three wavelengths of light (780 nm, 805 nm, and 830 nm), which were translated into relative chromophore concentrations using a Beer-Lambert equation (Hazeki and Tamura 1988, Matcher, Elwell et al." Source format as read by the converter: signal tables.
## Overview

Observation of live facial expressions typically elicits similar expressions (facial mimicry) accompanied by shared emotional experiences (emotional contagion); the source release examines how emotional contagion and facial mimicry are functionally linked during live dyadic interaction.


## Citation and contact

Hirsch, Joy. "Spontaneous mimicry of live facial expressions: A biological mechanism for emotional contagion". https://datadryad.org/dataset/doi:10.5061/dryad.dz08kps16. This deposit is a BIDS-NIRS conversion of Dryad version 3 of that release.

## Source

- Repository: Dryad (dryad:10.5061/dryad.dz08kps16)
- Dataset DOI: https://doi.org/10.5061/dryad.dz08kps16
- URL: https://datadryad.org/dataset/doi:10.5061/dryad.dz08kps16
- Version converted: Dryad version 3, the 8 November 2022 public snapshot (https://datadryad.org/api/v2/versions/205117). The same version is pinned in dataset_description.json (SourceDatasets).
- Creators (repository metadata): Hirsch, Joy
- Publication year: 2022
- Licence stated by the source: CC0-1.0 (https://creativecommons.org/publicdomain/zero/1.0/legalcode)
- Associated paper: doi:10.1098/rstb.2021.0472 (Neural mechanisms for emotional contagion and spontaneous mimicry of live facial expressions)


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC0-1.0 (matching the open licence declared by the source repository).
- Ethics approvals recorded in dataset_description.json: All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC no. 1501015178).


## At a glance

- 22 participants (`sub-01`..`sub-22`); 0 sessions; 131 SNIRF recordings; task: facialmimicry; device (sidecar): Shimadzu LABNIRS; sampling rate 30.3 Hz (`30.3 Hz`, sidecar SamplingFrequency 30.303).
- Channels per recording: 342 or 360. Each recording holds 114 or 120 source-detector triplets, each with 3 haemoglobin signals (HbO, HbR, HbT), giving 342 (114 × 3) or 360 (120 × 3) channels. 36 recordings (sub-11..sub-16) have 342 channels and 95 recordings have 360 channels.
- The `*_nirs.json` sidecars report NIRSChannelCount as HbO plus HbR only (240 or 228), and MiscChannelCount as the HbT channels (120 or 114).
- Total duration: 6.971 h.

## Contents of this copy

- Recordings converted: 131 of 131 selected (table files in the release); subjects: 22; total duration: 6.971 h.
- Recording files found in the source release: 131, all in table format. All were converted.
- Other files in the source release, not converted: 289 CSV files and 132 files without an extension. They remain available from the source repository.
- Tasks (BIDS task labels): facialmimicry.
- Signal type: haemoglobin concentration changes (from the table names and headers).
- BIDS channel types in the converted files: NIRSCWHBO (HbO), NIRSCWHBR (HbR), and MISC (HbT). channels.tsv units are mM.cm (see Data provenance for the basis).

## Reproducibility and conversion scripts

This deposit does not bundle conversion, processing or quality-control code. No scripts directory is included, and no conversion script can be run from this repository. The files in this deposit are the converted BIDS data and the NeuralReport QC output (`derivatives/neuralreport/`). The conversion is described in the Conversion section below. To reproduce the data, start from Dryad version 3 (https://datadryad.org/api/v2/versions/205117) and apply the steps described in Conversion and Known gaps. Paper comparisons are described under Paper and verification; their working files are not part of this deposit.

## Directory layout

```
CHANGES
LICENSE
README
dataset_description.json
participants.json
participants.tsv
task-facialmimicry_events.json
derivatives/
  neuralreport/            NeuralReport QC summary (README.md, dataset_description.json, report.html, summary.json)
sub-01/ ... sub-22/
  nirs/                    per subject: *_coordsystem.json, *_optodes.tsv, and for each run *_channels.tsv, *_events.tsv, *_nirs.json, *_nirs.snirf
```

The repository also holds hidden git and NEMAR configuration files (`.bidsignore`, `.gitattributes`, `.gitignore`, `.github/`, `.nemar/`).

## Participants

- participants.tsv lists the 22 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Each `participant_id` (`sub-01`..`sub-22`) corresponds to one hyperscanning dyad folder (`PXX`) from the source release containing simultaneous recordings of both partners (the linked paper reports the final analyzed cohort of twenty dyads; channel A/B split details are documented under Conversion below).

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Hyperscanning NIRS exports (one file per run, two participants per file): row 1 'CH<k>' labels, row 2 'time,flag,mark' then OxyHb/DeoxyHb/TotalHb per channel from the 4th column; time in s; column 'flag' holds the triggers.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.

## Data provenance

Acquisition facts that the recording files do not state, with where each value comes from. Confidence: stated (the release), paper (associated paper), device-spec (manufacturer specification of the named model), software-convention (documented export convention of the software that wrote the files), derived-from-data (a test on the data).

| Fact | Value | Source | Quote | Confidence |
|---|---|---|---|---|
| Device | Shimadzu LABNIRS | https://doi.org/10.1098/rstb.2021.0472 (Hirsch et al. 2023 Phil Trans R Soc B, PMC9985973) | an 80-fibre multichannel, continuous-wave fNIRS system (LABNIRS, Shimadzu, Kyoto, Japan) | paper |
| Hemoglobin unit | mM*cm | https://www.shimadzu.com/an/sites/shimadzu.com.an/files/pim/pim_document_file/brochures/22410/c297-e089.pdf (Shimadzu brochure C297-E089C) | Brochure p.4 "the change in Hb (change in Hb concentration multiplied by the path length) is determined instead"; p.13 axis "Hb concentration fluctuations (mM cm)"; Noah 2015: "total-Hb) concentration changes as ΔoxyHb, ΔdeoxyHb, and ΔtotalHb respectively in an arbitrary unit (μM cm) using the following equations: ΔoxyHb = -1.4887 × Δabs 780 + 0.5970 × Δabs 805 + 1.4847 × Δabs 830" | software-convention |
| Wavelengths (nm) | 780, 805, 830 | https://doi.org/10.1098/rstb.2021.0472 (Hirsch et al. 2023 Phil Trans R Soc B, PMC9985973) | Raw optical density variations were acquired at three wavelengths of light (780, 805 and 830 nm) | paper |
| Sampling frequency (Hz) | 30.3 | a release file (.csv) (time column) | time steps 0.000, 0.033, 0.066, 0.099, 0.132 s | derived-from-data |
| Channel layout | col1 time, col2 trigger (flag), col3 unused (mark), then OxyHb,DeoxyHb,TotalH... | a release file (.md) | The first 60 channels are for participant A and the last 60 channels are from participant B. ... The first column contains time information. The 2nd column contains the trigger information ... The information in the 3rd column is not used. | stated |
| Path length | sd_distance_mm=30; dpf=None | https://doi.org/10.1098/rstb.2021.0472 (Hirsch et al. 2023 Phil Trans R Soc B, PMC9985973) | Optode distances of 3 cm were designed for the 60 cm cap but were scaled equally to smaller caps. | paper |

- Flag: Hemoglobin unit, Sampling frequency (Hz) not stated by the release or its paper; the value comes from the device specification, a software convention or a test on the data (see Confidence), not from the dataset.
- Sampling frequency (Hz): 1/0.033 s = 30.3 Hz; paper: "Signals were recorded at 30 Hz."
- Path length: Smaller caps (56.5/54.5 cm) scale the distance proportionally (~28-27 mm); no DPF stated.

## Known issues

- Each subject is a pair of people (dyad): the release states that the first 60 channels belong to participant A and the last 60 to participant B, but gives no split for the 114-channel files of sub-11..sub-16.
- Paper/report check, placement.n_sources: the paper states 40 (doi:10.1098/rstb.2021.0472, page 5, paragraph 27); the deposited data show 120, 114 (match note: 80-fibre system shared by the dyad; the release README gives 40 optode locations per participant, so 40 emitters + 40 detectors is likely the dyad total). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_detectors: the paper states 40 (doi:10.1098/rstb.2021.0472, page 5, paragraph 27); the deposited data show 120, 114 (match note: see n_sources). The data were kept as released (raw data are the reference).
- Paper/report check, placement.n_channels: the paper states 58 (doi:10.1098/rstb.2021.0472, page 5, paragraph 27); the deposited data show 120, 114 (match note: per participant; the release files hold 60 channels per participant). The data were kept as released (raw data are the reference).
- Paper/report check, participants.n: the paper states 40 (doi:10.1098/rstb.2021.0472, page 4, paragraph 19); the deposited data show 22 (match note: 20 dyads). The data were kept as released (raw data are the reference).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 2358 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Events come from column 2 ('flag') of the NIRS tables, which the release README describes as the trigger column matching the results logs ('s' start, 'e' end, and 'a','b','c' events repeated 6 times per run). In the files every trigger has the same code 1088, so trial_type cannot tell s/e/a/b/c apart; use the results/*.csv logs of the release to label them. Code 2 marks the first sample of each file. Column 3 ('mark') is unused (all zero).

## Known gaps

- each file holds a dyad: README states the first 60 channels are participant A and the last 60 participant B (363-column files); the 36 files with 345 columns (114 channels, sub-11..sub-16) have no stated A/B split. The BIDS subject is the pair folder P<nn> and all channels are kept in one recording.
- triggers all carry code 1088 in the NIRS files; their s/e/a/b/c identity is only in the results logs (not converted).
- signals are relative to the first sample (first row all zero); no source/detector pairs (channel k = k-th triplet); the release has per-participant 3D optode position files (A/B origin/others csv) that were not converted because no channel-to-optode table exists; OpenFace and rating files not converted.
- runs are numbered in file-time order, not by the source run number. Source runs 1-3 = A watches B, 4-6 = B watches A (release README). sub-01: the source run 1 failed (README), so BIDS run-1..5 = source run2A, run3A, run4B, run5B, run6B (BIDS run-1,2 A watches B; run-3,4,5 B watches A). sub-18: a bad run 4B is not in the release and run 4B was re-recorded last, so BIDS run-4,5,6 = source run5B, run6B, run4B. All other subjects: BIDS run-k = source run k (FilesIncluded.csv).

## Quality checks (version 1.0.1)

- derivatives/neuralreport/ holds the NeuralReport QC summary for this deposit: qc_passed true, 22 participants, 131 recordings, 6.9714 recording hours (summary.json).
- Unit check: the Hb unit (mM.cm) is a convention of the acquisition software and is not stated in the release. A unit check on the values flagged that the magnitudes fit this unit range only loosely, and that the channel layout varies between files (342 or 360 channels, see Known gaps). Values were kept as released.

## Paper and verification

- Paper: Joy Hirsch (first author) (2023). Neural mechanisms for emotional contagion and spontaneous mimicry of live facial expressions. Philosophical Transactions of the Royal Society B Biological Sciences. https://doi.org/10.1098/rstb.2021.0472
- Association with this dataset: confirmed (data statement: Dryad dz08kps16 record reproduces the paper's methods (LABNIRS, 3 wavelengths, cap, nasion placement); its README describes two-participant files; N: 20 dyads (40 participants) / deposit 22 sub-* labels, each one dyad file (README); 131 recordings; task: live face watching / movie watching (facial mimicry, emotional contagion) / deposit TaskName facialmimicry; device: Shimadzu LABNIRS, 780/805/830 nm, 30 Hz, 58 channels per participant / deposit 120 or 114 channels per dyad file (60 per participant), 30.3 Hz; authors: Hirsch J. et al. (Yale) / deposit Authors: Hirsch, Joy).
- Checked against this deposit (comparison of the deposit values with the paper, listed under Known issues and in the facts below).
- Agrees (1): device.sampling_rate_hz (30).
- Filled in from the paper (3): Manufacturer = Shimadzu in *_nirs.json (131 files) (doi:10.1098/rstb.2021.0472, page 4, paragraph 25); ManufacturersModelName = LABNIRS in *_nirs.json (131 files) (doi:10.1098/rstb.2021.0472, page 4, paragraph 25); EthicsApprovals = All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC no. 1501015178) in dataset_description.json (doi:10.1098/rstb.2021.0472, page 4, paragraph 20).
- Stated by the paper, not in the BIDS metadata of this deposit (not written into data or participant files) (9): device.wavelengths_nm (780, 805, 830); placement.sd_distance_mm (30); placement.holder (extended head-coverage fNIRS cap, three sizes (60, 56.5, 54.5 cm)); placement.digitized (yes); placement.digitizer (structure.io 3D scanner (Occipital)); participants.age_mean (26.3); participants.age_sd (10.5); participants.age_unit (years); participants.population (adults).
- Disagrees (4): placement.n_sources: deposit 120, 114, paper 40; placement.n_detectors: deposit 120, 114, paper 40; placement.n_channels: deposit 120, 114, paper 58; participants.n: deposit 22, paper 40. The data were kept; see Known issues.
- Ethics (paper): "All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC no. 1501015178)" (doi:10.1098/rstb.2021.0472, page 4, paragraph 20); consent: "All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee".
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 131 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Source files not included in this release

The original upstream files that the BIDS conversion was made from (2 x .json) are not part of this release; only the converted BIDS data are. The exact upstream source is cited in SourceDatasets and in the Source section above.
