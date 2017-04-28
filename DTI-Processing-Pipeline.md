# **Overview:**

Below the steps to processing DTI data through bedpostx for ONM are detailed. The scripts are to be run after downloading the data from xnat into monstrum. After running the steps in this wiki several further post-processing scripts could be run once bedpostx is finished. The following scripts are not detailed in this wiki, please contact DRR for more information:    

  * probtrackx: /import/monstrum/ONM/scripts/DTI/probtrackx_run_all_seeds.sh  
  * TBSS: /import/monstrum/ONM/scripts/DTI/tbss_run.sh (which calls tbss_step2_run.sh)  
  * Script to prepare data for DTItk: /import/monstrum/ONM/scripts/DTI/run_fsl_to_dtik.sh  

# **Scripts Overview:**

* Processing:   
  * wrapper script: /import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh  
     * calls: /import/monstrum/ONM/scripts/DTI/ONM_DTI_process.sh 
* Post-Processing:  
  * /import/monstrum/ONM/scripts/DTI/get_qa_results.sh  
  * wrapper script: /import/monstrum/ONM/scripts/DTI/bedpostx_submit.sh  
     * calls: /import/monstrum/ONM/scripts/DTI/bedpostx_run.sh  

The aforementioned scripts do the following:
 * Copy the DTI data into processing specific directories  
 * Calculate QA metrics on DTI data  
 * Run the ONM_DTI_process.sh script which processes the DTI data ultimately producing eddy corrected, distortion corrected, motion regressed FA data 
 * Extract the QA metrics for each subject and output to an aggregated csv  
 * Copy the processed DTI data into bedpostx specific processing directories  
 * Run the bedpostx_run.sh script which runs FSL bedpostx on each subject's processed DTI data

# Output:

 * QA files with quality assurance metrics (tsnr, gmean, drift, outmax, outmean, outcount, meanABSrms, meanRELrms, maxABSrms, maxRELrms)    
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/qa/[scanid].qa  
 * Distortion and non-distortion corrected, motion regressed and non-motion regressed FA and MD data  
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/dtifit/[dico_corrected/non_dico_corrected]/[motion_regressors/no_motion_regressors]/  
 * DTI bedpostx processed data  
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bedpostx.bedpostX/
 * Log files (.o and .e) for each subject  
    * /import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]/bbl/[scanid]_logfile_process_[date].log

***

# DTI Processing: Part One

### Set necessary variables, create DTI processing specific directories, run DTI QA and ultimately submit the DTI processing script

**Script:** /import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh

**Requires:**  
  * List of subjects (subjects) (in the form of the audit csv created by /import/monstrum/ONM/scripts/download/download_v2.0.sh)  
    `subjects=cat /import/monstrum/ONM/scripts/download/*_audit_*.csv | sed -n 2,'$'p | cut -d ',' -f1,9`
  * List of excluded subjects  
     `/import/monstrum/ONM/scripts/download/onm_excludes.csv` 
  * Full path to DTI data  
     `dtidir=ls -d $i/*DTI* | cut -d "/" -f 7`

**Steps:**  

