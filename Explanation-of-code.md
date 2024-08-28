## Description of sections of Wave Post Processing code
When running the code you can turn the different parts of the code on/off and thereby only run parts of the code if you wish. 

**FILELIST_GENERATION:**
The filelist generation code creates a file list of all Wave output files that are saved in the _results folder. The file list is then used to know what files needs post processing. In the config file the variable ONLY_NEW_FILES indicates which files to include in the file list:
- ONLY_NEW_FILES = 'No' --> All files in the _results folder will be added to the file list and therefore post processed. 
- ONLY_NEW_FILES = 'Yes' --> Only files that have not already been post processed will be added to the file list and therefore post processed. 

The filelist generation code also creates sub folder within the existing folders (if these does not exist already). If any files have not calibrated when run through Wave the code will pick this up and create a file list of these files. This file list will be saved within a "Filelists" folder within the _results folder and the file will be named "No_Analysis_Files.txt". 


**GENERIC_EXH_POSTPROCESSING:**
The generic exhaustive post processing code executes some generic updates to the Wave output. It creates once file per participant and outputs it in the Individual_PartPro_files (time resolution folder) within the Summary_Files folder in the _results folder. This part of the script needs running before the collapsing part can be run.   


**COLLAPSE_RESULTS_TO_SUMMARY/COLLAPSE_RESULTS_TO_DAILY:**
These two codes takes the Individual_PartPro_files created in the GENERIC_EXH_POSTPROCESSING and collapses it to a summary level (1 line per participant) and daily level file (1 line per day per participant) respectively. It also created a trimmed hourly file. These files will be saved in the Individual_Summary_files (time resolution folder), Individual_Trimmed_files (time resolution folder) and the Individual_Daily_files (time resolution folder) within the Summary_Files folder in the _results folder.


