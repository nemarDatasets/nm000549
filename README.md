[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000549-blue)](https://doi.org/10.82901/nemar.nm000549)

# Prefrontal Cortex Asymmetry Modulation during Neurofeedback Training: fNIRS Dataset

Source: doi:10.5281/zenodo.15022476 (CC-BY-4.0). Authors as listed by the source: Ryosuke Hiyama, Tatsuo Hirata, Hiroki Sato.
References: https://doi.org/10.1109/ACCESS.2025.3552625

Prefrontal total-hemoglobin change recorded with the HOT-2000 headband during a laterality neurofeedback task (Main and Preliminary experiments; two days of 20 sessions per participant).

This BIDS-NIRS conversion holds 560 recording(s) from 14 participant label(s). Dataset type: derivative.

## What the data are
- Six HbT channels per session (left/right after skin-blood-flow removal; left/right 3 cm and 1 cm pairs), unit 'mMmm' as stated by the source (concentration change times path length), about 10 Hz.
- Device-computed moving averages, laterality indices, pulse rate, accelerometer and gyroscope are kept as SNIRF aux channels.
- Events: the upstream 'Mark' column (0 = Rest Period, 1 = Feedback Period) as rest/feedback segments.

## What was changed in conversion
- CSV exports converted to SNIRF; signal values unchanged.
- The 'Device time' column (smartphone clock) and all '#' header lines (including the headset Bluetooth address) are not copied; time is 'Headset time(sec)' shifted to start at 0.
- Subject labels: 'main' or 'prelim' plus the upstream ID number; sessions 'day1'/'day2'; run = session number within the day.

## Not stated by the source (left n/a, NaN or nominal)
- Optode positions (NaN). Source/detector indices are nominal, one pair per channel; the description column says which signal each channel is.
- Which day was the neurofeedback and which the placebo condition, per participant.
- Whether IDs in the Main and Preliminary experiments refer to the same people.
- Wavelengths: the files hold HbT only; probe/wavelengths is written as [0, 0], a placeholder required by readers, not an acquisition fact.

## Reading the files
These are processed SNIRF files whose only fNIRS quantity is HbT. Released MNE (1.13.2) does not read HbT; mne-python PR #14608 reads these channels as misc. h5py or pysnirf2 read them directly.

## Ethics
Ethics statement, verbatim from ieee_access_oa_pdf:10.1109/ACCESS.2025.3552625 (IEEE Xplore arnumber 10930884):

> This work involved human subjects or animals in its research. Approval of all ethical and experimental procedures and protocols was granted by the Ethics Committee of the Shibaura Institute of Technology. This study was approved by the Ethics Committee of Shibaura Institute of Technology.