1)  loops through each subject in the audit csv file, and set all necessary variables. 

    `#List of subjects to be analyzed, this is created by the download script   `  
    `subjects=cat /import/monstrum/ONM/scripts/download/*_audit_*.csv | sed -n 2,'$'p | cut -d ',' -f1,9`    
                       
    `#List of subjects to be populated for grid submission  `  
    `joblist=/import/monstrum/ONM/scripts/DTI/onm_joblist.txt        `  
                    
    `#List of subjects missing base DTI file    `  
    `no_merge_dti=/import/monstrum/ONM/scripts/DTI/onm_dti_missing.csv      `  
                                          
    `#Remove all previous versions of joblist and missing       `  
    `rm -f $joblist  `  
    `rm -f $no_dti  `  
    `rm -f $process_fail        `  
                                        
    `#for each subject in the xnat audit list  `  
    `for l in $subjects; do   `  
    `#create variables for the subject id and scanid (taking off 0's if necessary), for the date, for the full subject bblid_scanid id, for the path to the subjects data in ONM subjects, the path to the subject's DTI directory, and to where a logfile should be output  `  
	`subid=echo $l |cut -d ',' -f2`  
	`subid1stchar=echo $subid | cut -c 1`  
	`[ $subid1stchar == "0" ] && subid=echo $subid | cut -c 2-6`  
	`scanid=echo $l |cut -d ',' -f1`  
	`scanid2ndchar=echo $scanid | cut -c 2`  
	`[ $scanid2ndchar == "0" ] && scanid=echo $scanid | cut -c 3-`  
	`[ $scanid2ndchar != "0" ] && scanid=echo $scanid | cut -c 2-`  
	`date=date +%Y-%m-%d	`  
	`s=echo "$subid"_"$scanid"`  
	`i=/import/monstrum/ONM/subjects/$s`   
	`dtidir=ls -d $i/*DTI* | cut -d "/" -f 7`  
	`logfile=$i/$dtidir/bbl/$scanid"_logfile_pipeline_"$date".log"`  
                                                            
	`#print to the screen which subject is being processed	`  
	`echo "........................... Processing subject "$s`  


2)  checks if subject's scanid is listed in the exclusion checklist and if it is, then that subject is skipped  
`grep -q $scanid /import/monstrum/ONM/scripts/download/onm_excludes.csv && continue `

3)  if the DTI specific directory structure doesn't exist, then create it   

   `         #Check if 'bbl' folder exists (dtifit is the last folder populated), if not make one and all parent directories   `  
        `if [ ! -e $i/$dtidir/bbl/dtifit/dico_corrected/motion_regressors ]; then  `  
        `echo "making bbl directory"  `  
        `mkdir $i/$dtidir/bbl  `  
        `mkdir $i/$dtidir/bbl/raw_dti  `  
        `mkdir $i/$dtidir/bbl/qa  `  
        `mkdir $i/$dtidir/bbl/eddy_results  `  
        `mkdir $i/$dtidir/bbl/eddy_results/dico_corrected  `   
        `mkdir $i/$dtidir/bbl/dtifit  `  
        `mkdir $i/$dtidir/bbl/dtifit/dico_corrected  `  
        `mkdir $i/$dtidir/bbl/dtifit/non_dico_corrected  `  
        `mkdir $i/$dtidir/bbl/dtifit/non_dico_corrected/no_motion_regressors  `  
        `mkdir $i/$dtidir/bbl/dtifit/non_dico_corrected/motion_regressors  `  
        `mkdir $i/$dtidir/bbl/dtifit/dico_corrected/no_motion_regressors  `  
        `mkdir $i/$dtidir/bbl/dtifit/dico_corrected/motion_regressors  `  
          `else `  
          `echo "BBL DTI folder structure complete"  `  
          `fi  `  

4)  copy the DTI data into the appropriate DTI processing specific directory   

    **NOTE:** for many downloads from ONM there are TWO DTI niftis, bvec files, and bval files. This will cause the script to fail. You must go into the DTI directory and delete one of the sets before running this script. The sets are identical so either is fine.  

    `cp $i/$dtidir/nifti/*.bvec $i/$dtidir/bbl/raw_dti`  
    `cp $i/$dtidir/nifti/*.bval $i/$dtidir/bbl/raw_dti`  
    `cp $i/$dtidir/nifti/*.nii.gz $i/$dtidir/bbl/raw_dti`    

5) create variables for the new raw DTI nifti, the qa output, check if the qa script has been run, and if not run the QA script. Then move to the next subject  

