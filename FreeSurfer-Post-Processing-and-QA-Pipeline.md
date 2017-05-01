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

# Prepare the necessary ROIs (and all freesurfer ROIs) for 7T registration using freesurfer output  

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

**Wrapper Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Requires:**  
 * subject list in the form of a text file (slist) (list of bblid/datexscanid)  
Example:  
    bblid/datexscanid    

 * Full path to directory for output csv's to be output to  
    `export output_dir=/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3`  

 * FreeSurfer specific environment variables to be set (QA_TOOLS, FREESURFER_HOME)  
    `export SUBJECTS_DIR=/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53`    
    `export QA_TOOLS=/data/joy/BBL/applications/QAtools_v1.1/`    
    `export FREESURFER_HOME=/share/apps/freesurfer/5.3.0/`    
    `export PATH=$FREESURFER_HOME/bin/:$PATH` 

 * GO1 specific file paths so can calculate SD cut-offs based on GO1 and manual GO1 QA, and the SD threshold you wish to flag outliers based on
    `sdthresh=2`  
    `go1_list=/data/joy/BBL/projects/pncReproc2015/antsCT/n1601_bblid_scanid_dateid.csv`    
    `t1_qa=/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/t1/n1601_t1QaData.csv`  

The code is broken down into seven main sections:
 * Create subcortical volume segmentation csv - aseg stats
 * Create mean QA data charts (thickness and surface area charts)
 * Create parcellation csv's - aparc stats
 * Create CNR and SNR csv's 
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

# Output:

The csv that contains the final QA is: /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv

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
* failed_freesurfer  

If there is a 1 in any of the aforementioned flag columns for a subject, the subject should be excluded based on automatic QA. 

All output from the QA pipeline:  
 * Aseg stats 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats/aseg.stats.volume.csv
 * Mean thickness and total area  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv
 * Left hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.thickness.csv
 * Right hemisphere thickness 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.thickness.csv
 * Left hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.volume.csv
 * Right hemisphere volume 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.volume.csv  
 * Left hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/lh.aparc.stats.area.csv
 * Right hemisphere area 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/rh.aparc.stats.area.csv
 * Euler number data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv
 * CNR data
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv
 * CNR csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt
 * Left hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt
 * Right hemisphere Euler number csv (subject specific)
  * /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt  
 * Overall data (mean thickness, cnr, snr, total area, cortical and subcortical volume, and outliers) 
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv
 * Correlation matrix of cnr and euler numbers  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_correlation_table.csv  
 * Correlation matrix of cnr/euler numbers and auto qa
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_autoqa_correlation_table.csv  
 * Plots of cnr and euler number distributions  
  * /data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_distribution_plots.pdf  
 * CNR and euler number flags csv  
  * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2496.csv  
 * SNR csv 
   * /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/snr.txt

### Create subcortical volume segmentation csv - aseg stats  

**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**  

1) Checks to make sure that the aseg.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats)  

    if [ ! -e "$output_dir/aseg.stats" ]; then  
	mkdir -p $output_dir/aseg.stats
    fi  


2) It then runs asegstats2table which takes each subject's subcortical stats file created by recon-all and outputs the data into a table in which each row is a subject and each column is a segmentation volume (in mm3). If a subject is missing their aseg file then that subject is skipped (using the --skip argument to asegstats2table).  

    `asegstats2table --subjectsfile=$slist -t $output_dir/aseg.stats/aseg.stats.volume.csv -m volume --skip`  
 
3) The output table is /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aseg.stats/aseg.stats.volume.csv  

###Create mean QA data charts (thickness and surface area charts)
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/aparc.stats.meanthickness.totalarea.sh  

**Requires:**  
  * Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subject list (slist)
     * subject bblid specific directory (SUBJECTS_DIR)  
     * full path of directory where csv should be output (output_dir)  

**Steps:**  

1) Sets variables based on those passed by wrapper script

    export OUTPUT_DIR=$2    
    export SUBJECTS_DIR=$3  
    slist=$1  

2) Checks to make sure that the aparc.stats csv does not exist, and if it doesn't then make the appropriate directory (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats)  

    if [ ! -e $OUTPUT_DIR/aparc.stats ]; then  
	  mkdir $OUTPUT_DIR/aparc.stats   
    fi  

3) Creates and outputs headers to the aggregate file /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv  

    `echo bblid,scanid,rh.meanthickness,rh.totalarea,lh.meanthickness,lh.totalarea > $OUTPUT_DIR/aparc.stats/bilateral.meanthickness.totalarea.csv`  

4) Loops through subjects and pulls bblid and scanid from slist    

     for i in $(cat $slist); do  
         bblid=$(echo $i | cut -d"/" -f1)  
         scanid=$(echo $i | cut -d"/" -f2)  
  
5) Checks for the subject's right and left aparc.stats files  

6) If those files don't exist it prints "no rh/lh.aparc.stats file for bblid/datexscanid"   

