# **Overview**

Below are the steps to process all imaging data for ONM. These scripts are to be run after downloading the data from xnat to monstrum using the download script (/import/monstrum/ONM/scripts/download/download_v2.0.sh). This wiki gives a very general overview of the imaging processing and doesn't go into detail about each script. Please see the linked wikis in each section for more detail on the specific scripts being run.  

# Scripts Overview:  

* /import/monstrum/ONM/scripts/pipelines/1_new_subject_processing.sh  
    which calls:  
    * /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  
    * /import/monstrum/ONM/scripts/B0/calculate_B0_onm.sh  
    * /import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh  
    * /import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh  

