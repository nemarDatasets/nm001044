[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001044-blue)](https://doi.org/10.82901/nemar.nm001044)

# Effect of habitual physical activity on motor performance and prefrontal cortex activity during implicit motor learning

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the block-averaged haemodynamic response of one participant for one block (Homer `*_HRF.txt` export from the upstream folder `fNRIS/Raw Homer Data`).

The OSF record has no description. The associated paper (doi:10.7717/peerj.18217) gives the processing, ending with: "Lastly, the signal for each channel during the task condition was normalised to the preceding 5 s of the baseline (fixation) condition (hmrBlockAvg; trange = –5.0, 30.0)." Before that it lists motion correction, "a bandpass filter (hmrBandpassFilt; high-pass = 0.01, low-pass = 0.50)" and conversion "to concentration changes using the modified Beer-Lambert Law (hmrOD2Conc; ppf = 6.0, 6.0)".

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 24 participants, 240 files. Task labels (files): nirs (240).
- Each file is one averaged response of 35.1 s sampled at 10 Hz: HbO, HbR and HbT concentration changes per source-detector channel (channels.tsv labels the unit M, mol/L; the source export does not state a unit and values are of order 1e-6).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://osf.io/tzpvk/ (doi:10.17605/osf.io/tzpvk), licence CC-BY-4.0.
- Record creators: Fu-Miao Tan; Wei-Peng Teo; Jessie Siew Pin Leuk; Alicia Goodwill.
- Associated paper(s): https://doi.org/10.7717/peerj.18217

## Ethics
The study was approved by the Nanyang Technological University Institutional Review Board (IRB-2021-603) and carried out in accordance with the declaration of Helsinki. All participants provided written informed consent prior to conducting the session. (pmc_html:PMC11542559 (doi:10.7717/peerj.18217 explicitly citing 10.17605/OSF.IO/TZPVK))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 240 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