7) If the files do exist, it greps for "MeanThickness" and "SurfArea" in each subject's aparc stats file created by recon-all  

   (Steps 5-7)  

    ### RH MEAN THICKNESS AND TOTAL AREA ###
    ########################################
         subdir=$SUBJECTS_DIR/$i  
         if [ ! -e "$subdir/stats/rh.aparc.stats" ]; then  
            echo "no rh.aparc.stats file for" $i  
            rmt="NA"  
            rta="NA"  
          else  
             string=`grep MeanThickness,  $subdir/stats/rh.aparc.stats`   
             rmt=`echo $string | cut -d "," -f 4`  
             string=`grep SurfArea,  $subdir/stats/rh.aparc.stats`   
             rta=`echo $string | cut -d "," -f 4`  
          fi  
		
    ### LH MEAN THICKNESS AND TOTAL AREA ###  
    ######################################## 
         if [ ! -e "$subdir/stats/lh.aparc.stats" ]; then  
             echo "no lh.aparc.stats file for" $i  
             lmt="NA"  
             lta="NA"  
         else  
             string=`grep MeanThickness,  $subdir/stats/lh.aparc.stats`   
             lmt=`echo $string | cut -d "," -f 4`  
             string=`grep SurfArea,  $subdir/stats/lh.aparc.stats`   
             lta=`echo $string | cut -d "," -f 4`  
          fi  

8) It outputs this data into the table /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/bilateral.meanthickness.totalarea.csv  

    `echo $bblid,$scanid,$rmt,$rta,$lmt,$lta >> $OUTPUT_DIR/aparc.stats/bilateral.meanthickness.totalarea.csv`

###Create parcellation csv's - aparc stats 
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**   

1) Run aparcstats2table on each hemisphere/measure combination (left and right hemispheres for volume, thickness, and area). Subject's without aparc stats files are skipped using the --skip flag  

2) Outputs this parcelation data into 6 tables in /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/aparc.stats/ with the naming convention of [hemi lh/rh].aparc.stats.[measurement volume/thickness/area].csv  

   (Steps 1-2)  

    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.thickness.csv -m thickness --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.thickness.csv -m thickness --skip    
    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.volume.csv -m volume --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.volume.csv -m volume --skip    
    aparcstats2table --hemi lh --subjectsfile=$slist -t $output_dir/aparc.stats/lh.aparc.stats.area.csv --skip    
    aparcstats2table --hemi rh --subjectsfile=$slist -t $output_dir/aparc.stats/rh.aparc.stats.area.csv --skip  

###Create CNR and Euler Numbers csv's
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_number_calculation.sh  

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subject list (slist) (/data/joy/BBL/studies/pnc/subjectData/go1_go2_go3_freesurfer53_qa_run_list.txt)
     * subject bblid specific directory (SUBJECTS_DIR)
     * full path to directory where files should be output (output_dir)
     * subject specific surf directory (surf)
     * subject specific mri directory (mri)
     * FreeSurfer specific environments be set (FREESURFER_HOME and QA_TOOLS)  

**Steps:**  

1) Sets variables based on those passed by wrapper script  

    export SUBJECTS_DIR=$2 
    export OUTPUT_DIR=$3
    slist=$1  
    outdir=$OUTPUT_DIR/cnr 
    file=$outdir/cnr_buckner.csv  
    euler_file=$outdir/euler_number.csv  

2) Creates and outputs headers to the aggregate files /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv and /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv  

    echo "bblid,scanid,total,graycsflh,graycsfrh,graywhitelh,graywhiterh" > $file    
    echo "bblid,scanid,left_euler,right_euler" > $euler_file  
 
3) Loops through subjects and pulls bblid and scanid from slist and creates variables for the surf and mri directories  

    for i in $(cat $slist);do  
      bblid=$(echo $i | cut -d"/" -f1)  
      scanid=$(echo $i | cut -d"/" -f2)  
      echo "working on subject" $i  
      surf=`ls -d $SUBJECTS_DIR/$i/surf`    
      mri=`ls -d $SUBJECTS_DIR/$i/mri`   

4) Runs mri_cnr on the orig.mgz file to calculate cnr and outputs all measures into their subject specific CNR file (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_cnr.txt)  
  
    `mri_cnr $surf $mri/orig.mgz > $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  

5) Create variables for total cnr, gray/csf for left and right hemispheres and gray/white for left and right hemispheres    

    #create variables for total cnr, gray/csf for left and right hemispheres and gray/white for left and right hemispheres (total and cnr variables are grepping the information from the subject specific file, the 			variables then need to be cut in order to get just the number)     

     total=`grep "total CNR" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  
     total2=`echo $total |cut -f 4 -d " "`  
     cnr=`grep "gray/white CNR" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_cnr.txt"`  
     graycsflh=`echo $cnr | cut -d "," -f 2 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graycsfrh=`echo $cnr | cut -d "," -f 3 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graywhitelh=`echo $cnr | cut -d "," -f 1 | cut -d "=" -f 2 | cut -d " " -f 2`  
     graywhiterh=`echo $cnr | cut -d "," -f 2 | cut -d "=" -f 3 | cut -d " " -f 2`    

