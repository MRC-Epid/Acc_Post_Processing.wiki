## Description of sections of Wave Post Processing code
When running the code you can turn the different parts of the code on/off and thereby only run parts of the code if you wish. 

### **FILELIST_GENERATION:**

The filelist generation code creates a file list of all Wave output files that are saved in the _results folder. The file list is then used to know what files needs post processing. In the config file the variable ONLY_NEW_FILES indicates which files to include in the file list:
- ONLY_NEW_FILES = 'No' --> All files in the _results folder will be added to the file list and therefore post processed. 
- ONLY_NEW_FILES = 'Yes' --> Only files that have not already been post processed will be added to the file list and therefore post processed. 

The filelist generation code also creates sub folder within the existing folders (if these does not exist already). If any files have not calibrated when run through Wave the code will pick this up and create a file list of these files. This file list will be saved within a "Filelists" folder within the _results folder and the file will be named "No_Analysis_Files.txt". 


### **GENERIC_EXH_POSTPROCESSING:**

The generic exhaustive post processing code executes some generic updates to the Wave output. It creates once file per participant and outputs it in the Individual_PartPro_files (time resolution folder) within the Summary_Files folder in the _results folder. This part of the script needs running before the collapsing part can be run.   


### **COLLAPSE_RESULTS_TO_SUMMARY/COLLAPSE_RESULTS_TO_DAILY:**

These 2 scripts takes the Individual_PartPro_files created in the GENERIC_EXH_POSTPROCESSING and collapses it to a summary level (1 line per participant) and daily level file (1 line per day per participant) respectively. It also created a trimmed hourly file. These files will be saved in the Individual_Summary_files (time resolution folder), Individual_Trimmed_files (time resolution folder) and the Individual_Daily_files (time resolution folder) within the Summary_Files folder in the _results folder. A data dictionary is also created and outputted in each of the folders. 


### **APPEND_SUMMARY_FILES/APPEND_DAILY_FILES/APPEND_HOURLY_FILES:**
These 3 scripts appends the summary, daily and hourly level files from each participant. The appended files will be outputted in the Summary_Files folder within the _results folder. 


### **VERIFICATION_CHECKS:**
This script runs some basic checks on the summary and hourly level data looking for any potential issues (e.g., duplicates of files, extreme outliers etc.). A verification log will be outputted in the _logs folder. The name of the log will hold the date that the code was run. The verification checks file does not need to be run to prepare the release files, but it can be useful to quality check the data.


### **PREPARE_SUMMARY_RELEASE/PREPARE_DAILY_RELEASE/PREPARE_HOURLY_RELEASE:**
These 3 scripts will prepare the summary/daily/hourly releases and output them in the _releases folder. A data dictionary for each of the files will also be outputted in this folder. 


### **DATA_QC:**
This script will run data data through some quality checks which will be outputted in the _logs folder. 


### **HOUSEKEEPING:**
This file can be used to specify files that should be removed from the release files e.g., where the data is queried and not needed in the final data release (e.g., duplicated discovered during processing). In the config file you can specify if you have housekeeping file that you want to run:
- RUN_HOUSEKEEPING = 'Yes' --> This will include the housekeeping script and e.g., drop any duplicates specified here. 
- RUN_HOUSEKEEPING = 'No' --> This will not include the housekeeping script. 

If you have any files you wish to remove from the release files add the id's in the list as the example below. 

![image](https://github.com/user-attachments/assets/04c83d72-cb8b-41b1-b7bd-844591309a7b)

