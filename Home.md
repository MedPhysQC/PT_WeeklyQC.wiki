# PT_WeeklyQC Module

## Summary
This module is intended to analyse attenuation corrected static PET scan of the Siemens Ge68 phantom (or similar) performed on a PET/CT. 

Analysis include calculation of activity in phantom during acquisition, estimation of average deviation from measured activity and uniformity of the measured uptake. Average and uniformity measures are given for three automatically selected (or predefined) axial slices in phantom, and further specified for each quadrant of each slice. Uniformity is determined using average sd/mean over the slices or within slice (average over the quadrants). 

This module may be used with data acquired with other Ge68 phantom lengths and diameters than the Siemens Ge68 cylinders.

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
5) large axial FOV PET systemen can be assessed using multiple scans of repositioned phantom (each scan will be separately analysed in the module)

## Selector
none

### input data
The analysis module expects a dicom_series.

### config 
## consists of
* DATAVERIFICATION: items for checking DICOM tags
* PETQC_ANALYSIS: items for diameter and threshold_value (to distinghuish phantom from background counts) 
* PHANTOMACTIVIY: items for activity, date, calibration factor, halflive, phantom volume

### meta

### rules

## Analysis

## Results