6) Outputs CNR data into an appended table (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/cnr_buckner.csv)   

    `echo $bblid,$scanid,$total2,$graycsflh,$graycsfrh,$graywhitelh,$graywhiterh >> $file`  

7) Runs mris_euler on the lh.orig.nofix and rh.orig.nofix files to calculate euler numbers for left and right hemispheres and outputs all measures into their subject specific euler files (/data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_lh_euler.txt and /data/joy/BBL/studies/pnc/processedData/structural/freesurfer53/[bblid]/[datexscanid]/[bblid]_[datexscanid]_rh_euler.txt)  
 
    script -c "mris_euler_number $surf/lh.orig.nofix" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_lh_euler.txt"  
    script -c "mris_euler_number $surf/rh.orig.nofix" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_rh_euler.txt"  

8) Creates variables for left and right euler numbers by grepping from the lh/rh_euler.txt files  
 
    left=`grep ">" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_lh_euler.txt" | cut -d ">" -f 1 | cut -d "=" -f 4 | cut -d " " -f 2`  
    right=`grep ">" $SUBJECTS_DIR/$i/stats/$bblid"_"$scanid"_rh_euler.txt" | cut -d ">" -f 1 | cut -d "=" -f 4 | cut -d " " -f 2`

9) Outputs Euler number data into an appended table (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/euler_number.csv)  

    `echo  $bblid,$scanid,$left,$right >> $euler_file`  

**Notes:**  
  * mris_euler must be run with script -c preceeding it so that the output can be put into a file  
  * The methods for this script were obtained from Chalavi, et al, BMC medical Imaging, 2012. doi:10.1186/1471-2342-12-27. [http://www.biomedcentral.com/1471-2342/12/27](http://www.biomedcentral.com/1471-2342/12/27)  

###Flag subjects based on whether they are an outlier (>2sd) in any of the following fields
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/flag_outliers_go1_apply.R  

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * subjects directory (subjects.dir)  

**Steps:**  

1) Create directory variables  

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

    mean.data<-read.csv(mean.file, strip.white=TRUE)
    mean.data$meanthickness<-rowMeans(mean.data[, c('rh.meanthickness', 'lh.meanthickness')])
    mean.data$totalarea<-rowSums(mean.data[, c('rh.totalarea', 'lh.totalarea')])
    mean.data<-mean.data[,!(grepl('lh', names(mean.data)) | grepl('rh', names(mean.data)))]
    cnr.data<-read.csv(cnr.file, strip.white=TRUE, header=FALSE)
    full<-mean.data
    full$cnr<- cnr.data$V3[match(full$scanid,cnr.data$V2)]
    snr.data<-try(read.table(snr.file, strip.white=TRUE, header=FALSE, col.names=c('subject', 'snr')))
    if(is.data.frame(snr.data)){
         snr.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(snr.data$subject), split="/")), 2, as.character)
         snr.data<-snr.data[,-1]
        full$snr<- snr.data$snr[match(full$scanid,snr.data$scanid)]
     }
    aseg.volume.data<-read.table(aseg.volume.file, strip.white=TRUE, header=TRUE)
    aseg.volume.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(aseg.volume.data$Measure.volume), split="/")), 2, as.character)
    aseg.volume.data<-aseg.volume.data[,c("bblid", "scanid", "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol")]
    full$SubCortGrayVol<- aseg.volume.data$SubCortGrayVol[match(full$scanid,aseg.volume.data$scanid)]
    full$CortexVol<- aseg.volume.data$CortexVol[match(full$scanid,aseg.volume.data$scanid)]
    full$CorticalWhiteMatterVol<- aseg.volume.data$CorticalWhiteMatterVol[match(full$scanid,aseg.volume.data$scanid)]  

4) Read in thickness data and merge left and right thickness data into one file  
  
    thickness.data<-read.table(lh.thickness.file, header=TRUE, strip.white=TRUE)
    rh.thickness.data<-read.table(rh.thickness.file, header=TRUE, strip.white=TRUE)
    thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind, strsplit(as.character(thickness.data$lh.aparc.thickness), split="/")), 2, as.character)
    rh.thickness.data[,c('bblid', 'scanid')]<-apply(do.call(rbind,strsplit(as.character(rh.thickness.data$rh.aparc.thickness), split="/")), 2, as.character)
    rh.thickness.data<-rh.thickness.data[,-1]
    thickness.data<-thickness.data[,-1]
    thickness.data<-merge(thickness.data, rh.thickness.data, all=TRUE,by=c("scanid","bblid"))
    rm('rh.thickness.data')  

