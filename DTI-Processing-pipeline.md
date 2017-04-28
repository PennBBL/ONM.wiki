# **Scripts Overview:**

* wrapper script: /import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh  
  * calls: /import/monstrum/ONM/scripts/DTI/ONM_DTI_process.sh 

Runs DTI processing for each ONM subject. The code is broken down into three main sections:
 * Copy the DTI data into processing specific directories  
 * Calculate QA metrics on DTI data  
 * Run the ONM_DTI_process.sh script which processes the DTI data ultimately producing eddy corrected, distortion corrected, motion regressed FA data 

# Output:

 * Distortion and non-distortion corrected, motion regressed and non-motion regressed FA and MD data  
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/dtifit/[dico_corrected/non_dico_corrected]/[motion_regressors/no_motion_regressors]/  
 * QA files with quality assurance metrics (tsnr, gmean, drift, outmax, outmean, outcount, meanABSrms, meanRELrms, maxABSrms, maxRELrms)    
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/qa/[scanid].qa
 * Log files (.o and .e) for each subject  
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/[scanid]_logfile_process_[date].log

***

# FreeSurfer Processing:

###Set necessary variables and check for existing FreeSurfer data

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/surf2grid.sh  

**Requires:**  
  * FreeSurfer output directory (SUBJECTS_DIR)  
    `export SUBJECTS_DIR="/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53"`
  * List of subjects (slist) (in the form of a wildcard ls statement in the subjects directory)  
     `slist=$(ls -d /data/joy/BBL/studies/pnc/rawData/*/*x*)` 
  * MPRAGE nifti (infile)
  * Full path to log files
     `logs="/data/joy/BBL/projects/pncReproc2015/freesurfer/logs"`

**Steps:**  

1)  loops through each subject, and creates variables for the bblid (bblid), subject id (subjid) (unique to timepoint, in the form of datexscanid), MPRAGE nifti (infile), the subject/timepoint specific directory (surfpath), and the subject specific directory (SUBJECTS_DIR)  

2)  locates the T1 structural MPRAGE nifti needed for FreeSurfer processing and creates a variable called infile for this  

3)  creates FreeSurfer specific directory variables for the subject/timepoint unique output directory (surfpath) where processed FreeSurfer data for that subject/timepoint will be output, and the overall subject directory which FreeSurfer also requires (SUBJECTS_DIR).  

   (Steps 1-3)  
 
    for i in $slist; do  
          #get bblid, datexscanid, and MPRAGE nifti  
          bblid=`echo $i | cut -d "/" -f 8`  
          subjid=`echo $i | cut -d "/" -f 9`  
          echo $subjid  
          infile=`ls -d $i/mprage*/*_t1.nii.gz`  
          #get the working subjects folder for that subject  
          surfpath=`ls -d /data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid/$subjid`  
          SUBJECTS_DIR="/data/jag/BBL/studies/pnc/processedData/structural/freesurfer53/$bblid"  
  
4)  checks that the subject/timepoint specific output directory (surfpath) is empty, and if not, prints the statement  
`*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*`  
and moves on to the next subject.  
