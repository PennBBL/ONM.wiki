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
  * DWI mask has been chosen and the mask_list.txt has been filled out  
      * see [DWI Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/DWI-Processing-pipeline)  

**Steps:**  

1) First it will run the script to extract DTI QA metrics, then submit and run bedpostx, and submit TBSS  
   * detailed in [FreeSurfer Processing Pipeline Wiki](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Processing-Pipeline)  
   * script: 
      * /import/monstrum/ONM/scripts/DTI/get_qa_results.sh    
      * /import/monstrum/ONM/scripts/DTI/bedpostx_submit.sh  
      * /import/monstrum/ONM/scripts/DTI/tbss_run.sh  

2) 




