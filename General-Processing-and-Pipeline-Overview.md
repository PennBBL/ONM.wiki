# **Overview**

Below are the steps to process all imaging data for ONM. This wiki gives a very general overview of the imaging processing and doesn't go into detail about each script. Please see the linked wikis in each section for more detail on the specific scripts being run.  


***


# **Part One:** 

**Script:** /import/monstrum/ONM/scripts/pipelines/1_new_subject_processing.sh  

This script is to be run after downloading the data from xnat to monstrum using the download script (/import/monstrum/ONM/scripts/download/download_v2.0.sh). It runs part one of the imaging processing steps for ONM. 

**Steps:**  

1) First it will run FreeSurfer processing  
   * detailed in [FreeSurfer Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Processing-Pipeline)  
   * script: /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  

2) Next it will process the B0 magnitude and phase images  
   * script: /import/monstrum/ONM/scripts/B0/calculate_B0_onm.sh  

3) Then it will run the DTI processing  
   * detailed in [DTI Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/DTI-Processing-pipeline)  
   * script: /import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh    

4) It then runs the first step in the DWI processing pipeline which will create the iterative four masks for the DWI image  
    * detailed in [DWI Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/DWI-Processing-pipeline)    
    * script: /import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh   

5) Lastly, it creates output directories for the hand-drawn Olfactory Bulbs and Sulci  
    * detailed in    
       * [Sulci Wiki](https://github.com/PennBBL/ONM/wiki/Olfactory-Sulci-Drawing)    
       * [Bulb Wiki](https://github.com/PennBBL/ONM/wiki/Olfactory-Bulb-Drawing-and-Measurement)  

        `#make directories for olfactory bulb and sulci drawing outputs    `  
        `for i in ls -d /import/monstrum/ONM/subjects/*; do    `  
              
        `mkdir $i/[t2 bulb directory]/bulb_volume    `  
        `mkdir $i/[MPRAGE directory]/sulci    `  
               
        `done `       


***


# **Part Two:** 

**Script:** /import/monstrum/ONM/scripts/pipelines/2_new_subject_processing.sh  

This script is to be run after doing the following steps:  
  * Running the first subject processing pipeline  
      * /import/monstrum/ONM/scripts/pipelines/1_new_subject_processing.sh  
  * FreeSurfer has finished running and there is output in  
      * /import/monstrum/ONM/group_results/freesurfer/working_subjects    
  * DTI processing finished running   

**Steps:**  

1) First it will run the script to extract DTI QA metrics, then submit and run bedpostx, and submit TBSS  
   * detailed in [DTI Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/DTI-Processing-pipeline)   
   * script: 
      * /import/monstrum/ONM/scripts/DTI/get_qa_results.sh    
      * /import/monstrum/ONM/scripts/DTI/bedpostx_submit.sh  
      * /import/monstrum/ONM/scripts/DTI/tbss_run.sh  

2) Next it will run FreeSurfer post-processing  
    * detailed in [FreeSurfer Post-Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Post-Processing-and-QA-Pipeline)  
    * scripts: 
      * /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh      
      * /import/monstrum/ONM/scripts/structural/freesurfer/extract_sulc_depth.sh    
      * /import/monstrum/ONM/scripts/structural/freesurfer/extract_cortial_thickness_sulc_label.sh   
      * /import/monstrum/ONM/scripts/structural/freesurfer/extract_stats_entorhinal.sh  
      * /import/monstrum/ONM/scripts/structural/freesurfer/imscribe_rois_prep_7T.sh  
      * /import/monstrum/ONM/scripts/structural/freesurfer/extract_stats.sh  

3) Lastly, the script will remove the old FreeSurfer QA subject list and repopulate it with the full ONM subject list, then run the FreeSurfer QA script  
    * detailed in [FreeSurfer Post-Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Post-Processing-and-QA-Pipeline)  
    * scripts: 
      * /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  

      ` echo ".................Running QA"  `  
       `rm -rf /import/monstrum/ONM/redcap/subject_variables/bblid_scanid.csv  `  
       `for i in ls -d /import/monstrum/ONM/subjects/*; do   `  
       `subid=echo $i | cut -d "/" -f 6  `  
       `echo $subid >> /import/monstrum/ONM/redcap/subject_variables/bblid_scanid.csv  `  
       `done  `  

 
***

# **DWI Steps:**  

**Note:** the aggregate pipeline scripts above don't run any post-processing for DWI as there are many intermediary steps. Please see the [DWI Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/DWI-Processing-pipeline) for detailed information on the following scripts and steps.  

These steps and scripts are to be run after doing the following steps:  
   * The data is downloaded from xnat onto monstrum using the download script mentioned above.  
   * The olfactory bulbs have been hand drawn if you want to extract DWI data from the bulbs  

**Steps:**  

1) First, run the script to create iterative masks for the DWI bet image 
   * script: /import/monstrum/ONM/scripts/DWI/dwi_iterative_masking.sh    

2) Next, choose the appropriate mask and write the subject id and mask chosen in /import/monstrum/ONM/scripts/DWI/mask_list.txt  

3) Then you can run the script to mask the DWI image with that chosen mask  
   * script: /import/monstrum/ONM/scripts/DWI/dwi_mask_images.sh  

4) Then hand draw a mask of a few CSF voxels from the registered mask and save this  

5) Running the next script will take that CSF mask and threshold the rescaled and DWI images 
   * script: /import/monstrum/ONM/scripts/DWI/csf_mask.sh  

6) Finally, run the ADC registration script which will register the DWI image and also extract DWI data from the olfactory bulbs if they have been drawn  
   * script: /import/monstrum/ONM/scripts/DWI/adc_registration.sh  



