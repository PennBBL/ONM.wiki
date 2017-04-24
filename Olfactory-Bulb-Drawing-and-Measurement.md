# **How to Draw Olfactory Bulbs**

This wiki details the steps to hand draw olfactory bulbs on structural T2 scans in the application FSL for ONM. This is done to obtain volume of the olfactory bulbs, as well as to create masks to extract DWI data from the olfactory bulbs. It also subsequently describes the script that is used to split the olfactory bulb mask you drew into left and right masks, and extract the volume for each hemisphere.

# Setting up FSL:

## **Using on monstrum:**
  * Run using the following command in the command line:  
  `fslview &`

## **FSL Drawing User Basics:**
  * **Re-sizing the image:** to make the image larger or smaller, which is useful for drawing the smaller olfactory bulbs, click the plus or minus to increase or decrease the image size respectively.

![](https://github.com/PennBBL/ONM/blob/master/size.png)  

* **Moving through slices:** Make sure the "Crosshair tool" is selected (looks like a + it is to the right of the "Crosshair tool" button. Then you can either use your cursor to move through each slice, or click the plus or minus on the X, Y, or Z coordinate space boxes to move through slices.  
   *  The X buttons will move through slices in the view that is on the top right.  
   *  The Y buttons will move through slices in the view that is on the top left.  
   *  The Z buttons will move through slices in the view that is on the bottom left.  

![](https://github.com/PennBBL/ONM/blob/master/coordinates.png)  

* **Fixing mistakes:** If you make a mistake, say fill in a voxel as bulb that you don't want to, you can use the eraser tool to undo that voxel. Select the eraser tool, make sure pen value is set to 0, then redraw over that mistaken voxel with the new 0 value, it should take the color (either red or yellow depending on your hemisphere) away. 

![](https://github.com/PennBBL/ONM/blob/master/eraser.png)  

* More information can be found at:  
     *  [https://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/intro/#fslview](https://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/intro/#fslview)  
     *  https://www.youtube.com/watch?v=Fju5wlTAEOI  

# Draw the Olfactory Bulbs:

1) Open the participant’s T2 image in FSL by clicking File > Open then selecting the nifti image you wish to open. (T2 path:)  

   `/import/monstrum/ONM/subjects/“bblid”_“scanid”/*t2_BULB/nifti/t2_BULB_*.nii.gz`  

    **Note:** there are often two T2 nifti images in this directory, they are identical so open either one

2) Create a mask by first selecting the T2 image you loaded 

![](https://github.com/PennBBL/ONM/blob/master/image.png)

then either press control + C or click File > Create Mask. You will now see a new image (which is blank) loaded on top of your T2 image with the name "-mask" appended to the T2 file name. This is the image which will contain your bulb drawing.

![](https://github.com/PennBBL/ONM/blob/master/mask.png)

3) Move through the axial image until the bulbs are visible. Click the cursor on the right-most edge of the right bulb. Note that in FSL right and left hemisphere are denoted with the R and L on the sides of the screen. S means superior, I is inferior, A is anterior and P is posterior. 

![](https://github.com/PennBBL/ONM/blob/master/bulb_step3.png)

4) Make sure your mask image is overlaid on ("on top of") the T2 image and select the mask image. Click the pencil icon and set the value in the Pen Value text box to 1, it will appear red when you draw.

![](https://github.com/PennBBL/ONM/blob/master/mask.png)  

![](https://github.com/PennBBL/ONM/blob/master/bulb_step4_right_bulb.png)

5) Turn off the cross-hairs if you wish by clicking the cross-hair button  

![](https://github.com/PennBBL/ONM/blob/master/crosshair.png)

6) Draw the right olfactory bulb moving from the right side of the right bulb to the left side of the right bulb in the sagittal view, using the axial and coronal views to fill in missing areas. Draw only the bulb, avoiding the olfactory tract. (Note in the image below there is also the left bulb drawn- this is in yellow)

![](https://github.com/PennBBL/ONM/blob/master/bulb_step5_example_drawing_right_bulb.png)

7) Repeat steps 3 through 6 for the left bulb, setting the pen value to 7 instead of 1, which will make your pen drawing yellow instead of red.  

![](https://github.com/PennBBL/ONM/blob/master/bulb_step4_left_bulb.png)
![](https://github.com/PennBBL/ONM/blob/master/bulb_step5_example_drawing_left_bulb.png)

8) Make a directory called bulb_volume in the participant’s T2 Bulb scan directory.  

  `/import/monstrum/ONM/subjects/“bblid”_“scanid”/*t2_BULB/nifti/bulb_volume`  

9) Save the participant’s bulb ROI drawing in the bulb_volume directory by selecting the mask and then clicking File > Save As. Name the file the same name as the T2 Bulb scan used with –mask_“yourinitials”.nii.gz appended to it. For example:  

  `/import/monstrum/ONM/subjects/19526_10253/5_t2_BULB/bulb_volume/010253_t2_BULB_SEQ05-mask_MQ.nii.gz` 


# Extract volume of Olfactory Bulbs:  

Run the bulb separate script.  

  `/import/monstrum/ONM/scripts/Bulbs/T2/dilation_mask_segmentation/segmented_data/bulb_separate.sh`  

This script will:  

  * Separate the mask you drew into left hemisphere and right hemisphere masks, and save them in the subject's T2 Bulb/bulb_volume directory, called 00“scanid”_bulb_mask_left.nii.gz and 00“scanid”_bulb_mask_right.nii.gz For example:  

  `/import/monstrum/ONM/subjects/19526_10253/5_t2_BULB/bulb_volume/0010253_bulb_mask_left.nii.gz 
  /import/monstrum/ONM/subjects/19526_10253/5_t2_BULB/bulb_volume/0010253_bulb_mask_right.nii.gz`  

![](https://github.com/PennBBL/ONM/blob/master/bulb_step7_example_output.png)

  * Extract the volume from each hemisphere-specific bulb mask created above, and output the volumes for each bulb to a csv for all subjects called  

  `/import/monstrum/ONM/group_results/Bulbs/T2/onm_bulb_volume.csv`  





