# **Overview**

Below the steps to run post-processing and QA on FreeSurfer data for ONM are detailed. The scripts are to be run after FreeSurfer has been run (see previous wiki: [FreeSurfer-Processing-Pipeline](https://github.com/PennBBL/ONM/wiki/FreeSurfer-Processing-Pipeline)).


# Scripts Overview:  

Run /import/monstrum/ONM/scripts/pipelines/4_freesurfer_processing_pipeline.sh to run the following scripts:

* /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh  
* /import/monstrum/ONM/scripts/structural/freesurfer/extract_sulc_depth.sh  
* /import/monstrum/ONM/scripts/structural/freesurfer/extract_cortial_thickness_sulc_label.sh  
* /import/monstrum/ONM/scripts/structural/freesurfer/imscribe_rois_prep_7T.sh  
* /import/monstrum/ONM/scripts/structural/freesurfer/extract_stats.sh  
* /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  
  * also calls: 
    * /import/monstrum/ONM/scripts/structural/freesurfer/qa/aparc.stats.meanthickness.totalarea.sh  
    * /import/monstrum/ONM/scripts/structural/freesurfer/qa/cnr_flag.sh  
    * /import/monstrum/ONM/scripts/structural/freesurfer/qa/flag_outliers.R    

Moves the processed FreeSurfer data to the necessary directories, converts and extracts ROI data, and runs the quality assurance pipeline for FreeSurfer 5.3 and outputs several csv's with subject specific QA data. 


***

# Create appropriate directory structure:  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/symlink_setup.sh   

The result of this script is that there is no longer processed Freesurfer data in the /import/monstrum/ONM/group_results/freesurfer/working_subjects directory and it is instead in both the /import/monstrum/ONM/group_results/freesurfer/subjects directory and in each subject's MPRAGE directory under a sub-folder called freesurfer.  

**Requires:**  
 * path to the final output for ONM processed FreeSurfer data (symlinkdir)  
    * symlinkdir=/import/monstrum/ONM/group_results/freesurfer/subjects  
 * path to current output for processed FreeSurfer data (workingdir)    
    * workingdir=/import/monstrum/ONM/group_results/freesurfer/working_subjects    

**Steps:**  

1) Sets necessary variables    

        #get the output directory for the processed freesurfer data  
        symlinkdir=/import/monstrum/ONM/group_results/freesurfer/subjects  
        
        #get the current directory where the freesurfer data lives for newly processed subjects  
        workingdir=/import/monstrum/ONM/group_results/freesurfer/working_subjects  

2) Loops through each subject and creates subject specific variables for their subject id, current FreeSurfer processed data path, and MPRAGE directory.  

        #for each newly processed subject in the working subjects directory  
        for i in `ls -d $workingdir/*_*`;do  
              
	    #print the subject id to the screen
	    echo $i  
                
	    #create variables for the subject id, the path in the working directory, and their mprage directory
	    subid=`echo $i | cut -d "/" -f 8`  
	    workdir=$(ls -d "$i" 2>/dev/null)
	    mprage=$(ls -d /import/monstrum/ONM/subjects/"$subid"/*MPRAGE_TI1110_ipat2_moco3 2>/dev/null | grep -v "um0" | tail -n 1)  
	    
	    #print the path to their mprage directory to the screen          
	    echo $mprage  

3) Checks that their freesurfer processed data doesn't already exist in their MPRAGE directory, and if it doesn't then it moves their working directory freesurfer processed data into their MPRAGE directory in a sub-directory called freesurfer  

	    #if their data is in working directory and they have an mprage directory  
	    if [ ! -z $workdir ] && [ ! -z $mprage ]; then  
                         
		    #and they don't have a mprage freesurfer directory then  
		    if [ ! -e "$mprage"/freesurfer ]; then  
	                    
			    #move their working subjects freesurfer data to an mprage freesurfer directory  
			    mv $workdir "$mprage"/freesurfer  
		    else  
			    echo "freesurfer directory "$mprage"/freesurfer exists"  
		    fi  
	    else  
		echo "no mprage and/or no freesurfer working directory for" $subid
	    fi  

4) Sets variables for the path to the output for ONM Freesurfer processed data which will be symlinked to the MPRAGE freesurfer directory that was created in the previous step. Then it moves on to the next subject.  

	    #get a variable for the subject's mprage freesurfer directory  
	    direc=$(ls -d "$mprage"/freesurfer 2>/dev/null)  
                  
	    #print the path for this directory to the screen and where the data will be symlinked  
	    echo $direc  
	    echo $symlinkdir/$subid	  
                  
	    #if the subject's mprage freesurfer directory has data and their symlink group results subjects directory does not then  
	    if [ ! -z $direc ] && [ ! -e $symlinkdir/$subid ]; then  
                              
		    #print the path to the screen where the data will be symlinked  
		    echo $direc $symlinkdir/$subid  
                          
		    #symlink the mprage freesurfer directory and the group results freesurfer subjects directory  
		    ln -s $direc $symlinkdir/$subid 
	    else     
		    echo "no freesurfer folder for $subid"  
	    fi  
        done  


	


***  

# Extract orbital and olfactory sulci data:  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/extract_sulc_depth.sh   

**Requires:**  
 * path to the ONM subjects (SUBJECTS_DIR)  
    * export SUBJECTS_DIR="/import/monstrum/ONM/subjects"  
 * path to each subject's MPRAGE freesurfer directory (surfdir)  
 * path to the output for this script which is the rois_turetsky directory in each subject's MPRAGE freesurfer directory  
    * roidir=ls -d "$surfdir"/rois_turetsky  

**Steps:**  

1) Loop through subjects and set necessary variables  

        # set the env variable for subjects dir used by freesurfer  
        export SUBJECTS_DIR="/import/monstrum/ONM/subjects"  
                  
        #move into the subjects directory for onm  
        cd "$SUBJECTS_DIR"  
                  
        #for each onm subject  
        for i in *_*  
        do  
                  
        #create variables with that subject's mprage freesurfer directory, and their rois_turetsky directory  
        surfdir=ls -d "$i"/*_MPRAGE*moco3/freesurfer  
        roidir=ls -d "$surfdir"/rois_turetsky  

2) check if the final output for this script exists, and if not then  

`if [ "X$roidir" == "X" ] ; then`  

3) make the directory for the output  

`mkdir "$surfdir"/rois_turetsky`  

4) create label files from a specified annotation file and outputs them to the rois_turetsky directory  

`mri_annotation2label --subject "$surfdir" --hemi rh --annotation aparc.a2009s --outdir "$surfdir"/rois_turetsky`  
`mri_annotation2label --subject "$surfdir" --hemi lh --annotation aparc.a2009s --outdir "$surfdir"/rois_turetsky`  

5) extract output summary stats from curvature or label files  

       mris_curvature_stats -m -l "$surfdir"/rois_turetsky/rh.S_orbital_med-olfact.label -o "$surfdir"/rois_turetsky/"$i".rh.olfactory_sulcus "$surfdir" rh sulc  
       mris_curvature_stats -m -l "$surfdir"/rois_turetsky/lh.S_orbital_med-olfact.label -o "$surfdir"/rois_turetsky/"$i".lh.olfactory_sulcus "$surfdir" lh sulc  
       mris_curvature_stats -m -l "$surfdir"/rois_turetsky/rh.S_orbital-H_Shaped.label -o "$surfdir"/rois_turetsky/"$i".rh.orbital_sulcus "$surfdir" rh sulc  
       mris_curvature_stats -m -l "$surfdir"/rois_turetsky/lh.S_orbital-H_Shaped.label -o "$surfdir"/rois_turetsky/"$i".lh.orbital_sulcus "$surfdir" lh sulc  

6) create variables for extracted area, minimum, maximum, and mean from this data  

       # parse the file  
       function parseoutfile()  
       {  
       filename=$1  
       #Raw Total Surface Area  
       tot_surf_area=`cat $filename|grep Total|grep Area|head -1|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       #ROI Surface Area  
       roi_surf_area=`cat $filename|grep ROI|grep Area|head -1|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       #Raw min  
       roi_min=`cat $filename|grep Min|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       #raw max  
       roi_max=`cat $filename|grep Max|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       # Raw mean positive integral  
       roi_mean_pos_int=`cat $filename|grep Mean|grep Positive|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       # Raw mean negative integral  
       roi_mean_neg_int=`cat $filename|grep Mean|grep Negative|cut -d ':' -f2| sed 's/^ *//g'|cut -d ' ' -f1`  
       #print to the screen all the extracted variables  
       echo $tot_surf_area $roi_surf_area $roi_min $roi_max $roi_mean_pos_int $roi_mean_neg_int  
              
       }  

