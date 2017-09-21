
## Motivation

- Want to control which metrics will be displayed, independently of the metrics present in the Quick Look output
- Need to display additional information: label, description, units and reference 
- QLF needs to test the metric measurements against specifications in order to display red/green and generate alarms
- Don’t want to repeat QL configuration parameters in QLF (e.g WARNING and ALARM ranges)
- Need to associate a metric with a diagnostic plot 
- Want to group metrics by context for display purpose (e.g pre-processing, extraction)

This file is used by the QA apps in QLF, it can be understood as an abstraction layer between the information that Quick Look provides and the information that QLF needs for QA visualization.

## Format

The format of the metric display configuration file in YAML representation:

```yaml
BIAS:
  label: Overscan bias
  description: |
    Monitor stability of the overscan bias.
  unit: ""
  value: BIAS
  spec: DIFF_ALARM_RANGE
  app: qabias
  reference:
    url: http://desidatamodel.readthedocs.io/en/latest/QUICKLOOK/qa-getbias-CAMERA-EXPID.html
  tags:
    - pre-processing, camera

RMS:
  label: Read noise
  description: |
    Monitor stability of the read noise.
  unit: ""
  value: RMS
  spec: RMS_ALARM_RANGE
  app: rms
  reference:
    url: http://desidatamodel.readthedocs.io/en/latest/QUICKLOOK/qa-getrms-CAMERA-EXPID.html
  tags:
    - pre-processing, camera

SNR_LRG:
  label: Spectral S/N
  description: |
    S/N at fixed magnitude from the fit of the S/N vs. magnitude relation for LRGs compared
    to the ETC predictions. Ensures that the data meet the quality predicted by the ETC.
  unit: ""
  value: LRG_FIDMAG_SNR
  spec: FIDSNR_ALARM_RANGE
  app: qasnr
  reference:
      url: http://desidatamodel.readthedocs.io/en/latest/QUICKLOOK/qa-snr-CAMERA-EXPID.html
  tags:
      - spectra, sky_subtraction

QSO_SNR:
  label: Spectral S/N
  description: |
    S/N at fixed magnitude from the fit of the S/N vs. magnitude relation for QSOs compared to the ETC predictions.
    Ensures that the data meet the quality predicted by the ETC.
  unit: ""
  value: QSO_FIDMAG_SNR
  spec: QSO_FIDSNR_ALARM_RANGE
  app: qasnr
  reference:
      url: http://desidatamodel.readthedocs.io/en/latest/QUICKLOOK/qa-snr-CAMERA-EXPID.html
  tags:
      - sky subtraction, spectra
```