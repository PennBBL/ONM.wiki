# **Overview**

Below the steps to processing FreeSurfer data for ONM are detailed. The scripts are to be run after downloading the data from xnat into monstrum. After FreeSurfer has finished running, see the subsequent "FreeSurfer Post-Processing and QA Pipeline" wiki ([FS QA Wiki](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Post-Processing-and-QA-Pipeline)) for next steps  

# Scripts Overview:

* wrapper script: /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh   
  * calls: /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh

Runs FreeSurfer version 5.3. The code is broken down into two main sections:
 * Set necessary FreeSurfer variables and check for existing FreeSurfer data
 * Run FreeSurfer 5.3 on individuals without FreeSurfer data 

# Output:

 * FreeSurfer data for each subject (mri, stats, surf, label)  
     * /import/monstrum/ONM/group_results/freesurfer/working_subjects/[bblid_scanid]
 * Log files (.o and .e)  
     * /import/monstrum/ONM/scripts/structural/freesurfer/logs

***

# FreeSurfer Processing:

### Set necessary variables and check for existing FreeSurfer data

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh  

**Requires:**  
  * FreeSurfer output directory (SUBJECTS_DIR)  
    `export SUBJECTS_DIR="/import/monstrum/ONM/group_results/freesurfer/working_subjects"`
  * List of subjects (slist) (in the form of a wildcard ls statement in the subjects directory)  
     `slist=$(ls -d /import/monstrum/ONM/subjects/*_*)` 
  * MPRAGE nifti (infile)
  * Full path to log files  
     `logs="/import/monstrum/ONM/scripts/structural/freesurfer/logs"`

**Steps:**  

1)  loops through each subject, and creates variables for the subject id (subjid), MPRAGE example dicom (infile), and the subject/timepoint specific directory (surfpath)  

        for i in $slist; do  
              #print the subject id to the screen  
              echo $i    
              #get bblid_scanid    
              subjid=basename $i  
              #create a variable for their MPRAGE dicom file (just one example dicom needed)   
              infile=ls -d $i/*MPRAGE*ipat2_moco3/dicoms/*_I000000.dcm   
              #get the working subjects folder for that subject  
              surfpath=ls -d /import/monstrum/ONM/subjects/"$subjid"/*MPRAGE*ipat2*moco3/freesurfer      
  
2)  checks that the subject/timepoint specific output directory (surfpath) is empty, and if not, prints the statement  
`*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*`  
and moves on to the next subject.  

	    if [ "X$surfpath" != "X" ]; then  
		    echo "*-*-*-*-Freesurfer has already been run for this subject-*-*-*-*"  
		    continue  

3)  If the surfpath is empty, then the raw MPRAGE dicom (infile), subject output directory (SUBJECTS_DIR), and subject/timepoint specific subject id (subjid) are passed to the next script in the pipeline (/import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh) which is set up to run on the grid.  

`qsub -V -e $logs -o $logs -q all.q -S /bin/bash /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh $infile $SUBJECTS_DIR $subjid`   

4) The script then moves on to the next subject in the loop and performs the same steps  


***


### Run FreeSurfer version 5.3  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/freesurfer_grid_submission.sh  

**Requires:**  
  * arguments passed by /import/monstrum/ONM/scripts/structural/freesurfer/surf2grid.sh 
    * MPRAGE raw example dicom (infile)
    * output directory (SUBJECTS_DIR)
    * subject/timepoint unique id (subjid))
  * FreeSurfer version specific environments (FREESURFER_HOME and PERL5LIB)  

**Steps:**   

1) creates variables from the arguments passed to the script.  

        export FREESURFER_HOME="/import/monstrum/Applications/freesurfer"         
        export PERL5LIB="/import/monstrum/Applications/freesurfer/mni/lib/perl5/5.8.5"    
        export SUBJECTS_DIR=$2      
        mprage=$1    
        subjid=$3    

2) runs recon-all -i (initial set up) to create each subject's unique FS directory structure (surfpath from previous script: /import/monstrum/ONM/subjects/"$subjid"/[MPRAGE Directory]/freesurfer)  

`recon-all -i $mprage -subjid $subjid `  

3) runs recon-all -all -qcache (all standard FreeSurfer processing) on each subject/timepoint.  

`recon-all -subjid $subjid -all -qcache`  
   
**Notes:**   
  * runs on sge and each subject takes approximately 16-24 hours to run this FreeSurfer process
  * -qcache argument usage from recon-all --help:
    * Produce the pre-cached files required by the Qdec utility, allowing rapid
analysis of group data.  These files are created by running mris_preproc,
which creates smoothed surface data files sampled to the 'fsaverage'
common-space surface. By default, the surface data for thickness, curv, sulc,
area and jacobian_white are smoothed at 0, 5, 10, 15, 20, and 25 mm FWHM.
If just one set of surface data needs to be processed, then the option
-measure <surfmeas> can follow -qcache, where <surfmeas> is one of: thickness,
curv, sulc, area, jacobian_white or any surface measure. Multiple instances
of -measure <meas> is supported.  The -measuredir option allows
specifying a directory other than the default of surf. Another option is
-fwhm <num> where <num> is a value in mm.  Also, -target <name> allows
specifying a common-space target other than fsaverage (the default).
qcache is also a target for make, eg. recon-all -make qcache
  * See also: http://surfer.nmr.mgh.harvard.edu/fswiki/Qdec

***
