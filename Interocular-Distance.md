# **How to Measure Interocular Distance**

This wiki details the steps to hand draw interocular or eye distance on structural T1 scans in the application FSL for any protocol (this wiki uses examples from GO). This is done to obtain the distance measurement between the eyes (interlens).  

Note: It may not be possible to calculate interlens distance on all subjects (if the lens is not visible on one or both sides). In these instances the nasal bone should be located independently and steps 6-8 should be completed. 

See wiki [Olfactory Bulb Drawing and Measurement](https://github.com/PennBBL/ONM/wiki/Olfactory-Bulb-Drawing-and-Measurement) for more information on using FSL to obtain measurements.  

## **Output:**  

* Subject-specific inter orbital distance masks:   

  `BBLID_interorbit.nii.gz`  
* Subject-specific inter lens distance masks:   

  `BBLID_interlens.nii.gz`  

## **Steps:**

1) Load data into FSL  

2) Create a 'mask' of original data on which to draw interlens distance.  

3) On the axial slice locate the medial slice running through the lens of the eye (or nearest slice on which both left and right lenses are visible). 

4) On the coronal slice draw a straight line (label with #1 red color in FSL) from the middle of the right lens to the middle of the left lens (adjust location of start/end point to ensure drawing a straight line).   

Interlens lenth complete. Save as BBLID_interlens.nii.gz and close.  

5) Create a 'mask' of original data on which to draw interorbit distance.  

6) Move posterior to the lens approximately 7-8 slices (7-8mm) until reaching the nasal bone (white structure below the orbital frontal cortex/olfactory bulbs--bulbs not necessarily visible).  

7) Draw a straight line (label with #9 yellow color in FSL) from the outer most region of the right orbit to the outer most region of the left orbit, transvering once slice superior to the nasal bone (Cheung et al., 2011).  

Interorbit length complete.Save as BBLID_interorbit.nii.gz and close.  

8) Use fslstats to calculate number of voxels (since 1mmx1mmx1mm) distance (in mm) will equal number of voxels.  