7) create variables for the left and right olfactory and orbital frontal sulci  

       lh_olf_sulc=$(parseoutfile "$surfdir"/rois_turetsky/"$i".lh.olfactory_sulcus)  
       rh_olf_sulc=$(parseoutfile "$surfdir"/rois_turetsky/"$i".rh.olfactory_sulcus)  
       lh_orb_sulc=$(parseoutfile "$surfdir"/rois_turetsky/"$i".lh.orbital_sulcus)  
       rh_orb_sulc=$(parseoutfile "$surfdir"/rois_turetsky/"$i".rh.orbital_sulcus)  

8) output this data into the output files  

       echo "$i" "$lh_olf_sulc" >> /import/monstrum/ONM/group_results/freesurfer/stats/lh_olf_sulc_onm.txt  
       echo "$i" "$rh_olf_sulc" >> /import/monstrum/ONM/group_results/freesurfer/stats/rh_olf_sulc_onm.txt  
       echo "$i" "$lh_orb_sulc" >> /import/monstrum/ONM/group_results/freesurfer/stats/lh_orb_sulc_onm.txt  
       echo "$i" "$rh_orb_sulc" >> /import/monstrum/ONM/group_results/freesurfer/stats/rh_orb_sulc_onm.txt  
       echo ".........."  

9) if the output from this script already exists, then skip this subject and move to the next one  

       elif [ ! "X$roidir" == "X" ] ; then  
       echo $i "rois turetsky folder exists, subject already run"  
                
       else  
       echo "ERROR"  
                
       fi  
                
       done  


***

# Extract data for olfactory and orbital sulci and output into an aggregate file 

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/extract_cortial_thickness_sulc_label.sh   

**Requires:**  
 * path to the ONM subjects (SUBJECTS_DIR)  
    * export SUBJECTS_DIR="/import/monstrum/ONM/subjects"  
 * path to the subject's MPRAGE freesurfer directory (surfdir)      

**Steps:**  

1) Loop through subjects and set necessary variables

        # set the env variable for subjects dir used by freesurfer  
        export SUBJECTS_DIR="/import/monstrum/ONM/subjects"  
                  
        #move into the subjects directory for ONM  
        cd "$SUBJECTS_DIR"  
                  
        #for each ONM subject  
        for i in *_*  
        do  
          
        #create variable for freesurfer directory for that subject  
        surfdir=`ls -d "$i"/*MPRAGE*moco3/freesurfer`  

