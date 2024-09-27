# PT_WeeklyQC Module

## Summary
This module is intended to analyse attenuation corrected static PET scan of the Siemens Ge68 phantom performed on a PET/CT. Analysis include calculation of activity in phantom during acquisition, calibration deviation from measured activity and uniformity in the measured uptake. This module may be used on other Ge68 phantom lengths but with a similar diameter (19 cm) as the Siemens Ge68.

## Status
Not released.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* numpy
* pydicom / dicom
* datetime
* ast

## Acquisition protocol

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis are provided.

The config describes 3 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **phantomActivity** ...
* **dataVerification** ...
* **petQC_analysis** ...

### meta

### rules

## Analysis

## Results
