# **How to Draw Olfactory Sulci**

This wiki details the steps to hand draw olfactory sulci on structural MPRAGE scans in the application ImageJ for ONM. This is done to obtain mean length of olfactory sulci.  

There are 15 ONM subjects copied for training purposes into the directory:  

`/import/monstrum/ONM/how_to_images/training_subjects`  

The file /import/monstrum/ONM/how_to_images/training_subjects/MQ_measurements.csv lists the subject ids, left and right mean sulcal length, and starting and stopping slice for each subject in the training set. The purpose of this training set is to give trainees subjects to test their sulcal drawing ability against established measurements. After practicing on some other subjects, trainees should complete at least 10 of the subjects in the training set in the directory mentioned above (they can save their measurements in each subject's directory with their initials appended), and then test the correlation or inter-rater reliability between their sulcal measurements and the established measurements in the MQ_measurements.csv.   

# Setting up ImageJ:

* **Desktop Application:**
  * Download using the link: 
[ImageJ Download Page](https://imagej.nih.gov/ij/download.html)
* **Using on monstrum:**
  * Run using the following command in the command line:  
  `/import/monstrum/Applications/Fiji.app/ImageJ-linux64`

* **ImageJ User basics:**
  * Use the slider window at the bottom of the open image to move through slices. Depending on your computer set up you may be able to also use your right and left arrow keys.
  * To make the image larger or smaller use the up (larger) or down (smaller) arrow keys on your keyboard. This is a little glitchy and you will often need to click inside the image itself (i.e. click on the brain) and perhaps draw a line first before the window is active and you will be able to change the size of the image window.
  * The segmented line tool used to draw lines representing sulcal length is used as follows- click once to begin drawing a line at the origin point you wish to start the line. Once this is done, you'll notice a line now follows your cursor, you can click again to add a "segment" i.e. change the direction of the line, or add a "waypoint". To end a line, double click where you wish to end the line. You can now move the line in any direction using your arrow keys, however if you have drawn your sulci line correctly you shouldn't have to move it ;)  
  * The slice you are currently on you can tell by the upper left portion of the image. For example if it says 129/256 that means that the image has a total of 256 slices and you are currently on number 129.

![](https://github.com/PennBBL/ONM/blob/master/basics_slice_number.png)

# Create Coronal Sliced MPRAGE:

1) Open the participant’s MPRAGE in ImageJ by clicking File > Open then selecting the nifti image you wish to open. This will open the image in axial orientation. (MPRAGE path:)  

   `/import/monstrum/ONM/subjects/“bblid”_“scanid”/*MPRAGE_TI1110_ipat2_moco3/nifti/*MPRAGE_TI1110_ipat2_moco3.nii.gz`

![](https://github.com/PennBBL/ONM/blob/master/step1.png)  

   **Note:** make sure the scale settings are correct by going to Analyze > Set Scale. The settings should appear as follows. If they are not, then click "Click to remove scale" then click "OK".

![](https://github.com/PennBBL/ONM/blob/master/set_scale.png)  

2) Move to the middle of the axial sliced image and click Image > Adjust > Brightness/Contrast and then select Auto and Apply.

![](https://github.com/PennBBL/ONM/blob/master/step2.png)

3) Image > Transform > Flip Vertically
4) Image > Transform > Rotate. Interpolation: Bilinear. Click Preview. Then rotate the image so that it’s straight and click OK.

![](https://github.com/PennBBL/ONM/blob/master/step4.png)

5) Image > Stacks > Reslice. Output Spacing 1.000. Start at: Left. Click Flip vertically and Avoid interpolation. Then click OK, this will reslice the axial image to a sagittal view.
6) Image > Transform > Rotate. Interpolation: Bilinear. Click Preview. Use the AC/PC to straighten the sagittal slice so that the bottom of the AC lines up with the top of the PC. Click OK.  

    * For more information on AC PC alignment see the following webpage:
  [AC PC Line](http://imaging.mrc-cbu.cam.ac.uk/imaging/FindingCommissures)

![](https://github.com/PennBBL/ONM/blob/master/ac_pc.png)

![](https://github.com/PennBBL/ONM/blob/master/step6.png)

7) Image > Stacks > Reslice. Output spacing: 0.938. Start at: Left. Click Flip vertically and Avoid interpolation. Then click OK, this will reslice the sagittal image to a coronal view.
8) Image > Transform > Rotate 90 Degrees Right.
9) Image > Transform > Rotate. Interpolation: Bilinear. Click Preview. Then rotate the image so that it’s straight and click OK.

