# Gamma-Spectrum-Energy-Calibration-Drift-Correction
Gamma Spectrum Energy Calibration Drift Correction
You are given six gamma-ray spectra from a germanium detector in /app/data/spectrum_01.csv to spectrum_06.csv. Each file has two columns, channel and counts, with 4096 channels. The detector's energy scale drifts slowly between measurements, so each file has its own linear calibration: energy (keV) = offset + gain × channel. The nominal calibration is offset = 2.0 keV and gain = 0.75 keV per channel, but the true values differ in every file.

/app/data/reference_lines.json lists six known gamma-line energies (keV) that appear as peaks in every spectrum. Each spectrum also contains three additional peaks of unknown origin.

For each spectrum, determine its calibration using the reference lines, then convert every detected peak to energy using that calibration.

Write /app/output.json in this format:

{
  "spectrum_01.csv": {
    "offset": <float, keV>,
    "gain": <float, keV per channel>,
    "peaks_keV": [<float>, ...]
  },
  ...
}

peaks_keV must list every peak in that spectrum (reference and unknown), in ascending order, rounded to two decimals, with no spurious peaks.