2) if the subject's data isn't in the aggregated output file then  

`if ! grep -q $i /import/monstrum/ONM/group_results/freesurfer/olf_orb_avg_cort_thick.txt`  
`then`  

3) get the thickness for the left and right olfactory and orbital sulci, and create variables with that information  

        lorbth=`mris_anatomical_stats -l "$SUBJECTS_DIR"/"$surfdir"/rois_turetsky/lh.S_orbital-H_Shaped.label $surfdir lh|grep thickness|sed 's/ //g'|cut -d"=" -f2`  
        rorbth=`mris_anatomical_stats -l "$SUBJECTS_DIR"/"$surfdir"/rois_turetsky/rh.S_orbital-H_Shaped.label $surfdir rh|grep thickness|sed 's/ //g'|cut -d"=" -f2`  
        lolfth=`mris_anatomical_stats -l "$SUBJECTS_DIR"/"$surfdir"/rois_turetsky/lh.S_orbital_med-olfact.label $surfdir lh|grep thickness|sed 's/ //g'|cut -d"=" -f2`  
        rolfth=`mris_anatomical_stats -l "$SUBJECTS_DIR"/"$surfdir"/rois_turetsky/rh.S_orbital_med-olfact.label $surfdir rh|grep thickness|sed 's/ //g'|cut -d"=" -f2`   

4) output that data to the aggregate output file  

`echo $i $lorbth $rorbth $lolfth $rolfth >> /import/monstrum/ONM/group_results/freesurfer/olf_orb_avg_cort_thick.txt`  

5) if the data already existed in the file then skip the subject and move to the next subject  

        #print to the screen when that subject is done  
        echo ".........." $i "...done"  
                  
        #if their data was already found in the output file then don't process and print that they were already run to the screen  
        else  
        echo $i "already run"  
        fi  
        done  

***

# Prepare the necessary ROIs for 7T registration using freesurfer output  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/imscribe_rois_prep_7T.sh     

**Requires:**  
 * path to the ONM freesurfer subject output (SUBJECTS_DIR)  
    * SUBJECTS_DIR=/import/monstrum/ONM/group_results/freesurfer/subjects   
 * FreeSurfer specific path  
    * source /import/monstrum/Applications/freesurfer/SetUpFreeSurfer.sh        

**Steps:**  

