# **Overview:**

Below the steps to processing DWI data are detailed. The scripts are to be run after downloading the data from xnat into monstrum. 

# **Scripts Overview:**

* /import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh  
* /import/monstrum/ONM/scripts/DWI/dwi_mask_images.sh  
* /import/monstrum/ONM/scripts/DWI/csf_mask.sh  
* /import/monstrum/ONM/scripts/DWI/adc_registration.sh  

The aforementioned scripts do the following:
 * rescale the DWI data and create masks for the DWI data to subject-specifically brain extract the DWI data so the olfactory bulbs don't get cut off  
 * take the chosen mask from the previous step, and brain extract the DWI data  
 * after masking the CSF, threshold the DWI data with the CSF value  
 * register the ADC registered data to standard space and extract DWI data from the olfactory bulbs  

***

# Rescale and Mask DWI data

**Script:** /import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh

**Requires:**  
  * Path to ONM subjects  
  * Path to ADC data    
    * **NOTE:** for many downloads from ONM there are TWO DWI nifti files. This will cause the script to fail. You must go into the DWI directory and delete one of the images before running this script. The images are identical so either is fine.  


**Steps:**  

1) loop through subjects and set necessary variables      
    
        #get variables for the ONM subjects directory and the current date       
        path=ls -d /import/monstrum/ONM/subjects        
        day=date +%m_%d_%y       
                      
        #for every subject in the subjects folder...        
        for i in ls -d "$path"/*_*; do       
            
        #get scanid        
        subject=echo $i | cut -d "/" -f 6 | cut -d "_" -f 2        
            
        #print the scanid to the screen                
        echo $subject                

2) then loop through for each subject, each dwi ADC map directory and set necessary variables including the output variables to the script (mask4)      
    
        #for every subject in every dwi map folder....        
        #Note: some of these folders are called dwi_ADC_map, some are called ADC_ADC.         
        for j in ls -d "$i"/*ADC_[Am][Da][Cp]/nifti; do        
                      
        #create a variable for the adc nifti image        
        test_map=ls $j/*ADC_[Am][Da][Cp]*.nii.gz        
              
        #print the path and adc nifti image to the screen        
        echo $j       
        echo $test_map       
               
        #create a variable with the last mask to be created so can check if it exists before running the script      
        test_out=ls $j/mask4.nii.gz      

3) Check if there is an ADC nifti image, and there is no output mask4 image and if so then        
    
        #check if there is a adc nifti image, and there is no mask4 output image.      
        if [ "X$test_map" != "X" ] && [ "X$test_out" == "X" ];then      

4) brain extract the DWI image and rescale the image as well and set necessary variables      
    
        #if those conditions are met then bet the adc image at a .3 threshold and create a rescaled file       
        bet $test_map "$j"/00"$subject"_brain_0.3 -f 0.3 -g 0 -m      
        fslmaths $test_map -div 1000000 "$j"/00"$subject"_ADC_rescaled.nii.gz     
              
        #create a variable that gets this bet adc image you just created      
        input_mask=ls $j/"00"$subject"_brain_0.3.nii.gz"       
              
        #print out this image path to the screen    
        echo $input_mask      
        #move into the subject's DWI directory    
        cd $j     

5) create iterative masks (four of them) for the DWI data, each mask adds a bit more data back to the .3 bet file  
    
        # make a nifti image that is 3x3x3 with same voxel size as target mask image     
        fslcreatehd 3 3 3 1   1.875 1.875 2.0 6.5   0 0 0 4 empty_kernel     
                            
        # set kernel(1,1,2) = 1 AND kernel(1,1,1) = 1 (where indexing goes 0..n-1)    
        rm -f Zkernel.*    
        3dcalc -a empty_kernel.nii.gz -expr 'equals(i,1)*equals(j,1)*equals(k,2) + equals(i,1)*equals(j,1)*equals(k,1)' -prefix Zkernel.nii    
                       
        # Dilate the mask several times using our kernel      
        rm -f mask1* mask2* mask3* mask4*       
        fslmaths $input_mask -kernel file Zkernel -dilF mask      
        fslmaths mask1 -kernel file Zkernel -dilF mask2    
        fslmaths mask2 -kernel file Zkernel -dilF mask3      
        fslmaths mask3 -kernel file Zkernel -dilF mask4      

6) print out errors if there is no DWI data and move to the next subject      
    
        #if there is no map file (dwi map) then say no map file and put this in a file called map_error_log.txt      
        elif [ "X$test_map" == "X" ];then      
        echo "$subject - no map file exists"      
        echo "$subject - no map file exists","$day" >> /import/monstrum/ONM/scripts/DWI/map_error_log.txt      
              
        #if there is already a mask4 file then don't do anything      
        elif [ "X$test_out" != "X" ];then       
        echo "$subject - already run"         
        fi # if [ "X$test_map" != "X" ] && [ "X$test_out" == "X" ];then      
               
        done    
                    
        done        


***

# Choose the appropriate DWI mask  

**Requires:**  
  * The script run to create the masks to be run  
      `/import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh`  

* More information on fslview can be found at:  
     *  [https://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/intro/#fslview](https://fsl.fmrib.ox.ac.uk/fslcourse/lectures/practicals/intro/#fslview)  
     *  https://www.youtube.com/watch?v=Fju5wlTAEOI  

**Steps:**  

1) Move into the subject's DWI directory and open the subject's ADC rescaled image (*_ADC_rescaled.nii.gz) using fslview and overlay the four masks created. For example:    

`cd /import/monstrum/ONM/subjects/116360_9425/8_dwi_ADC_map/nifti`  
`fslview 009425_ADC_rescaled.nii.gz mask*.nii.gz &`  

2) Make each mask a different color. Note: that mask4 is the most liberal (will brain extract the image the least) and mask1 is the most conservative (will brain extract the image the most).  

![](https://github.com/PennBBL/ONM/blob/master/dwi_mask_images.png)

3) Turn each mask on and off (by double clicking the mask so the eye symbol is showing or not) and choose which mask is the best for this particular subject. The best mask will be the one that gets rid of non-brain matter (i.e. skull, etc.) but does not get rid of the olfactory bulbs. 

4) Once you have chosen the best mask, record the subject ID and mask list number in the mask list and save it 

`gedit /import/monstrum/ONM/scripts/DWI/mask_list.txt`  

For example:  
`132641	10452	3`  
`119791	10473	2`  
`81659	10500	2`    

***  

# Mask the DWI data:  

**Script:** /import/monstrum/ONM/scripts/DWI/dwi_mask_images.sh

**Requires:**  
  * Path to ONM subjects  
      `/import/monstrum/ONM/subjects/*_* `   
  * The script run to create the masks  
      `/import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh`  
  * The chosen mask written in the mask list  
      `/import/monstrum/ONM/scripts/DWI/mask_list.txt`  

**Steps:**  

1) loop through subjects and set necessary variables      

            #for every subject in ONM...      
            for i in ls -d /import/monstrum/ONM/subjects/*_*; do      
                  
            #get scanid, mask number from the txt file mask_list.txt and the dwi directory      
            scanid=echo $i | cut -d "/" -f 6 | cut -d "_" -f 2    
            mask_num=cat /import/monstrum/ONM/scripts/DWI/mask_list.txt | grep $scanid | awk '{print }'      
            mask=echo "mask"$mask_num".nii.gz"    
            dir=ls -d $i/*dwi*ADC_[Am][Da][Cp]/nifti      
                      
            #print the scanid and chosen mask number (1-4) to the screen     
            echo ..........$scanid $mask............      
                      
            #go into the DWI folder      
            cd $dir              
            #get the original dwi nifti file as well as the rescaled file     
            original=ls $dir/*dwi_[Am][Da][Cp]*.nii.gz     
            rescaled=ls $dir/*ADC*rescaled*.nii.gz                
            #get what the masked file should be called (final output to this script)      
            masked=ls 00"$scanid"_brain_0.3_masked.nii.gz     
            masked2=ls 00"$scanid"_brain_rescaled_masked.nii.gz      
        
2) Check if the final output from this script exists and if it doesn't then      

            #if the masked file doesn't already exist, then...        
            if [ "X$masked" == "X" ]; then       

3) Mask the brain extracted image by the chosen mask      

            #mask the bet image by the mask you chose      
            fslmaths $original -mas $mask 00"$scanid"_brain_0.3_masked.nii.gz          
            #print to the screen when the masking is done     
            echo ........."masking done".........            
            #otherwise, if the mask output file already exists, then print to the screen that it already exists      
            else          
            echo ........"masked file exists"......          
           fi      

4) Check if the ADC rescaled image has been masked  

              #if the adc rescaled masked file doesn't exist, then...        
              if [ "X$masked2" == "X" ]; then         

5) Mask that image if it hasn't been masked before      
    
            #mask that image by the mask you chose    
            fslmaths $rescaled -mas $mask 00"$scanid"_brain_rescaled_masked.nii.gz               
            #print to the screen when the masking is done      
            echo ........."masking done".........             
            #otherwise, if the rescaled mask output already exists, then print to the screen that it already exists      
            else                  
            echo ........"masked file exists"......              
            fi                
            done    
  
***

# Draw CSF Mask  

**Requires:**  
  * The script run to create the masks    
      `/import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh`  

**Steps:**  

1) Move into the subject's DWI directory and open the subject's ADC rescaled image (*_ADC_rescaled.nii.gz). For example:    

`cd /import/monstrum/ONM/subjects/116360_9425/8_dwi_ADC_map/nifti`  
`fslview 009425_ADC_rescaled.nii.gz &`  

2) Create a mask by first selecting the ADC image you loaded then either press control + C or click File > Create Mask. You will now see a new image (which is blank) loaded on top of your ADC image with the name "-mask" appended to the ADC file name. This is the image which will contain your CSF drawing.

![](https://github.com/PennBBL/ONM/blob/master/adc_rescale.png)

3) Move through the coronal image until the ventricles are visible and at their largest. Click the cursor in the right ventricle CSF. Note that in FSL right and left hemisphere are denoted with the R and L on the sides of the screen. S means superior, I is inferior, A is anterior and P is posterior. 

![](https://github.com/PennBBL/ONM/blob/master/adc_csf.png)  

4) Make sure your mask image is overlaid on ("on top of") the ADC image and select the mask image. Click the pencil icon and set the value in the Pen Value text box to 1, it will appear red when you draw.

![](https://github.com/PennBBL/ONM/blob/master/adc_mask_select.png)    

![](https://github.com/PennBBL/ONM/blob/master/bulb_step4_right_bulb.png)  

5) Draw a 4x3 voxel box in the right CSF ventricle, be careful not to draw any voxels that are not CSF

![](https://github.com/PennBBL/ONM/blob/master/adc_csf_drawn.png)

6) Save the participant’s CSF drawing in the subject's DWI directory by selecting the mask and then clicking File > Save As. Name the file "00[scanid]_CSF_mask.nii.gz". For example:   

  `/import/monstrum/ONM/subjects/116360_9425/8_dwi_ADC_map/nifti/009425_CSF_mask.nii.gz`  






***  

# Threshold the DWI data by CSF:  

**Script:** /import/monstrum/ONM/scripts/DWI/csf_mask.sh  
  
**Requires:**  
  * Path to ONM subjects  
      `/import/monstrum/ONM/subjects/* `   
  * The CSF mask for each subject drawn and saved in their DWI directory as   
      `"00[scanid]_CSF_mask.nii.gz"`  
 

**Steps:**  

1) loop through subjects and set necessary variables      

        #create a variable for the CSF threshold file  
        file=/import/monstrum/ONM/scripts/DWI/CSF_Thresh.txt  
          
        #for each subject in the ONM subjects directory...  
        for i in `ls -d /import/monstrum/ONM/subjects/*`; do  
          
          #get variables for the subject id and scanid  
          subjid=`echo $i | cut -d "/" -f 6`  
          scanid=`echo $subjid | cut -d "_" -f 2`  
          
          #move into the subject's dwi_ADC_map nifti directory  
          cd $i/*dwi_ADC_[Am][Da][Cp]/nifti  

2) Check that the final output image doesn't exist and that the hand drawn mask of CSF does exist  

            #if the final csf rescaled masked image created in this script doesn't exist,  
            if [ ! -e "00"$scanid"_csf_rescaled_masked.nii.gz" ]; then  
          
                #and the CSF mask you drew previously does exist...  
                if [ -e "00"$scanid"_CSF_mask.nii.gz" ]; then  
          
                #print to the screen the scanid that is being processed  
                echo "processing" $scanid  

3) Mask the rescaled image by the CSF mask you created  

`fslmaths "00"$scanid"_brain_rescaled_masked.nii.gz" -mas "00"$scanid"_CSF_mask.nii.gz" "00"$scanid"_CSF"`  

4) Create variables for the mean, standard deviation, and standard deviation squared of the CSF, as well as the threshold (mean - sd) and output these into the CSF Threshold text file  

                mean=`fslstats "00"$scanid"_CSF" -M`   
                sd=`fslstats "00"$scanid"_CSF" -S`  
                sd2=`echo "$sd * 2" | bc`  
                thresh=`echo "$mean - $sd" | bc`  
                  
                #output these data into the CSF_Thresh.txt file you specified above   
                echo $subjid "Mean" $mean "2*SD" $sd2 "Thresh" $thresh >> $file  

5) Threshold the brain rescaled image by the CSF rescaled mask  

`fslmaths "00"$scanid"_brain_rescaled_masked.nii.gz" -uthr $thresh "00"$scanid"_csf_rescaled_masked.nii.gz"`  

6) Otherwise output an error message  

                else  
                echo "No CSF Mask"  
                echo $subjid "No CSF Mask" >> $file  
                fi  
                fi  
                done  


 ***  

# Register the ADC data:    

**Script:** /import/monstrum/ONM/scripts/DWI/adc_registration.sh  
  
**Requires:**  
  * Path to ONM subjects  
      `/import/monstrum/ONM/subjects/*_* `   
  * The subject's specific MPRAGE nifti directory path     
      `/import/monstrum/ONM/subjects/[bblid_scanid]/*MPRAGE*moco3/nifti`  
 
**Steps:**  

1) loop through subjects and set necessary variables      

        for i in ls -d /import/monstrum/ONM/subjects/*_*`; do  
                
        #create variables for the subject id, dwi directory, bulb directory (where the bulb volume masks are), scanid, final ADC image, and the MPRAGE directory and nifti files  
        subject=echo $i | cut -d "/" -f 6  
        dwi_dir=ls -d $i/*dwi*ADC_[Am][Da][Cp]/nifti  
        scanid=echo $subject | cut -d "_" -f 2  
        adc_2_diffusion=`ls -d $dwi_dir/$subject"_ADC_2_FMRIB58_FA.nii.gz"  
        bulb_dir=ls -d $i/*t2*BULB*2  
        mprage_dir=ls -d $i/*MPRAGE*moco3/nifti  

**Note:** you will have to toggle this next chunk of code to set the MPRAGE nifti file, if you know what the MPRAGE nifti for the subjects to be processed is called then you can run the script once with that MPRAGE line included, otherwise you will have to comment one out and toggle them and run the script twice  

`#mprage_nifti=ls -d $mprage_dir/*MPRAGE_TI1110_ipat2_moco3.nii.gz`  
`mprage_nifti=ls -d $mprage_dir/*MPRAGE_TI1110_ipat2_moco3_SEQ*[!_to_std_sub].nii.gz`  

2) Check if the ADC to standard space image doesn't exist, which is the final output to the registration portion of the script, then  

`if [ "X$adc_2_diffusion" == "X" ]; then`  

3) register the subject's MPRAGE to MNI standard space  

`flirt -in $i/*MPRAGE*/bet/*_BET_*.nii.gz -ref  /import/monstrum/Applications/fsl5/data/standard/MNI152_T1_1mm_brain.nii.gz -omat $dwi_dir/$subject"_MPRAGE_2_MNI.mat" -out $dwi_dir/$subject"_MPRAGE_2_MNI.nii.gz"`  

4) register the ADC image to the subject's MPRAGE  

`flirt -in $dwi_dir/*brain_rescaled_masked.nii.gz -ref $i/*MPRAGE*/bet/*_BET_*.nii.gz -omat $dwi_dir/$subject"_ADC_2_MPRAGE.mat" -out $dwi_dir/$subject"_ADC_2_MPRAGE.nii.gz"`  

5) register the ADC MPRAGE space image created above, and register it to MNI standard space  

`flirt -in $dwi_dir/$subject"_ADC_2_MPRAGE.nii.gz" -ref /import/monstrum/Applications/fsl5/data/standard/MNI152_T1_1mm_brain.nii.gz -applyxfm -init $dwi_dir/$subject"_MPRAGE_2_MNI.mat" -out $dwi_dir/$subject"_ADC_2_MNI.nii.gz"`  

6) register the ADC image to FMRIB58 standard space  

`flirt -in $dwi_dir/*brain_rescaled_masked.nii.gz -ref /import/monstrum/Applications/fsl5/data/standard/FMRIB58_FA_1mm.nii.gz -omat $dwi_dir/$subject"_ADC_2_FMRIB58_FA.mat" -out $dwi_dir/$subject"_ADC_2_FMRIB58_FA.nii.gz"`  

7) convert these images to .nii rather than .nii.gz  

`/import/monstrum/Applications/fsl_4.1.6_64bit/bin/fslchfiletype NIFTI $dwi_dir/$subject"_ADC_2_MNI.nii.gz" $dwi_dir/$subject"_ADC_2_MNI_converted"`  
`/import/monstrum/Applications/fsl_4.1.6_64bit/bin/fslchfiletype NIFTI $dwi_dir/$subject"_ADC_2_FMRIB58_FA.nii.gz" $dwi_dir/$subject"_ADC_2_FMRIB58_FA_converted"`  

8) if the ADC to standard space image had already existed, which is the final output to the registration portion of the script, then skip the subject and move to the next one  

`else`  
`echo $subject "ADC 2 FMRIB58 FA exists"`  
`fi`  

9) Next, register the subject's bulb image to the subject's MPRAGE  

`flirt -in $bulb_dir/nifti/*t2BULB.nii.gz -ref $mprage_nifti -omat $dwi_dir/"$scanid"_bulb2MPRAGE.mat -usesqform -out $dwi_dir/"$scanid"_bulb2MPRAGE.nii.gz`  

10) register the subject's bulb mask image that was hand drawn previously to the subject's MPRAGE  

`flirt -in $bulb_dir/bulb_volume/*t2*BULB*-mask_MQ.nii.gz -ref $mprage_nifti -applyxfm -init $dwi_dir/"$scanid"_bulb2MPRAGE.mat -datatype float -out $dwi_dir/"$scanid"_bulbmask2MPRAGE.nii.gz`  

11) binarize the bulb mask that was registered to the MPRAGE, and mask the ADC MPRAGE space image by that bulb mask so that only the bulb remains for ADC data  

`fslmaths $dwi_dir/"$scanid"_bulbmask2MPRAGE.nii.gz -bin $dwi_dir/"$scanid"_bulbmask2MPRAGE_bin.nii.gz`  
`fslmaths $dwi_dir/"$subject"_ADC_2_MPRAGE.nii.gz -mas $dwi_dir/"$scanid"_bulbmask2MPRAGE_bin.nii.gz $dwi_dir/"$scanid"_ADC_masked_by_bulb.nii.gz`  

12) extract volumetric measures from that ADC bulb and output the data to an aggregate file  

`stats=fslstats $dwi_dir/"$scanid"_ADC_masked_by_bulb.nii.gz -V -M -S`  
`echo $subject,$stats >> /import/monstrum/ONM/group_results/DWI/bulb_to_mprage_adc_stats.txt`  
`done`  





