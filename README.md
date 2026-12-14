[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001420-blue)](https://doi.org/10.82901/nemar.nm001420)

# Data from: Encoding of speech modes and loudness in ventral precentral gyrus

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of 10 ms binned spike-band power (`100 Hz`) recordings from two human BrainGate2 clinical trial participants (`sub-T15` and `sub-T16`; four 64-channel Utah microelectrode arrays, 256 channels in ventral precentral gyrus), converted from Dryad (`doi:10.5061/dryad.2547d7x5w`, version `4`, `CC0-1.0`), Srinivasan et al. (`doi:10.1101/2025.05.30.657105`, *Nature Communications* `doi:10.1038/s41467-026-71284-4`).

Upstream Dryad `.mat` files store normalized and smoothed 10 ms binned `spikepow` trial epochs rather than raw 30 kHz broadband voltages. Each of the 16 task blocks (3.0807 header-measured hours total) is packaged as a discontinuous BrainVision iEEG recording (`RecordingType = "discontinuous"`) with trial boundaries and speech-mode cues in `*_events.tsv`.

## Scope: Converted vs Omitted

- **Converted**: All 16 task blocks (3.0807 h across 256 Utah-array channels `UTAH001`-`UTAH256` at 100 Hz): `sub-T15` (`ses-wordloudness` 5 runs, `ses-sentenceloudness` 2 runs) and `sub-T16` (`ses-wordloudness` 9 runs).
- **Omitted**: Secondary `threshcross`, `raw_threshcross`, and online decoder predictions (`logits`, `predicted_amplitude`, `decoder_*`) remain at the pinned Dryad release (`doi:10.5061/dryad.2547d7x5w`); 0 audio or video files exist in this release.

## Tasks and Labels

- `task-wordloudness`: Instructed-delay single-word speech across four loudness modes (`MIME`, `WHISPER`, `NORMAL`, `LOUD`).
- `task-sentenceloudness`: Closed-loop sentence-loudness evaluation blocks (`sub-T15`, blocks 11-12).

## Ethics

> This research was conducted as part of the BrainGate2 clinical trial (ClinicalTrials.gov: NCT00912041). Permission for the trial was granted by the U.S. Food and Drug Administration under an Investigational Device Exemption (Caution: Investigational device. Limited by U.S. federal law to investigational use) and approved by the Institutional Review Boards at Mass General Brigham (protocol #2009P000505), University of California, Davis (protocol #1843264), and Emory University (protocol #00003070).

Source: Srinivasan et al. (`doi:10.1101/2025.05.30.657105`).

## Limitations

- Signals are normalized/smoothed 10 ms binned `spikepow` at `100 Hz` (`units = n/a`), concatenated per block across trial epochs (`RecordingType = "discontinuous"`). 3D electrode coordinates are not provided (`n/a`).

## At a glance

- 2 participants (`sub-T15`, `sub-T16`); 3 sessions; 16 BrainVision iEEG recordings; 256 channels at 100 Hz; 3.0807 h total.