1) Loop through subjects and set necessary variables

        SUBJECTS_DIR=/import/monstrum/ONM/group_results/freesurfer/subjects  
          
        #Check that Subjects directory was set:  
        source /import/monstrum/Applications/freesurfer/SetUpFreeSurfer.sh  
          
        #for each ONM subject with processed freesurfer data  
        for i in "$SUBJECTS_DIR"/*_*  
        do  
          
        #create a variable with the subject id and print that to the screen  
        subid=`basename $i`;  
        echo " Processing subject "$subid  
          
        #create a variable which gets the ROI directory for output  
        roisfolder=$(ls -d "$i"/ROIs)  

2) check if ROI folder is present or else make one, also make a 7T_prep directory  

        if [ ! -d "$roisfolder" ]; then  
        echo "ROIs folder does not exist..creating folder for this subject"  
        mkdir "$i"/ROIs;  
        mkdir "$i"/7T_prep;  

3) run FreeSurfer's Annotation to Label for each ROI (for both aparc and aparc.a2009s) and create a registration file    

        mri_annotation2label --subject $subid --hemi lh --annotation aparc.a2009s --outdir "$i"/ROIs;   
        mri_annotation2label --subject $subid --hemi rh --annotation aparc.a2009s --outdir "$i"/ROIs;  
        mri_annotation2label --subject $subid --hemi lh --annotation aparc --outdir "$i"/ROIs;   
        mri_annotation2label --subject $subid --hemi rh --annotation aparc --outdir "$i"/ROIs;  

        tkregister2 --mov "$i"/mri/rawavg.mgz --noedit --s $subid --regheader --reg "$i"/mri/register.dat;  

4) run FreeSurfer's Surface label to Volume for each ROI to be used at 7T   

        mri_label2vol --label "$i"/ROIs/rh.entorhinal.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi rh --o "$i"/ROIs/"$subid"_rh_entorhinal.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;  
        mri_label2vol --label "$i"/ROIs/rh.medialorbitofrontal.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi rh --o "$i"/ROIs/"$subid"_rh_medialorbitofrontal.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;   
        mri_label2vol --label "$i"/ROIs/rh.temporalpole.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi rh --o "$i"/ROIs/"$subid"_rh_temporalpole.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;   
        mri_label2vol --label "$i"/ROIs/lh.entorhinal.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi lh --o "$i"/ROIs/"$subid"_lh_entorhinal.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;  
        mri_label2vol --label "$i"/ROIs/lh.medialorbitofrontal.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi lh --o "$i"/ROIs/"$subid"_lh_medialorbitofrontal.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;   
        mri_label2vol --label "$i"/ROIs/lh.temporalpole.label --temp "$i"/mri/rawavg.mgz --subject $subid --hemi lh --o "$i"/ROIs/"$subid"_lh_temporalpole.nii.gz --proj frac 0 1 .1 --fillthresh .3 --reg "$i"/mri/register.dat;   
        
        echo "finished converting label to volume ...."  

5) convert freesurfer images to nifti images  

        #Convert whole brain MGZ to NIFTI:  
        mri_convert "$i"/mri/rawavg.mgz "$i"/mri/"$subid"_rawavg.nii.gz;  
        #Convert aseg (subcortex) to NIFTI:  
        mri_convert -rl "$i"/mri/rawavg.mgz -rt nearest "$i"/mri/aseg.mgz "$i"/mri/"$subid"_aseg2raw.nii.gz;  

6) force RAI default images to RPI orientation  

        /import/speedy/scripts/melliott/force_RPI.sh "$i"/mri/"$subid"_rawavg.nii.gz "$i"/mri/"$subid"_rawavg_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/mri/"$subid"_aseg2raw.nii.gz "$i"/mri/"$subid"_aseg2raw_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_rh_entorhinal.nii.gz "$i"/ROIs/"$subid"_rh_entorhinal_RPI.nii.gz   
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_rh_medialorbitofrontal.nii.gz "$i"/ROIs/"$subid"_rh_medialorbitofrontal_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_rh_temporalpole.nii.gz "$i"/ROIs/"$subid"_rh_temporalpole_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_lh_entorhinal.nii.gz "$i"/ROIs/"$subid"_lh_entorhinal_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_lh_medialorbitofrontal.nii.gz "$i"/ROIs/"$subid"_lh_medialorbitofrontal_RPI.nii.gz  
        /import/speedy/scripts/melliott/force_RPI.sh "$i"/ROIs/"$subid"_lh_temporalpole.nii.gz "$i"/ROIs/"$subid"_lh_temporalpole_RPI.nii.gz  
        echo "finished converting whole brain mgz and aseg to RPI niftis ...."  

7) create ROIs necessary for 7T (amygdala, entorhinal cortex, temporal pole, medial orbital frontal, and combinations)  

        #Create amygdala ROI  
        echo "creating Amygdala ROI ...."  
        fslmaths "$i"/mri/"$subid"_aseg2raw_RPI.nii.gz -uthr 54 -thr 54 "$i"/ROIs/"$subid"_right_amgydala_RPI.nii.gz;  
          
        #Create Entorhinal+Amygdala ROI  
        echo "Creating Entorhinal+Amygdala ROI ...."  
        fslmaths "$i"/ROIs/"$subid"_rh_entorhinal_RPI.nii.gz -add "$i"/ROIs/"$subid"_right_amgydala_RPI.nii.gz "$i"/ROIs/"$subid"_ento+amyg_RPI.nii.gz;   
          
        #Make Ento+Amyg mask binary  
        fslmaths "$i"/ROIs/"$subid"_ento+amyg_RPI.nii.gz -bin "$i"/ROIs/"$subid"_rh_ento+amyg_RPI_mask.nii.gz;  
        fslmaths "$i"/ROIs/"$subid"_ento+amyg_RPI.nii.gz -bin "$i"/ROIs/"$subid"_lh_ento+amyg_RPI_mask.nii.gz;  
        echo "Finished processing subject " $subid"...."   
        
        #Create Entorhinal+Temporal Pole ROI  
        echo "Creating Entorhinal+TemporalPole ROI ...."  
        fslmaths "$i"/ROIs/"$subid"_rh_entorhinal_RPI.nii.gz -add "$i"/ROIs/"$subid"_rh_temporalpole_RPI.nii.gz "$i"/ROIs/"$subid"_rh_ento+temporalpole_RPI.nii.gz;   
        fslmaths "$i"/ROIs/"$subid"_lh_entorhinal_RPI.nii.gz -add "$i"/ROIs/"$subid"_lh_temporalpole_RPI.nii.gz "$i"/ROIs/"$subid"_lh_ento+temporalpole_RPI.nii.gz;   
          
        #Make Ento+TemporalPole mask binary  
        fslmaths "$i"/ROIs/"$subid"_rh_ento+temporalpole_RPI.nii.gz -bin "$i"/ROIs/"$subid"_rh_ento+temporalpole_RPI_mask.nii.gz;  
        fslmaths "$i"/ROIs/"$subid"_lh_ento+temporalpole_RPI.nii.gz -bin "$i"/ROIs/"$subid"_lh_ento+temporalpole_RPI_mask.nii.gz;  
          
        #Make Medial Orbital Frontal mask binary  
        fslmaths "$i"/ROIs/"$subid"_rh_medialorbitofrontal_RPI.nii.gz -bin "$i"/ROIs/"$subid"_rh_medialorbitofrontal_RPI_mask.nii.gz;  
        fslmaths "$i"/ROIs/"$subid"_lh_medialorbitofrontal_RPI.nii.gz -bin "$i"/ROIs/"$subid"_lh_medialorbitofrontal_RPI_mask.nii.gz;  
        echo "Finished processing subject " $subid"...."   
  
8) move data into 7t prep directories and move to next subject  

        mv "$i"/ROIs/*.nii.gz "$i"/7T_prep/  
        mv "$i"/mri/*.nii.gz "$i"/7T_prep/  
          
        echo "Finished processing subject " $subid"...."   
          
        fi  
          
        done  


***

# Extract volume and thickness for ROIs of interest (temporal pole, entorhinal cortex, and medial frontal cortex)  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/extract_stats.sh      

**Requires:**  
 * path to the ONM freesurfer subject aparc stats output (path)  
    * path=ls -d /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats   
 * path to ONM freesurfer subject data  
    * /import/monstrum/ONM/group_results/freesurfer/subjects/*_*/stats          

**Steps:**  

1) Loop through subjects and set necessary variables

        #get the path to the group results aparc.stats directory where the output will go  
        path=`ls -d /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats`  
          
        #for each processed subject for freesurfer  
        for i in `ls -d /import/monstrum/ONM/group_results/freesurfer/subjects/*_*/stats`; do   
          
        #create variables for subject id, bblid, and scanid  
        subid=`echo $i | cut -d "/" -f 8`  
        bblid=`echo $subid | cut -d "_" -f 1`  
        scanid=`echo $subid | cut -d "_" -f 2`  

          