5)  Flag thickness data based on ROI outliers > 2SD of GO1 data (excluding manual rating of 0) 

    lh.names<-grep('lh', names(thickness.data), value=TRUE)  
    rh.names<-sub('lh', 'rh', lh.names)  
    
    #subset data to only those in list and then also exclude any one that failed manual qa from that list  
    subset.data<-thickness.data[thickness.data$scanid %in% calc_subset_list$datexscanid,]  
    subset.data$scanid_short<- calc_subset_list$scanid[match(subset.data$scanid,calc_subset_list$datexscanid)]  
    subset.data$average_manual_qa<- manual_t1_qa$averageManualRating[match(subset.data$scanid_short,manual_t1_qa$scanid)]  
    
    subset.data<- subset.data[! subset.data$average_manual_qa=="0",]  
    
    tmp_lh<-data.frame(matrix(NA, nrow=(nrow(thickness.data)),ncol=length(lh.names)+1))  
    tmp_lh[1]<- thickness.data$scanid  
    colnames(tmp_lh)[1]<-"scanid"  
    colnames(tmp_lh)[2:ncol(tmp_lh)]<- lh.names  
    
    tmp_rh<-data.frame(matrix(NA, nrow=(nrow(thickness.data)),ncol=length(rh.names)+1))  
    tmp_rh[1]<- thickness.data$scanid  
    colnames(tmp_rh)[1]<-"scanid"  
    colnames(tmp_rh)[2:ncol(tmp_rh)]<- rh.names  
    
    #then calculate the 2SD cut off for each lh.name and rh.name and calculate if each subject in the full dataset is a SD outlier based on the threshold you set (sdthresh) calculated only one GO1 and non-0 manual QA subjects  
    
    for (i in lh.names){  
    
    sd_thresh<-(sdthresh*(sd(subset.data[,i])))  
    
    sd_above_value<- mean(subset.data[,i])+sd_thresh  
    sd_below_value<- mean(subset.data[,i])-sd_thresh  
    
    tmp_lh[i]<- "0"  
    tmp_lh[i][thickness.data[i]>sd_above_value]<- "1"  
    tmp_lh[i][thickness.data[i]<sd_below_value]<- "1"  
    
    }  
    for (i in rh.names){  
    
    sd_thresh<-(sdthresh*(sd(subset.data[,i])))  
    
    sd_above_value<- mean(subset.data[,i])+sd_thresh  
    sd_below_value<- mean(subset.data[,i])-sd_thresh  
    
    tmp_rh[i]<- "0"  
    tmp_rh[i][thickness.data[i]>sd_above_value]<- "1"  
    tmp_rh[i][thickness.data[i]<sd_below_value]<- "1"  
    }  
    
    tmp<- cbind(tmp_lh,tmp_rh[2:ncol(tmp_rh)])  
    tmp2<-data.frame(sapply(tmp[2:ncol(tmp)], function(x) as.numeric(as.character(x))))  
    tmp2<- cbind(tmp[1],tmp2)  
    
    ###get number of thickness ROIs (sum of 1's just calculated for each subject)  
    # count number of outlying regions for each subject  
    thickness.data$noutliers.thickness.rois<-rowSums(tmp2[2:ncol(tmp2)])  
    

6)  Flag thickness data based on laterality > SD of GO1 data (excluding manual rating of 0)

    ####number of outliers in laterality for each subject  
    tmp_laterality<-data.frame(matrix(NA, nrow=(nrow(thickness.data)),ncol=length(lh.names)+1))  
    tmp_laterality[1]<- thickness.data$scanid  
    colnames(tmp_laterality)[1]<-"scanid"  
    colnames(tmp_laterality)[2:ncol(tmp_laterality)]<- lh.names  

    for (i in lh.names){  
    r_name<- paste("rh",substring(i,4,10000),sep="_")   
    sd_above_value<-(mean((subset.data[,i] - subset.data[,r_name])/(subset.data[,i] + subset.data[,r_name]))+(sdthresh*(sd((subset.data[,i] - subset.data[,r_name])/(subset.data[,i] + subset.data[,r_name])))))  
    sd_below_value<-(mean((subset.data[,i] - subset.data[,r_name])/(subset.data[,i] + subset.data[,r_name]))-(sdthresh*(sd((subset.data[,i] - subset.data[,r_name])/(subset.data[,i] + subset.data[,r_name])))))  

    tmp_laterality[i]<- "0"  
    tmp_laterality[i][(thickness.data[,i] - thickness.data[,r_name])/(thickness.data[,i] + thickness.data[,r_name])>sd_above_value]<- "1"  
    tmp_laterality[i][(thickness.data[,i] - thickness.data[,r_name])/(thickness.data[,i] + thickness.data[,r_name])<sd_below_value]<- "1"  
    }  

    thickness.data$noutliers.lat.thickness.rois<-rowSums(tmp_laterality[2:ncol(tmp_laterality)])  
  

