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

1)  