2) check if the subject's data already exists in the output file and if it does skip the subject  

        grep -q $scanid $path/rois_turetsky.csv && echo $subid "has already been processed" && continue  
          
        #print which subject is being worked on  
        echo ".............Extracting stats for" $subid  

3) extract the ICV (intracranial volume) for the subject and output it to an aggregate file  

        icv=`grep 'EstimatedTotalIntraCranialVol' $i/aseg.stats | cut -d " " -f 9 | cut -d "," -f 1`  
          
        #output the icv data to an aggregated icv output file  
        echo $subid $icv >> $path/icv.txt  

4) create variables for left and right temporal pole, entorhinal cortex, and medial orbital frontal cortex volume and thickness for that subject        

        lh_temporal_vol=`grep 'temporalpole' $i/lh.aparc.stats | cut -d " " -f 38`  
        lh_temporal_thick=`grep 'temporalpole' $i/lh.aparc.stats | cut -d " " -f 40`  
        rh_temporal_vol=`grep 'temporalpole' $i/rh.aparc.stats | cut -d " " -f 38`  
        rh_temporal_thick=`grep 'temporalpole' $i/rh.aparc.stats | cut -d " " -f 40`  
        lh_ent_vol=`grep 'entorhinal' $i/lh.aparc.stats | cut -d " " -f 40`  
        lh_ent_thick=`grep 'entorhinal' $i/lh.aparc.stats | cut -d " " -f 42`  
        rh_ent_vol=`grep 'entorhinal' $i/rh.aparc.stats | cut -d " " -f 40`  
        rh_ent_thick=`grep 'entorhinal' $i/rh.aparc.stats | cut -d " " -f 42`  
        lh_med_vol=`grep 'medialorbitofrontal' $i/lh.aparc.stats | cut -d " " -f 29`  
        lh_med_thick=`grep 'medialorbitofrontal' $i/lh.aparc.stats | cut -d " " -f 31`  
        rh_med_vol=`grep 'medialorbitofrontal' $i/rh.aparc.stats | cut -d " " -f 29`  
        rh_med_thick=`grep 'medialorbitofrontal' $i/rh.aparc.stats | cut -d " " -f 31`  
   

5) output this data to an aggregate file  

`echo "$bblid,$scanid,$icv,$lh_temporal_vol,$lh_temporal_thick,$rh_temporal_vol,$rh_temporal_thick,$lh_ent_vol,$lh_ent_thick,$rh_ent_vol,$rh_ent_thick,$lh_med_vol,$lh_med_thick,$rh_med_vol,$rh_med_thick" >> $path/rois_turetsky.csv`  

***


# QA Pipeline:

**Wrapper Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  

**Requires:**  
* subject list in the form of a text file (slist)     
    * slist=/import/monstrum/ONM/redcap/subject_variables/bblid_scanid.csv    
* FreeSurfer specific environment variables to be set (QA_TOOLS, FREESURFER_HOME)      
        export SUBJECTS_DIR=/import/monstrum/ONM/group_results/freesurfer/subjects    
        export QA_TOOLS=/import/monstrum/Applications/freesurfer/QAtools_v1.1    
        export FREESURFER_HOME=/import/monstrum/Applications/freesurfer.old/    
        export PATH=$FREESURFER_HOME/bin/:$PATH    

The code is broken down into seven main sections:
 * Create subcortical volume segmentation csv - aseg stats
 * Create mean QA data charts (thickness and surface area charts)
 * Create parcellation csv's - aparc stats
 * Create CNR csv
 * Flag subjects based on whether they are an outlier (>2 SD based on full sample of ONM) on at least one of the following measures:  
     * Mean thickness
     * Total surface area
     * Cortical volume
     * Subcortical gray matter
     * Cortical White matter
     * CNR 
     * SNR
     * ROI- Raw cortical thickness
     * Flag  (gray/csf flag, gray/white flag, euler number flag, number outliers rois thickness flag, total outliers)  
  * Create SNR csv  

# Output:

The csv that contains the final QA is: /import/monstrum/ONM/group_results/freesurfer/stats/all.flags.n[# subjects].csv  

The final include/exclude decision is based on a sum of the binary flags for the following measures:  

* meanthickness_outlier  
* totalarea_outlier    
* SubCortGrayVol_outlier  
* CortexVol_outlier  
* CorticalWhiteMatterVol_outlier  
* cnr_outlier  
* snr_outlier  
* noutliers.thickness.rois_outlier  
* noutliers.lat.thickness.rois_outlier  

If there is a 1 in any of the aforementioned flag columns for a subject, the subject should be excluded based on automatic QA. 

All output from the QA pipeline:    
 * Aseg stats   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aseg.stats/aseg.stats.volume.csv  
 * Mean thickness and total area    
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/bilateral.meanthickness.totalarea.csv  
 * Left hemisphere thickness   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/lh.aparc.stats.thickness.csv   
 * Right hemisphere thickness   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/rh.aparc.stats.thickness.csv  
 * Left hemisphere volume   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/lh.aparc.stats.volume.csv   
 * Right hemisphere volume   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/rh.aparc.stats.volume.csv    
 * Left hemisphere area   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/lh.aparc.stats.area.csv  
 * Right hemisphere area   
  * /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/rh.aparc.stats.area.csv  
 * CNR data  
  * /import/monstrum/ONM/group_results/freesurfer/stats/cnr/cnr_buckner.csv  
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers) 
  * /import/monstrum/ONM/group_results/freesurfer/stats/all.flags.n[# of subjects].csv  
 * SNR csv 
   * /import/monstrum/ONM/group_results/freesurfer/stats/cnr/snr.txt  

### Create subcortical volume segmentation csv - aseg stats  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  

**Steps:**  

1) Checks to make sure that the aseg.stats csv does not exist, and if it doesn't then make the appropriate directory  

        if [ ! -e "$SUBJECTS_DIR/../stats/aseg.stats" ]; then  
	        mkdir -p $SUBJECTS_DIR/../stats/aseg.stats  
        fi  
                 