7)  Flag mean data (mean thickness, total surface area, Cortical volume, Subcortical gray matter, Cortical White matter) based on > 2 SD of GO1 data (excluding manual rating of 0)

    #subset data to only those in list and then also exclude any one that failed manual qa from that list  
    subset.data.mean<-full[full$scanid %in% calc_subset_list$datexscanid,]  
    subset.data.mean$scanid_short<- calc_subset_list$scanid[match(subset.data.mean$scanid,calc_subset_list$datexscanid)]  
    subset.data.mean$average_manual_qa<-     manual_t1_qa$averageManualRating[match(subset.data.mean$scanid_short,manual_t1_qa$scanid)]  

    subset.data.mean<- subset.data.mean[! subset.data.mean$average_manual_qa=="0",]  

    mean_names<- c('meanthickness', 'totalarea', "SubCortGrayVol", "CortexVol", "CorticalWhiteMatterVol", "cnr","snr")  

    tmp_mean<-data.frame(matrix(NA, nrow=(nrow(full)),ncol=length(mean_names)+1))  
    tmp_mean[1]<- full$scanid  
    colnames(tmp_mean)[1]<-"scanid"  
    colnames(tmp_mean)[2:ncol(tmp_mean)]<- mean_names  

    #then calculate the 2SD cut off for each mean and calculate if each subject in the full dataset is a SD outlier based on the threshold you set (sdthresh) calculated only one GO1 and non-0 manual QA subjects  

    for (i in mean_names){  
  
      sd_thresh<-(sdthresh*(sd(subset.data.mean[,i])))  
  
      sd_above_value<- mean(subset.data.mean[,i])+sd_thresh  
      sd_below_value<- mean(subset.data.mean[,i])-sd_thresh  
  
      tmp_mean[i]<- "0"  
      tmp_mean[i][full[i]>sd_above_value]<- "1"  
      tmp_mean[i][full[i]<sd_below_value]<- "1"  
  
    }  
    colnames(tmp_mean)[2:ncol(tmp_mean)]<- c(paste(mean_names, 'outlier', sep="_"))  

8)  Merge the thickness outliers into the full data file  

      thickness.data<-thickness.data[,c('bblid', 'scanid', 'noutliers.thickness.rois', 'noutliers.lat.thickness.rois')]  
      full$noutliers.thickness.rois<- thickness.data$noutliers.thickness.rois[match(full$scanid,thickness.data$scanid)]  
      full$noutliers.lat.thickness.rois<- thickness.data$noutliers.lat.thickness.rois[match(full$scanid,thickness.data$scanid)]  
      full$meanthickness_outlier<- tmp_mean$meanthickness_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$totalarea_outlier<- tmp_mean$totalarea_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$SubCortGrayVol_outlier<- tmp_mean$SubCortGrayVol_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$CortexVol_outlier<- tmp_mean$CortexVol_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$CorticalWhiteMatterVol_outlier<- tmp_mean$CorticalWhiteMatterVol_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$cnr_outlier<- tmp_mean$cnr_outlier[match(full$scanid,tmp_mean$scanid)]  
      full$snr_outlier<- tmp_mean$snr_outlier[match(full$scanid,tmp_mean$scanid)]  

9)  Get flags  

    `flags<-names(full)[which(!names(full) %in% c('bblid', 'scanid'))]`  

10)  Write the outlier file to /data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv

      noutliers.flags<-grep('noutlier', names(full), value=T)  
      full[,paste(noutliers.flags, 'outlier', sep="_")]<-as.numeric(scale(full[,noutliers.flags])>sdthresh)  
      write.csv(full, file.path(stats.dir, paste('all.flags.go1.based.n' , nrow(full),'.csv', sep='')), quote=FALSE, row.names=FALSE)  
      cat('wrote file to', file.path(stats.dir, paste('all.flags.go1.based.n' , nrow(full),'.csv', sep='')), '\n')  

**Notes:**  
  * For the ROI based measures we compute number of roi outliers for each subject then compute outliers across subjects for number of ROIs flagged.
  *  The measures that are flagged are based on comments here: http://saturn/wiki/index.php/QA  

###Flag  (gray/csf flag, gray/white flag, euler number flag, number outliers rois thickness flag, total outliers)
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/cnr_euler_qa.R

**Requires:**  
   *  Arguments passed by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh
     * full path to directory where csv's should be output (output_dir)  
   * Demographic data from the GO1 data release (/data/joy/BBL/studies/pnc/subjectData/n1601_go1_datarel_073015.csv)  
   * Automatic QA data from FreeSurfer QA pipeline (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv)

**Steps:**  

1) Sets variables based on those passed by wrapper script and read in cnr and euler number csv's  

    output.dir<-commandArgs(TRUE)[1]  
    cnr_data<- read.csv("output.dir/cnr/cnr_buckner.csv")  
    euler_data<- read.csv("output.dir/cnr/euler_number.csv")  

