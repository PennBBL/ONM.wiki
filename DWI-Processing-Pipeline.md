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
    * **NOTE:** for many downloads from ONM there are TWO DWI niftis, bvec files, and bval files. This will cause the script to fail. You must go into the DWI directory and delete one of the sets before running this script. The sets are identical so either is fine.  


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
  