![](https://github.com/PennBBL/ONM/blob/master/step9.png)

10) File > Save As > Tiff. Save the coronal image in the participant’s MPRAGE sulci directory (which you may have to create) with the file name 00“scanid”_Coronal_AC_PC_MPRAGE.tif. For example:  

  `  /import/monstrum/ONM/subjects/80289_10243/4_MPRAGE_TI1110_ipat2_moco3/sulci/0010243_Coronal_AC_PC_MPRAGE.tif`


# Draw and Measure Sulci:

1) Open the participant’s coronal sliced MPRAGE tif file created in the previous step in ImageJ.
2) Press Shift + Command + H and it will open the orthogonal view or select Image > Stacks > Orthogonal Views (this essentially opens all views- axial, sagittal, and axial all at once and will move through the image slices the same way in all three orientations).
3) Move up/down through the axial image (by clicking on the coronal view and using the mouse to move the yellow line up and down) until the eyeballs are at their widest on the axial image. Click the cursor (on the axial image) at the posterior most point of the eyeballs and note the slice number listed on the coronal slice (this is your beginning slice, write this down somewhere, in this case it is 69). 

![](https://github.com/PennBBL/ONM/blob/master/sulci_step13_finding_beginning_slice_axial_view.png)
![](https://github.com/PennBBL/ONM/blob/master/sulci_step13_finding_beginning_slice_coronal_view.png)

Click the cursor (on the axial image) at the anterior most point of the temporal horn in the same axial slice. Note the slice number listed on the coronal slice (this is your ending slice, also write this down, in this case it is 85).

![](https://github.com/PennBBL/ONM/blob/master/sulci_step13_finding_end_slice_axial_view.png)
![](https://github.com/PennBBL/ONM/blob/master/sulci_step13_finding_end_slice_coronal_view.png)

4) Close the orthogonal view by clicking the red "x" (close) buttons on the sagittal and axial views.
5) Open the ROI Manager by either pressing command + T or Analyze > Tools > ROI Manager.

![](https://github.com/PennBBL/ONM/blob/master/sulci_step15.png)

6) Right click on the line tool in the toolbar and select Segmented Line.

![](https://github.com/PennBBL/ONM/blob/master/sulci_step16.png)

7) Begin drawing the sulci by starting at the slice you noted that corresponds to the posterior most point of the eyeballs (called "beginning slice" in step 3 part 1).

8) Draw by clicking once at the desired starting point (the superior most point of the sulcus) to begin the line, clicking once at each turning point as you move down the sulcus. Follow the sulcal line if you can see it, or bisect the "grey" region surrounding the sulcus. End the sulcus line at the inferior most point of the sulcus, do not extend past the brain, or into the olfactory bulbs if visible. Double click the mouse to end the line.

Beginning Slice Example:

![](https://github.com/PennBBL/ONM/blob/master/sulci_step17_beginning_slice_right_sulci.png)

9) Click Add in the ROI Manager or command + T to record the line.
10) Continue onto the next slice by clicking once on the coronal image to disengage the line, and moving one slice to the right. Follow step 8 on each subsequent slice until you reach the slice number that corresponded to the anterior most point of the temporal pole on the axial image.

Middle Slice Example:

![](https://github.com/PennBBL/ONM/blob/master/sulci_step18_middle_slice_right_sulci.png)


Ending Slice Example:

![](https://github.com/PennBBL/ONM/blob/master/sulci_step18_end_slice_right_sulci.png)

11) Select all the lines drawn for the sulci and click Measure on the ROI Manager. 

![](https://github.com/PennBBL/ONM/blob/master/sulci_step20_selecting_left_sulci.png)

Then select Analyze > Summarize and save the measurements for that hemisphere in the participant’s MPRAGE/sulci directory as l/r_Results.xls by selecting File > Save As. Close the Results window. The measurement you will specifically use is the Mean Length reported in the summarized table.   

   **Note:** In ImageJ images are in radiological orientation so that "right is left" and "left is right". So when you draw lines on the right side of the image these are the **left hemisphere sulci**

![](https://github.com/PennBBL/ONM/blob/master/sulci_step20_getting_measurements.png)

12) Follow steps 7-10 again for the opposite hemisphere, being careful to only measure and summarize the lines from that hemisphere.
13) Once you are finished drawing the sulci for both hemispheres, select all the lines in the ROI Manager, then click More > Save and save the ROI Manager data in the participant’s MPRAGE/sulci directory under 00“scanid”_RoiSet_“yourinitials”.zip