2) It then runs asegstats2table which takes each subject's subcortical stats file created by recon-all and outputs the data into a table in which each row is a subject and each column is a segmentation volume (in mm3). If a subject is missing their aseg file then that subject is skipped (using the --skip argument to asegstats2table).  

    `asegstats2table --subjectsfile=$slist -t $SUBJECTS_DIR/../stats/aseg.stats/aseg.stats.volume.csv -m volume --skip`    
 
3) The output table is /import/monstrum/ONM/group_results/freesurfer/stats/aseg.stats/aseg.stats.volume.csv   

### Create mean QA data charts (thickness and surface area charts)  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/aparc.stats.meanthickness.totalarea.sh    

**Requires:**  
  * Arguments passed by /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh
     * subject list (slist)  
     * freesurfer subjects directory (SUBJECTS_DIR)  

**Steps:**  

1) Sets variables based on those passed by wrapper script

`export SUBJECTS_DIR=$2`  
`slist=$1`  


2) Checks to make sure that the aparc.stats csv does not exist, and if it doesn't then make the appropriate directory  

       if [ ! -e $SUBJECTS_DIR/../stats/aparc.stats ]; then  
	       mkdir $SUBJECTS_DIR/../stats/aparc.stats  
       fi  

3) Creates and outputs headers to the aggregate file /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/bilateral.meanthickness.totalarea.csv  

    `echo "bblid,scanid,rh.meanthickness,rh.totalarea,lh.meanthickness,lh.totalarea" > $SUBJECTS_DIR/../stats/aparc.stats/bilateral.meanthickness.totalarea.csv`    

4) Loops through subjects and pulls bblid and scanid from slist    

        for i in $(cat $slist); do  
        bblid=$(echo $i | cut -d"_" -f1)  
        scanid=$(echo $i | cut -d"_" -f2)  
  
5) Checks for the subject's freesurfer data and if it doesn't exist it prints an error to the screen   

         if [ ! -e $SUBJECTS_DIR/${bblid}_${scanid} ]; then  
		         echo "no subject directory for $bblid $scanid"  

6) If the data does exist, it greps for "MeanThickness" and "SurfArea" in each subject's aparc stats file created by recon-all    

	         else  
                          
		         ### EXTRACT RH MEAN THICKNESS AND TOTAL AREA ###  
		         ################################################  
		         subdir=$SUBJECTS_DIR/${bblid}_${scanid}  
		         if [ ! -e "$subdir/stats/rh.aparc.stats" ]; then  
			         echo "no rh.aparc.stats file for $bblid $scanid"  
			         rmt="NA"  
			         rta="NA"  
		         else  
			         string=`grep MeanThickness,  $subdir/stats/rh.aparc.stats`   
			         rmt=`echo $string | cut -d "," -f 4`  
			         string=`grep SurfArea,  $subdir/stats/rh.aparc.stats`   
			         rta=`echo $string | cut -d "," -f 4`  
		         fi  
		           
		         ### EXTRACT LH MEAN THICKNESS AND TOTAL AREA ###  
		         ################################################  
		         if [ ! -e "$subdir/stats/lh.aparc.stats" ]; then  
		         	echo "no lh.aparc.stats file for $bblid $scanid"  
			         lmt="NA"  
			         lta="NA"  
		         else    
			         string=`grep MeanThickness,  $subdir/stats/lh.aparc.stats`   
			         lmt=`echo $string | cut -d "," -f 4`  
			         string=`grep SurfArea,  $subdir/stats/lh.aparc.stats`   
			         lta=`echo $string | cut -d "," -f 4`  
		         fi  


 
7) It outputs this data into an aggregate csv  
  
`echo $bblid,$scanid,$rmt,$rta,$lmt,$lta >> $SUBJECTS_DIR/../stats/aparc.stats/bilateral.meanthickness.totalarea.csv`  


### Create parcellation csv's - aparc stats 

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  

**Steps:**   

1) Run aparcstats2table on each hemisphere/measure combination (left and right hemispheres for volume, thickness, and area). Subject's without aparc stats files are skipped using the --skip flag  

2) Outputs this parcelation data into 6 tables in /import/monstrum/ONM/group_results/freesurfer/stats/aparc.stats/ with the naming convention of [hemi lh/rh].aparc.stats.[measurement volume/thickness/area].csv  

   (Steps 1-2)  

       aparcstats2table --hemi lh --subjectsfile=$slist -t $SUBJECTS_DIR/../stats/aparc.stats/lh.aparc.stats.thickness.csv -m thickness --skip  
       aparcstats2table --hemi rh --subjectsfile=$slist -t $SUBJECTS_DIR/../stats/aparc.stats/rh.aparc.stats.thickness.csv -m thickness --skip  
       aparcstats2table --hemi lh --subjectsfile=$slist -t $SUBJECTS_DIR/../stats/aparc.stats/lh.aparc.stats.volume.csv -m volume --skip  
       aparcstats2table --hemi rh --subjectsfile=$slist -t $SUBJECTS_DIR/../stats/aparc.stats/rh.aparc.stats.volume.csv -m volume --skip  
 
