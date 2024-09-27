# PT_WeeklyQC Module

## Summary
This module is intended to analyse attenuation corrected static PET scan of the Siemens Ge68 phantom (or similar) performed on a PET/CT. 

Analysis include calculation of activity in phantom during acquisition, estimation of average deviation from measured activity and uniformity in the measured uptake. Average and uniformity measures are given for three automatically selected axial slices in phantom, and further specified for each quadrant of each slice. Uniformity is determined using sd/mean over the slices or within slice (over each quadrant). 

This module may be used on other Ge68 phantom lengths but with a similar diameter (19 cm) as the Siemens Ge68.

## Status
Testing of release candidates.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* math
* os
* numpy
* datetime
* matplotlib.pyplot
* string
* ast
* pydicom / dicom


## Acquisition protocol
1) place the phantom on the scanner bed and fix
2) perform low dose CT scan for attenuation correction
3) acquire one bed PET scan of at least 5 min or 50M counts (preferable)
4) send only the serie with attenuation corrected PET to the WADQC server

## Selector
none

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