`#create a variable for the raw DTI nifti in the new location`
`dti_nii_gz_out=`ls $i/$dtidir/bbl/raw_dti/*DTI*.nii.gz``

`#create a variable for the final QA output file`
`qa_file=`ls $i/$dtidir/bbl/qa/"$scanid".qa``

	`#If QA has already been run, then skip the next two steps`
	`if [ "X$qa_file" == "X" ] ; then `
		`#Run QA on DTI file (if the DTI nifti exists)`
		`if [ -e "$dti_nii_gz_out" ] ; then		`
		`echo "running QA"`
		`logrun /import/speedy/scripts/melliott/qa_dti_v1.sh $i/$dtidir/bbl/raw_dti/*DTI*.nii.gz $i/$dtidir/bbl/raw_dti/*.bval /$i/$dtidir/bbl/raw_dti/*.bvec $i/$dtidir/bbl/qa/"$scanid".qa`
		`echo "QA complete"`
		`else`
		`echo "no DTI, skipping"`
		`fi`

		`#Create list of subjects to run DTI processing steps`
		`if [ -e "$dti_nii_gz_out" ]; then `
		`echo $s >> $joblist`
		`else`
		`echo $s >> $no_dti `
		`fi`
	`elif [ ! "X$qa_file" == "X" ] ; then`
	`echo "QA complete"`
	`fi #if [ "X$qa_file" == "X" ] ; then `  
     `done #for l in $subjects; do`  

6) create a variable which gets the number of subjects to process, and submit the script to process DTI  

    `#create a variable with the number of subjects to be processed and print this to the screen`  
    `ntasks=$(cat $joblist | wc -l)`  
    `echo "number of jobs in array is $ntasks"`  

    `#submit the ONM_DTI_process.sh script to the grid with the joblist of ONM subjects to have DTI data processed`  
    `qsub -V -q all.q -S /bin/bash -o ~/onm_dti_logs -e ~/onm_dti_logs -t 1-${ntasks} /import/monstrum/ONM/scripts/DTI/ONM_DTI_process.sh $joblist`  

***

# DTI Processing: Part Two  

### Set necessary variables, make DTI coverage mask, register   

**Script:** /import/monstrum/ONM/scripts/DTI/ONM_DTI_process.sh  

**Requires:**  
  * The ONM_DTI_pipeline.sh script to be run which passes the subject list to be processed  
    `/import/monstrum/ONM/scripts/DTI/ONM_DTI_pipeline.sh`  

**Steps:**  

1)  loops through each subject in the passed subject list, and set all necessary variables. 

    `#create a variable for the subject list given by the wrapper script    `    
    `subjlist=$1      `    
                                   
    `#create variables for subj, scanid, the path to the ONM subject directory, DTI directory and raw nifti image, and various files needed for processing      `  
    `subj=$(cat $subjlist|sed -n "${SGE_TASK_ID}p")  `  
     `#only use for array jobs, comment out for non-grid testing  `   
    `scanid=echo $subj |cut -d '_' -f2;  `  
    `path=/import/monstrum/ONM/subjects/  `  
    `dtidir=ls -d $path$subj/*DTI* | cut -d "/" -f 7  `  
    `dti_image=ls $path$subj/$dtidir/bbl/raw_dti/*DTI*.nii.gz  `  
                                                                                
    `#these text files are created by DRR for ONM DTI and do not change between ONM subjects  `  
    `acqparams=/import/monstrum/ONM/scripts/DTI/acqparams.txt  `  
    `indexfile=/import/monstrum/ONM/scripts/DTI/index.txt  `  
                                        
    `#these are the subject specific bvec and bval files  `  
    `bvecs=ls $path$subj/$dtidir/bbl/raw_dti/*DTI*.bvec  `  
    `bvals=ls $path$subj/$dtidir/bbl/raw_dti/*DTI*.bval  `  
                                                                                
    `#this is the error output file, a variable with the date, and the log file output for each subject  `  
    `process_fail=/import/monstrum/ONM/scripts/DTI/dti_process_fail.csv    `  
    `date=`date +%Y-%m-%d  `  
    `logfile=$path$subj/$dtidir/bbl/$scanid"_logfile_process_"$date".log"  `  
                                                            
    `#print to the screen the subject id you are processing  `  
    `echo "....................Processing subject "$subj  `  

2)  Make DTI coverage mask and register a b=0 image to the standard DTI FA map  

`    #Make DTI coverage mask for each subject by backtransforming FSL's FMRIB58 DTI mask to native space    `  
    `#Register single b=0 dwi image to FMRIB58 DTI FA map   	 	 `  
       `if [ -e $path$subj/$dtidir/bbl/qa/*DTI*b0mean.nii ] ; then   `  
       `echo "move b=0 image to standard space"  `  
       `logrun flirt -dof 6 -in $path$subj/$dtidir/bbl/qa/*DTI*b0mean.nii -ref /import/monstrum/Applications/fsl5/data/standard/FMRIB58_FA_1mm.nii.gz -out $path$subj/$dtidir/bbl/raw_dti/$scanid"_dwi_n_standard_space.nii.gz" -omat $path$subj/$dtidir/bbl/raw_dti/$scanid"_dwi_n_standard_space.mat"   `  
       `echo "dwi to std space done"  `  
       `else  `  
       `echo "ERROR: no mean b=0 image"  `  
       `error_msg1="ERROR: no b=0 image"  `  
       `fi       	  	`  

3) Invert transform  

`       #Invert transform`  
		`if [ -e $path$subj/$dtidir/bbl/raw_dti/$scanid"_dwi_n_standard_space.mat" ] ; then`  
		`logrun convert_xfm -omat $path$subj/$dtidir/bbl/raw_dti/$scanid"_std_n_dwi_space.mat" -inverse $path$subj/$dtidir/bbl/raw_dti/$scanid"_dwi_n_standard_space.mat"`  
		`else`  
		`echo "ERROR: dwi to standard not run"`  
		`error_msg2="ERROR: dwi to standard not run"`  
		`fi`  

4) Transform the standard FA to single subject space  

`#Transform FMRIB58 FA to single subject space`  
		`if [ -e $path$subj/$dtidir/bbl/raw_dti/$scanid"_std_n_dwi_space.mat" ] ; then`  
		`logrun flirt -in /import/speedy/eons/progs/DTI/FMRIB58_mask.nii.gz -ref $path$subj/$dtidir/bbl/qa/*DTI*b0mean.nii -interp nearestneighbour -applyxfm -init $path$subj/$dtidir/bbl/raw_dti/$scanid"_std_n_dwi_space.mat" -out $path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz`  
		`else`  
		`echo "ERROR: inverse transformation matrix does not exist"`  
		`error_msg3="ERROR: inverse transformation matrix does not exist"`  
		`fi`  

5) Run FSL eddy for motion correction and eddy current correction (this is done before distortion correction as per FSL's Mark Jenkinson   

		`if [ -e $dti_image ] ; then`  
		`logrun eddy --imain=$dti_image --mask="$path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz" --acqp=$acqparams --index=$indexfile --bvecs=$bvecs --bvals=$bvals --out="$path$subj/$dtidir/bbl/eddy_results/"$scanid"_eddy"`  
		`else`  
		`echo "ERROR: merged DTI image does not exist"`  
		`error_msg4="ERROR: merged DTI image does not exist"`  
		`fi`  

6) Extract motion parameters from eddy corrected data  

		`if [ -e $path$subj/$dtidir/bbl/eddy_results/"$scanid"_eddy.eddy_parameters ] ; then `  
		`echo "eddy was run....time to extract 6 motion parameters"`  
		`logrun cat $path$subj/$dtidir/bbl/eddy_results/"$scanid"_eddy.eddy_parameters | sed "s/  / /g" | cut  -d " " -f 1-6 > $path$subj/$dtidir/bbl/eddy_results/$scanid.6param.eddy_parameters`  
		`else `  
		`echo "ERROR: EDDY motion parameters do not exist"`  
		`error_msg5="ERROR: EDDY motion parameters do not exist"`  
		`fi`  

7) rotate the bvec files after motion correction  

		`if [ -e $path$subj/$dtidir/bbl/eddy_results/"$scanid"_eddy.eddy_parameters ] ; then`  
		`logrun /import/speedy/scripts/bin/ME_rotate_bvecs.sh $bvecs $path$subj/$dtidir/bbl/raw_dti/$scanid".dti_rotated.bvec" $path$subj/$dtidir/bbl/eddy_results/"$scanid"_eddy.eddy_parameters`  
		`else `  
		`echo "ERROR: EDDY motion parameters do not exist"`  
		`error_msg5="ERROR: EDDY motion parameters do not exist"`  
		`fi`  

8) apply distortion correction using the b0 field map  

`		if [ -e $path$subj/B0_map_new/mag1_t1bet.nii.gz ] && [ -e $path$subj/B0_map_new/rpsmap_t1bet.nii.gz ] && [ -e $path$subj/B0_map_new/t1bet2b0_mask.nii.gz ] ; then`  
		`cd $path$subj/$dtidir/bbl/eddy_results/dico_corrected`  
		`echo "running distortion correction"`  
		`logrun dico_correct_v2.sh -n -k -f $path$subj/B0_map_new/mag1_t1bet.nii.gz -e $path$subj/$dtidir/dicoms/*00.dcm $path$subj/$dtidir/bbl/eddy_results/dico_corrected/$scanid".dico." $path$subj/B0_map_new/rpsmap_t1bet.nii.gz $path$subj/B0_map_new/t1bet2b0_mask.nii.gz $path$subj/$dtidir/bbl/eddy_results/$scanid"_eddy.nii.gz"`  
		`cd $path`  
		`else `  
		`echo "ERROR: Distortion Correction could not be run. Check B0_map_new folder"`  
		`error_msg6="ERROR: Distortion Correction could not be run. Check B0_map_new folder"`  
		`fi`  

9) Estimate tensors with and without motion regressors for distortion corrected (rotated b-vectors), then estimate the tensor with and without confound regressors and with rotated b-vectors file  

`		if [ -e $path$subj/$dtidir/bbl/eddy_results/dico_corrected/$scanid.dico_dico.nii ] ; then`  
	`#Estimate tensor without confound regressors and with rotated b-vectors file`  
		`echo "moving on to next, using rotated bvecs, no CNI"`  
		`logrun dtifit -k $path$subj/$dtidir/bbl/eddy_results/dico_corrected/$scanid.dico_dico.nii -o $path$subj/$dtidir/bbl/dtifit/dico_corrected/no_motion_regressors/dti_eddy_no_CNI_rotated_bvecs -m $path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz -r $path$subj/$dtidir/bbl/raw_dti/$scanid".dti_rotated.bvec" -b $bvals`  
	`#Estimate tensor with confound regressors and with rotated b-vectors file`  
		`echo "moving on to next, using 6 parameter motion as confound regressors and rotating bvecs"`  
		`logrun dtifit -k $path$subj/$dtidir/bbl/eddy_results/dico_corrected/$scanid.dico_dico.nii -o $path$subj/$dtidir/bbl/dtifit/dico_corrected/motion_regressors/dti_eddy_with_CNI_rotated_bvecs -m $path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz -r $path$subj/$dtidir/bbl/raw_dti/$scanid".dti_rotated.bvec" -b $bvals --cni=$path$subj/$dtidir/bbl/eddy_results/$scanid.6param.eddy_parameters`
		`echo "running dtifit in standard FSL pipeline"`  
		`else`  
		`echo "ERROR: DTIFIT fail- dico corrected"`  
		`error_msg7="ERROR: DTIFIT fail- dico corrected"`  
		`echo $subj $error_msg1 $error_msg2 $error_msg3 $error_msg4 $error_msg5 $error_msg6 $error_msg7 >> $process_fail`  
		`fi`  

10) Estimate tensors with and without motion regressors for non-distortion corrected rotated bvecs  

`		if [ -e $path$subj/$dtidir/bbl/eddy_results/$scanid"_eddy.nii.gz" ] ; then`  
		`logrun dtifit -k $path$subj/$dtidir/bbl/eddy_results/$scanid"_eddy.nii.gz" -o $path$subj/$dtidir/bbl/dtifit/non_dico_corrected/no_motion_regressors/dti_eddy_no_CNI_rotated_bvecs -m $path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz -r $path$subj/$dtidir/bbl/raw_dti/$scanid".dti_rotated.bvec" -b $bvals`  
		`#motion regressor`  
		`echo "moving on to next, using 6 parameter motion as confound regressors"`  
		`logrun dtifit -k $path$subj/$dtidir/bbl/eddy_results/$scanid"_eddy.nii.gz" -o $path$subj/$dtidir/bbl/dtifit/non_dico_corrected/motion_regressors/dti_eddy_with_CNI_rotated_bvecs -m $path$subj/$dtidir/bbl/raw_dti/dtistd_2_$scanid.mask.nii.gz -r $path$subj/$dtidir/bbl/raw_dti/$scanid".dti_rotated.bvec" -b $bvals --cni=$path$subj/$dtidir/bbl/eddy_results/$scanid.6param.eddy_parameters`  
		`echo "running dtifit in standard FSL pipeline"`  
		`else`  
		`echo "ERROR: DTIFIT fail- non-dico corrected"`  
		`error_msg8="ERROR: DTIFIT fail- non-dico corrected"`  
		`echo $subj $error_msg1 $error_msg2 $error_msg3 $error_msg4 $error_msg5 $error_msg6 $error_msg7 $error_msg8 >> $process_fail`  
		`fi`  

***

# DTI Post Processing: QA Extraction

### Set necessary variables, extract DTI qa metrics for each subject and output to an aggregated csv

**Script:** /import/monstrum/ONM/scripts/DTI/get_qa_results.sh  

**Requires:**  
  * Full path to ONM subjects (i)   
    `/import/monstrum/ONM/subjects/*`  
  * Output file (out)    
     `out='/import/monstrum/ONM/group_results/DTI/ONM_qa_results.txt'`   

**Steps:**  

1)  loop through each subject in the subject directory and set necessary variables  

`#this is the csv file that will contain the qa output for all subjects`  
`out='/import/monstrum/ONM/group_results/DTI/ONM_qa_results.txt'`  
`#for each subject in ONM subjects directory`  
`for i in /import/monstrum/ONM/subjects/*;`  
	`do `  
		`#create variables for bblid and scanid		`  
		`bblid=echo $i|cut -d "/" -f 6 |cut -d "_" -f1; `  
		`scanid=echo $i|cut -d "/" -f 6 |cut -d "_" -f2;  `  

2)  checks if subject's qa data already exists in the output file and if it does, skip them    
`grep -q "$bblid $scanid" $out && echo $bblid $scanid "has already been processed" && continue `  

3) for each subject, create variables with each qa metric to output  

		#move into the subject's DTI/bbl/qa directory, and print to the screen the qa file
		cd $i/*DTI*/bbl/qa; 
		ls *.qa
		echo "gathering data"

		#create variables for the different qa metrics with the values for that subject
		clipcount=$(cat *.qa |grep clipcount |awk '{print $2}');
		tsnr=$(cat *.qa |grep tsnr |awk '{print $2}'); 
		gmean=$(cat *.qa |grep gmean |awk '{print $2}');
		drift=$(cat *.qa |grep drift |awk '{print $2}');
		outmax=$(cat *.qa |grep outmax |awk '{print $2}');
		outmean=$(cat *.qa |grep outmean |awk '{print $2}');
		outcount=$(cat *.qa |grep outcount |awk '{print $2}');
		meanABSrms=$(cat *.qa |grep meanABSrms |awk '{print $2}');
		meanRELrms=$(cat *.qa |grep meanRELrms |awk '{print $2}');
		maxABSrms=$(cat *.qa |grep maxABSrms |awk '{print $2}');
		maxRELrms=$(cat *.qa |grep maxRELrms |awk '{print $2}');  