### Create CNR csv  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/cnr_flag.sh  

**Requires:**  
  * Arguments passed by /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  
     * subject list (slist)  
     * freesurfer subjects directory (SUBJECTS_DIR)  

**Steps:**  

1)  set necessary variables passed from wrapper script  

        export SUBJECTS_DIR=$2    
        slist=$1    
                   
        #create a variable which gets the output directory in the group results freesurfer directory under stats    
        outdir=$SUBJECTS_DIR/../stats/cnr    
  
2) check if the output directory for cnr exists and if not then make one  

`if [ ! -e $outdir ]; then mkdir $outdir; fi`   

3) create a variable for the final output file and check if that file exists, if it doesn't then output headers to that file  

        file=$outdir/cnr_buckner.csv  
          
        #if that output file doesn't exist then  
        if [ ! -e $file ]; then  
                
        #output the headers bblid, scanid and cnr to that file  
        echo "bblid,scanid,cnr" > $file  
        fi  

4) loop through subjects and set necessary variables  

        for i in $(cat $slist);do  
                
        #create a variable for the bblid, for the scanid, and print those to the screen  
        bblid=$(echo $i | cut -d"_" -f1)  
        scanid=$(echo $i | cut -d"_" -f2)  
        echo "working on subject $bblid $scanid"  
                 
        #create variables for the surf and mri output directories which hold freesurfer output in each subject's freesurfer directory  
        surf=`ls -d $SUBJECTS_DIR/$i/surf`  
        mri=`ls -d $SUBJECTS_DIR/$i/mri`  

5) check if the subject's data is in the output file already and if it's not then run FreeSurfer's mri_cnr command and output the data to val.txt  

       if ! grep -q "$bblid,$scanid" $file; then  
                  
       mri_cnr $surf $mri/orig.mgz > val.txt  

6) create variables for the cnr value, and subject and output that data to an aggregate file  

       val=`grep "total CNR" val.txt`  
       value=`echo $val |cut -f 4 -d " "`  
       subj=`echo $i |cut -f 6 -d /`  
                       
       #output that data to the cnr_buckner output file  
       echo $bblid,$scanid,$value >> $file  
       fi  
       done  
  
7) remove the temporary val.txt file  

`rm -f val.txt`    


### Create SNR csv  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh  

**Steps:**  

1)  loop through subjects (slist) and run QA_TOOLS recon checker, not checking aseg data, output order of files, or logfile status for outliers or errors and without taking snapshots and output this information into a temporary file  

        for i in $(cat $slist); do    
        $QA_TOOLS/recon_checker -s $i -nocheck-aseg -nocheck-status -nocheck-outputFOF -no-snaps    
        done > temp.txt     

2) grep for subject id and output into temp2.txt  

    `grep "wm-anat-snr results" temp.txt | cut -d"(" -f2 | cut -d")" -f1 >temp2.txt` 

3)  loop through each bblid in temp.txt, and pull the snr value from temp.txt and output to temp3.txt 
    
        for i in $(cat -n temp.txt | grep "wm-anat-snr results" | cut -f1); do    
        echo $(sed -n "$(echo $i +2 | bc)p" temp.txt | cut -f1)    
        done > temp3.txt    

4)  append each subject's snr data into the snr.txt file (/import/monstrum/ONM/group_results/freesurfer/stats/cnr/snr.txt)  

`paste temp2.txt temp3.txt > $SUBJECTS_DIR/../stats/cnr/snr.txt`  

**Notes:**  
 * More information on the recon_checker command can be found on the FreeSurfer QA TOOLS wiki [https://surfer.nmr.mgh.harvard.edu/fswiki/QATools](https://surfer.nmr.mgh.harvard.edu/fswiki/QATools)  

### Flag subjects based on whether they are an outlier (>2sd) in any of the following fields  

**Script:** /import/monstrum/ONM/scripts/structural/freesurfer/qa/flag_outliers.R  

**Requires:**  
   *  Arguments passed by /import/monstrum/ONM/scripts/structural/freesurfer/qa/QA.sh
     * subjects directory (SUBJECTS_DIR)  

**Steps:**  

1) Set standard deviation threshold for flagging data and create directory variables  

        sdthresh<-2  
            
        stats.dir<-file.path(subjects.dir)    
        aparc.dir<-file.path(stats.dir, 'aparc.stats')    
        aseg.dir<-file.path(stats.dir, 'aseg.stats')    
        area.dir<-file.path(stats.dir, 'aparc.stats/area')    
        curvature.dir<-file.path(stats.dir, 'aparc.stats/curvature')    

2)  Create variables for files  

        mean.file<-file.path(aparc.dir, 'bilateral.meanthickness.totalarea.csv')    
        cnr.file<-file.path(stats.dir, 'cnr/cnr_buckner.csv')    
        snr.file<-file.path(stats.dir, 'cnr/snr.txt')    
        aseg.volume.file<-file.path(aseg.dir, 'aseg.stats.volume.csv')    
        lh.thickness.file<-file.path(aparc.dir, 'lh.aparc.stats.thickness.csv')    
        rh.thickness.file<-file.path(aparc.dir, 'rh.aparc.stats.thickness.csv')    