2) Merge the files together into one data file and exclude the subjects that failed freesurfer processing (in this sample 4 subjects failed due to very poor scan quality and high motion)  

    data<- cnr_data  
    data$left_euler<- euler_data$left_euler[match(data$scanid,euler_data$scanid)]  
    data$right_euler<- euler_data$right_euler[match(data$scanid,euler_data$scanid)]  

    exclude_list<- c("20100910x3805","20101030x4047","20110716x5387","20110506x4981")  
    data<- data[which(! data$scanid %in% exclude_list),]  

3) Create a data frame with r values of the correlations of cnr and euler numbers and output correlation matrix to table (/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_correlation_table.csv)

    cor_cnr_euler_table<- data.frame("measure"=c("gray/csf lh","gray/csf rh", "gray/white lh","gray/white rh","left_euler","right_euler"),"gray_csf_lh"=c(cor(data$graycsflh,data$graycsflh),cor(data$graycsflh,data$graycsfrh),cor(data$graycsflh,data$graywhitelh),cor(data$graycsflh,data$graywhiterh),cor(data$graycsflh,data$left_euler),cor(data$graycsflh,data$right_euler)),"gray_csf_rh"=c(cor(data$graycsfrh,data$graycsflh),cor(data$graycsfrh,data$graycsfrh),cor(data$graycsfrh,data$graywhitelh),cor(data$graycsfrh,data$graywhiterh),cor(data$graycsfrh,data$left_euler),cor(data$graycsfrh,data$right_euler)),"gray_white_lh"=c(cor(data$graywhitelh,data$graycsflh),cor(data$graywhitelh,data$graycsfrh),cor(data$graywhitelh,data$graywhitelh),cor(data$graywhitelh,data$graywhiterh),cor(data$graywhitelh,data$left_euler),cor(data$graywhitelh,data$right_euler)),"gray_white_rh"=c(cor(data$graywhiterh,data$graycsflh),cor(data$graywhiterh,data$graycsfrh),cor(data$graywhiterh,data$graywhitelh),cor(data$graywhiterh,data$graywhiterh),cor(data$graywhiterh,data$left_euler),cor(data$graywhiterh,data$right_euler)),"left_euler"=c(cor(data$left_euler,data$graycsflh),cor(data$left_euler,data$graycsfrh),cor(data$left_euler,data$graywhitelh),cor(data$left_euler,data$graywhiterh),cor(data$left_euler,data$left_euler),cor(data$left_euler,data$right_euler)),"right_euler"=c(cor(data$right_euler,data$graycsflh),cor(data$right_euler,data$graycsfrh),cor(data$right_euler,data$graywhitelh),cor(data$right_euler,data$graywhiterh),cor(data$right_euler,data$left_euler),cor(data$right_euler,data$right_euler)))  

    #write table out
    write.csv(cor_cnr_euler_table,"/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_correlation_table.csv")  

4) Read in auto qa from FreeSurfer QA script output (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv, created by /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/flag_outliers.R) and exclude those subjects that failed FreeSurfer processing

    #read in auto qa csv  
    auto_qa<- read.csv("/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/all.flags.go1.based.n2496.csv")  

    #subset auto qa to exclude those that failed freesurfer  
    auto_qa<- auto_qa[which(! auto_qa$scanid %in% exclude_list),]  

5) Create a data frame with r values of the correlations of cnr and euler numbers and output correlation matrix to table (/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_autoqa_correlation_table.csv)  

    cor_autoqa_table<- data.frame("measure"=c("gray/csf lh","gray/csf rh", "gray/white lh","gray/white rh","left_euler","right_euler"),"meanthickness_outlier"=c(cor(auto_qa$meanthickness_outlier,data$graycsflh),cor(auto_qa$meanthickness_outlier,data$graycsfrh),cor(auto_qa$meanthickness_outlier,data$graywhitelh),cor(auto_qa$meanthickness_outlier,data$graywhiterh),cor(auto_qa$meanthickness_outlier,data$left_euler),cor(auto_qa$meanthickness_outlier,data$right_euler)),"totalarea_outlier"=c(cor(auto_qa$totalarea_outlier,data$graycsflh),cor(auto_qa$totalarea_outlier,data$graycsfrh),cor(auto_qa$totalarea_outlier,data$graywhitelh),cor(auto_qa$totalarea_outlier,data$graywhiterh),cor(auto_qa$totalarea_outlier,data$left_euler),cor(auto_qa$totalarea_outlier,data$right_euler)),"cnr_outlier"=c(cor(auto_qa$cnr_outlier,data$graycsflh),cor(auto_qa$cnr_outlier,data$graycsfrh),cor(auto_qa$cnr_outlier,data$graywhitelh),cor(auto_qa$cnr_outlier,data$graywhiterh),cor(auto_qa$cnr_outlier,data$left_euler),cor(auto_qa$cnr_outlier,data$right_euler)),"snr_outlier"=c(cor(auto_qa$snr_outlier,data$graycsflh),cor(auto_qa$snr_outlier,data$graycsfrh),cor(auto_qa$snr_outlier,data$graywhitelh),cor(auto_qa$snr_outlier,data$graywhiterh),cor(auto_qa$snr_outlier,data$left_euler),cor(auto_qa$snr_outlier,data$right_euler)),"noutliers.thickness.rois_outlier"=c(cor(auto_qa$noutliers.thickness.rois_outlier,data$graycsflh),cor(auto_qa$noutliers.thickness.rois_outlier,data$graycsfrh),cor(auto_qa$noutliers.thickness.rois_outlier,data$graywhitelh),cor(auto_qa$noutliers.thickness.rois_outlier,data$graywhiterh),cor(auto_qa$noutliers.thickness.rois_outlier,data$left_euler),cor(auto_qa$noutliers.thickness.rois_outlier,data$right_euler)),"noutliers.lat.thickness.rois_outlier"=c(cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$graycsflh),cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$graycsfrh),cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$graywhitelh),cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$graywhiterh),cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$left_euler),cor(auto_qa$noutliers.lat.thickness.rois_outlier,data$right_euler)))  

    #write out table
    write.csv(cor_autoqa_table,"/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_autoqa_correlation_table.csv")  