4) Append those metrics to the output file and move on to the next subject  

	    #output the subject ids and qa metrics to the output file  
	    echo $bblid $scanid $clipcount $tsnr $gmean $drift $outmax $outmean $outcount $meanABSrms $meanRELrms $maxABSrms $maxRELrms >>$out;  
	    #move back into the subject's directory (out of their DTI/bbl/qa directory)  
	    cd $i;  
          done  

***


# DTI Post Processing: Bedpostx Part One

### Set necessary variables, copy data to standardized naming, submit bedpostx script 

**Script:** /import/monstrum/ONM/scripts/DTI/bedpostx_submit.sh    

**Requires:**  
  * Full path to ONM subject's DTI directories (i)   
    `/import/monstrum/ONM/subjects/[bblid_scanid]/[DTI directory]`  
  * Output path to last bedpostx output to be created (bedpost_file)    
     `$i/bedpostx.bedpostX/mean_S0samples.nii.gz`   

**Steps:**  

1)  loop through each subject in ONM with DTI data and set necessary variables  

        #for each ONM subject with DTI data    
        for i in ls -d /import/monstrum/ONM/subjects/*/*DTI*64*; do    
          #create variables for the subject id and the final output of bedpostx    
          subid=echo $i | cut -d "/" -f 6   
          bedpost_file=ls -d $i/bedpostx.bedpostX/mean_S0samples.nii.gz   

2) check if the final bedpostx output exists, and if it doesn't then run the rest of the script  

        if [ "X$bedpost_file" == "X" ]; then     
	    #print to the screen which subject is being processed  
	    echo "........................... Processing subject "$subid  

3) check if the bedpostx folder exists, and if it doesn't make it and copy the necessary files into that directory naming them as bedpostx requires. **NOTE:** for many downloads from ONM there are TWO DTI niftis, bvec files, and bval files. This will cause the script to fail. You must go into the DTI directory and delete one of the sets before running this script. The sets are identical so either is fine.    

		     if [ ! -e $i/bedpostx ]; then  
		     echo "making directory"  
		     mkdir $i/bedpostx  
		    # copy dti.nii.gz and associated bvecs and bvals files to working bedpostx directory    
		    cp $i/nifti/*.bvec $i/bedpostx/bvecs  
		    cp $i/nifti/*.bval $i/bedpostx/bvals  
		    cp $i/nifti/*DTI*.nii.gz $i/bedpostx/data.nii.gz  
		    cp $i/bbl/raw_dti/dtistd_2_*.mask.nii.gz $i/bedpostx/nodif_brain_mask.nii.gz  

		    #if the bedpostx directory exists then print to the screen  
		    else  
		    echo "Bedpostx folder structure complete"  
		    fi  

4) append the subject id to a joblist, get the number of subjects in the joblist and run the bedpostx script 

        echo $subid >> $joblist    
        fi    
        done    
           
        #get the number of subjects that will be run for bedpostx    
        ntasks=$(cat $joblist | wc -l)    
        #submit the bedpostx_run.sh script to the grid with the joblist of subjects to be run    
        qsub -V -q all.q -S /bin/bash -o ~/onm_bedpostx_logs -e ~/onm_bedpostx_logs -t 1-${ntasks} /import/monstrum/ONM/scripts/DTI/bedpostx_run.sh $joblist    


***


# DTI Post Processing: Bedpostx Part Two

### Set necessary variables passed by bedpostx_submit.sh and run FSL bedpostx

**Script:** /import/monstrum/ONM/scripts/DTI/bedpostx_run.sh    

**Requires:**  
  * Bedpostx submit wrapper script to be run  
    `/import/monstrum/ONM/scripts/DTI/bedpostx_submit.sh`  

**Steps:**  

1)  loop through each subject passed by the wrapper script and set necessary variables   

        #this is the subject list given by the wrapper script    
        subjlist=$1    
        subj=$(cat $subjlist|sed -n "${SGE_TASK_ID}p")  #only use for array jobs, comment out for non-grid   testing  

2) Run bedpostx (for more information see: [FSL bedpostx wiki](https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FDT/UserGuide#BEDPOSTX)  

`bedpostx /import/monstrum/ONM/subjects/$subj/[DTI directory]/bedpostx/`