3)  Read in mean, cnr, snr, and aseg data and merge into a file called full   

        ### READ MEAN DATA ###  
        ######################  
          
        #read in that mean file and calculate means for right and left hemisphere thickness and total area, then take out all roi specific columns   
        mean.data<-read.csv(mean.file, strip.white=TRUE)  
        mean.data$meanthickness<-rowMeans(mean.data[, c('rh.meanthickness', 'lh.meanthickness')])  
        mean.data$totalarea<-rowSums(mean.data[, c('rh.totalarea', 'lh.totalarea')])  
        mean.data<-mean.data[,!(grepl('lh', names(mean.data)) | grepl('rh', names(mean.data)))] 
          
        #read in the cnr data  
        cnr.data<-read.csv(cnr.file, strip.white=TRUE)  
          
        #merge the cnr data and mean data files together  
        full<-merge(mean.data, cnr.data, all=TRUE)  
          
        # the snr evaluation is not robust  
        # if it seems to have something wrong with it  
        # this will ignore it.  
        snr.data<-try(read.table(snr.file, strip.white=TRUE, header=FALSE, col.names=c('subject', 'snr')))   
        if(is.data.frame(snr.data)){  
	        snr.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(snr.data$subject), split="_")), 2, as.numeric)   
        	snr.data<-snr.data[,-1]  
        	full<-merge(full, snr.data, all=TRUE)  
        }  
                  
        #read in the aseg volume data and split the bblid and scanid into two separate columns, then name the column headers with the appropriate names  
        aseg.volume.data<-read.table(aseg.volume.file, strip.white=TRUE, header=TRUE)  
        aseg.volume.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(aseg.volume.data$Measure.volume), split="_")), 2, as.numeric)  
        aseg.volume.data<-aseg.volume.data[,c("bblid", "scanid", "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol")]  
                  
        #merge the full data created above (which is mean data and cnr data) with this aseg volume data  
        full<-merge(full, aseg.volume.data, all=TRUE)  

4) Read in thickness data and merge left and right thickness data into one file  
  
        ### READ IN THICKNESS DATA ###  
        ##############################  
          
        #read in that thickness file (for left and right) and split the bblid and scanid into two separate columns  
        thickness.data<-read.table(lh.thickness.file, header=TRUE, strip.white=TRUE)  
        rh.thickness.data<-read.table(rh.thickness.file, header=TRUE, strip.white=TRUE)  
        thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(thickness.data$lh.aparc.thickness), split="_")), 2, as.numeric)  
        rh.thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(rh.thickness.data$rh.aparc.thickness), split="_")), 2, as.numeric)  
        rh.thickness.data<-rh.thickness.data[,-1]  
        thickness.data<-thickness.data[,-1]  
          
        #merge the thickness data csv's into the full data and remove the right thickness data csv  
        thickness.data<-merge(thickness.data, rh.thickness.data, all=TRUE)  
        rm('rh.thickness.data')  

5)  Flag thickness data based on ROI outliers > 2SD of the sample 

        ### FLAG ROI OUTLIERS ###  
        #########################  
          
        #create variables for the left roi names from thickness data, and the right roi names from thickness data  
        lh.names<-grep('lh', names(thickness.data), value=TRUE)  
        rh.names<-sub('lh', 'rh', lh.names)  
          
        # count number of outlying regions for each subject based on the standard deviation threshold set above  
        thickness.data$noutliers.thickness.rois<-rowSums(abs(scale(thickness.data[,c(lh.names, rh.names)]))> sdthresh)  
        # number of outliers in laterality for each subject  
        thickness.data$noutliers.lat.thickness.rois<-rowSums(abs(scale(	(thickness.data[,lh.names] - thickness.data[,rh.names])/(thickness.data[,lh.names] + thickness.data[,rh.names])	))> sdthresh)  
        

6)  Merge thickness into full data  

        thickness.data<-thickness.data[,c('bblid', 'scanid', 'noutliers.thickness.rois', 'noutliers.lat.thickness.rois')]  
        full<-merge(full, thickness.data, all=TRUE)  


7) Get column names for flags that will be in the final file  

`flags<-names(full)[which(!names(full) %in% c('bblid', 'scanid'))]`  
`mean.flags<-c('meanthickness', 'totalarea', "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol")`  

8) Find if any of the mean flags are outliers based on the standard deviation threshold  

`full[,paste(mean.flags, 'outlier', sep="_")]<-as.numeric(abs(scale(full[,mean.flags]))>sdthresh)`  

9) Find if the cnr data is an outlier based on the standard deviation threshold, and do the same for snr  

`full$cnr_outlier<-as.numeric(scale(full$cnr)<(-sdthresh))`    
`if(is.data.frame(snr.data))`  
	`full$snr_outlier<-as.numeric(scale(full$snr)<(-sdthresh))`  

10) Count the number of outlier flags and check if this number is above the sd threshold for each subject  

        noutliers.flags<-grep('noutlier', names(full), value=T)    
                 
        #check if the number of outlier flags is above the standard deviation threshold for the data set    
        full[,paste(noutliers.flags, 'outlier', sep="_")]<-as.numeric(scale(full[,noutliers.flags])>sdthresh)    

11) Write out the flagged data file and print to the screen where the file was output (will append the subject count to the file name)  

`write.csv(full, file.path(stats.dir, paste('all.flags.n' , nrow(full),'.csv', sep='')), quote=FALSE, row.names=FALSE)`  
`cat('wrote file to', file.path(stats.dir, paste('all.flags.n' , nrow(full),'.csv', sep='')), '\n')`  


**Notes:**    
  * For the ROI based measures we compute number of roi outliers for each subject then compute outliers across subjects for number of ROIs flagged.  
  *  The measures that are flagged are based on comments here: http://saturn/wiki/index.php/QA    