6) Read in demographics data from GO1 data release and merge with cnr/euler data then subset the data to only be GO1 (since GO1 data release only has GO1 data)  

    #read in demographic data  
    demos<- read.csv("/data/joy/BBL/studies/pnc/subjectData/n1601_go1_datarel_073015.csv")  

    #change scanid so can match demographics to data  
    data2<- data  
    data2$scanid<- as.character(data2$scanid)  
    data2$scanid<- substring(data2$scanid,10,nchar(data2$scanid))  

    #merge dxpmr4 and age into cnr and euler data  
    data2$age<- demos$ageAtGo1Scan[match(data2$scanid,demos$scanid)]  
    data2$dxpmr4<- demos$goassessDxpmr4[match(data2$scanid,demos$scanid)]  

    #subset data to only go1 data (only have go1 dx)  
    data2<- data2[! is.na(data2$dxpmr4),]  

7) Create and output frequency plots with counts of each cnr/euler number value and scatterplots of each cnr/euler number measure against GO1 age, colored by diagnosis with mean (blue), mean - 2 SD (yellow), mean - 2.5 SD (orange), and mean - 3 SD (red) lines  

    #write graphs to a pdf  
    pdf("/data/joy/BBL/studies/pnc/subjectData/freesurfer/go1_go2_go3_fs53_cnr_euler_distribution_plots.pdf")  

    #loop through columns in data and plot histogram and scatterplot for each measure  
    for (i in 3:ncol(data)){  
  
      #get range and dynamically create binwidth for histogram (cnr and euler numbers have very different value ranges)  
      bw<- (max(data[,i])-min(data[,i]))/10  

    #histogram  
    g<- ggplot(data, aes(x=data[,i])) +  
      geom_histogram(binwidth=bw,colour="black", fill="white") +  
      ggtitle(colnames(data)[i]) +  
        xlab(colnames(data)[i])  
  
      print(g)  

    #scatterplot  
      h<- ggplot(data2, aes(x=age, y=data2[,i], color=dxpmr4)) +  
        geom_point(shape=1) +  
        ggtitle(paste("GO1",colnames(data2)[i],sep=" ")) +  
        ylab(colnames(data2)[i]) +  
        xlab("Age") +  
        geom_hline(aes(yintercept=mean(data2[,i])), colour="blue", linetype="dashed") +  
        geom_hline(aes(yintercept=mean(data2[,i])-2*sd(data2[,i])), colour="yellow", linetype="dashed") +  
        geom_hline(aes(yintercept=mean(data2[,i])-2.5*sd(data2[,i])), colour="orange", linetype="dashed") +  
        geom_hline(aes(yintercept=mean(data2[,i])-3*sd(data2[,i])), colour="red", linetype="dashed")   
    
      print(h)  
  
     }  

    dev.off()  


8)  create a data frame with mean values for gray/csf cnr, gray/white cnr, and euler numbers across hemispheres 

    #create a dataframe which will get the flags based on euler and cnr calculations  
    flags<- data  

    #get mean values for gray/csf cnr, gray/white cnr and euler numbers (average across hemispheres)  
    flags$mean_euler<-(flags$left_euler+flags$right_euler)/2  
    flags$mean_graycsf_cnr<- (flags$graycsflh+flags$graycsfrh)/2  
    flags$mean_graywhite_cnr<- (flags$graywhitelh+flags$graywhiterh)/2  

    #subset data frame to only IDs and averages  
    flags<- flags[,c(1,2,10:12)]  

9) create variables to be used as cutoff values for cnr and euler number flagging qa (mean - 2 SD)  

    #create variables that get the standard deviation for cnr and euler number averages
    graycsf_cutoff<- mean(flags$mean_graycsf_cnr-(2*sd(flags$mean_graycsf_cnr)))  
    graywhite_cutoff<- mean(flags$mean_graywhite_cnr-(2*sd(flags$mean_graywhite_cnr)))  
    euler_cutoff<- mean(flags$mean_euler-(2*sd(flags$mean_euler)))  

10) flag subjects for each measure based on mean - 2 SD cutoff (binary flagged [1=yes, 0=no] column)

    #create a binary flag column (1=yes, 0=no) for average cnr and euler numbers (<2 SD =1, >2 SD=0)  
    flags$graycsf_flag<- NA  
    flags$graywhite_flag<- NA  
    flags$euler_flag<- NA  

    for (i in 1:nrow(flags)){  
      if (flags$mean_graycsf_cnr[i]<=graycsf_cutoff){  
    flags$graycsf_flag[i]<- 1  
    } else if (flags$mean_graycsf_cnr[i]>graycsf_cutoff){  
    flags$graycsf_flag[i]<- 0   
    }  
    if (flags$mean_graywhite_cnr[i]<=graywhite_cutoff){  
      flags$graywhite_flag[i]<- 1  
    } else if (flags$mean_graywhite_cnr[i]>graywhite_cutoff){  
      flags$graywhite_flag[i]<- 0   
    }  
    if (flags$mean_euler[i]<=euler_cutoff){  
      flags$euler_flag[i]<- 1  
    } else if (flags$mean_euler[i]>euler_cutoff){  
      flags$euler_flag[i]<- 0   
    }  

    } # for (i in 1:nrow(flags)){  

11) Merge in auto qa number of outliers roi thickness flags  

`flags$noutliers.thickness.rois_outlier<- auto_qa$noutliers.thickness.rois_outlier[match(flags$scanid,auto_qa$scanid)]`  

12) create a total outliers column in the data (which sums the number of flags across measures for each subject) and a binary flagged column which gets a 1 for a subject if there is at least 1 flagged measure for that subject and a 0 if there were no outliers in any measure for that subject  

    #subset data frame to only IDs and flags  
    flags<- flags[,c(1,2,6:9)]  

    #create a total outliers column which gets the number of total outliers and a column which gets a binary flag 1=yes, 0=no  
    flags$total_outliers<- NA  
    x<- cbind(flags$graycsf_flag,flags$graywhite_flag,flags$euler_flag,flags$noutliers.thickness.rois_outlier)  
    flags$total_outliers<- apply(x,1,sum)  
    flags$flagged<- flags$total_outliers  
    flags$flagged[flags$flagged>0]<- 1  

13) write out flagged csv (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2496.csv)  

`write.csv(flags,"/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr_euler_flags_n2496.csv")`    

14) creates tables with number of subjects flagged based on the cnr/euler number qa flags by diagnosis and by age to check the biases of the qa flagging procedure towards age or diagnosis  

    data2$flagged<- flags$flagged[match(data2$bblid,flags$bblid)]  

    table(data2$flagged,data2$dxpmr4)  
    table(data2$flagged,data2$age)  
    mean(data2$age[data2$flagged==1])  


###Create SNR csv  
**Script:** /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/freesurfer/QA.sh  

**Steps:**  

1)  loop through subjects (slist) and run QA_TOOLS recon checker, not checking aseg data, output order of files, or logfile status for outliers or errors and without taking snapshots and output this information into a temporary file  

    for i in $(cat $slist); do  
    $QA_TOOLS/recon_checker -s $i -nocheck-aseg -nocheck-status -nocheck-outputFOF -no-snaps  
    done > temp.txt  

2) grep for subject id (bblid/datexscanid) and output into temp2.txt  

    grep "wm-anat-snr results" temp.txt | cut -d"(" -f2 | cut -d")" -f1 >temp2.txt  

3)  loop through each bblid in temp.txt, and pull the snr value from temp.txt and output to temp3.txt 
    
    for i in $(cat -n temp.txt | grep "wm-anat-snr results" | cut -f1); do  
    echo $(sed -n "$(echo $i +2 | bc)p" temp.txt | cut -f1)  
    done > temp3.txt 

4)  append each subject's snr data into the snr.txt file (/data/joy/BBL/projects/pncReproc2015/freesurfer/stats5_3/cnr/snr.txt)  

`paste temp2.txt temp3.txt > $output_dir/cnr/snr.txt`  

5)  remove temporary files  

`rm -f temp*.txt`  

**Notes:**  
 * More information on the recon_checker command can be found on the FreeSurfer QA TOOLS wiki [https://surfer.nmr.mgh.harvard.edu/fswiki/QATools](https://surfer.nmr.mgh.harvard.edu/fswiki/QATools)



