## PyCharm 
PyCharm is the chosen software within the MRC Epidemiology unit used for command line work. It is a free software which can be installed on Windows or Linux machines. For those not familiar with command line work, PyCharm simplifies the process. The following Steps need to be completed to run Wave Post Processing using PyCharm

## Required software 
In order to run the Wave Post Processing code in PyCharm the computer will need both Python and PyCharm (community - free edition) already installed. If they are not installed, please click the links below to install them. Make sure to install the correct version for your operating system. It is recommended to download Python 3.12. Future versions may be incompatible, although will be tested as they are released.

* [Python](https://www.python.org/downloads/).
* [PyCharm - Community Edition](https://www.jetbrains.com/pycharm/download/?section=windows).

## Prepare folder structure
Create the following folders in your study folder (if not already created when running Wave). Different names can be used but the following is suggested:
* _analysis: Python script should be saved in here once downloaded from GitHub.
* _data: Folder holds data that are being processed (Used when processing through Wave) 
* _feedback
* _logs: When running Wave Post Processing a verification checks and data QC with be outputted to this folder (optional if these part of the script is being run) 
* _releases: The release files will be outputted to this folder together with a data dictionary.
* _results: The results from processing through Wave should be saved here. Results from Wave Post Processing will be saved in here in subfolders, that are created when running script. 

![image](https://github.com/user-attachments/assets/d81b113a-d333-43ad-a587-89f917082262)

## Download Wave Post Processing Code
1. Navigate to Wave Post Processing main page on GitHub [here](https://github.com/CAS254/Wave_PostProcessing)
2. Click <img width="82" alt="image" src="https://github.com/user-attachments/assets/ad0d8075-fcdd-4fa4-ba1a-23b6d21187e7"> and then "Download ZIP". 
   - This should download the Wave Post Processing project to your downloads folder.
3. Move the zip folder to the _analysis folder inside the study folder. 
4. Unzip the folder leaving it called Wave-PostProcessing-master
   - Make sure when unzipping it does not leave a further "Wave_PostProcessing-master" folder as a sub folder (as the rest of the instructions are for just one level of subfolders). To ensure this click "Browse" Selecting a Destination for the extracted files and navigate to the "_analysis" folder.
5. When unzipped the .zip folder can be deleted. 

## Preparing PyCharm
The PyCharm environment need to be prepared before being able to run the scripts. To do this open one of the .py files in the _analysis folder (e.g., the config.py file) by right clicking on the file in the _analysis folder, choose "Open with" and then select "Open with PyCharm Community Edition". 

![image](https://github.com/user-attachments/assets/8f918375-f71a-4e43-b7c4-30685faabd75)

**Add Python Interpreter**
Before running the script for the first time a Python Interpreter needs to be added. Once the config.py file is open in Pycharm a message will appear at the top reading "Configure Python Interpreter", click this then select the python interpreter that is suggested (has python.exe in directory name).  

![image](https://github.com/user-attachments/assets/e1758d80-fd90-45a7-9bb1-ff4473782d70)

![image](https://github.com/user-attachments/assets/747caff2-2806-4741-b624-b03a7a8322db)

If the above message does not appear navigate to File > Settings > Project: config.py > Python Interpreter. Click "Add Interpreter" > "Add Local Interpreter". In the field "Base interpreter" navigate to where you python.exe is saved. Click "OK".  

![image](https://github.com/user-attachments/assets/3b2ba6d3-494f-40e0-979a-1a45c79a1c60)

![image](https://github.com/user-attachments/assets/95e18854-9f3f-449c-9714-9ff0381d7036)

**Installing Requirements**
Some Python packages must be installed to be able to run the script. 
1. Click "Terminal" at the bottom left hand corner of PyCharm. This will open/display the directory where the scripts are saved.
2. Write `pip install -r requirements.txt' and press "Enter". The requirements.txt contains all packages needed to run the script. In the terminal it should now display the process of downloading the packages. The installation of the packages is complete when the original line with the folder directory appears again with the ">" at the end. This should take a couple of minutes. 

![image](https://github.com/user-attachments/assets/a690b088-413f-44aa-85e1-3712cf1ef5bf)

![image](https://github.com/user-attachments/assets/9fca5dd4-a515-41a5-9af2-2da1d8e92cd9)

![image](https://github.com/user-attachments/assets/370510d1-6540-44d8-8db7-17562a79bf3b)

**At this point everything that needs installing has been installed and should not need to be run again for this project.**

## Editing the script
Project specific settings for post processing should be edited before executing the script. The only files in the project that will ever need editing is the Config.py and the Wave_PostProcessingOrchestra.py. Open the scripts in PyCharm to be able to edit them.  

* **Config file:** This file contains all study specific settings for post processing. The settings are commented to explain their use and variables that should be edited are clearly marked with "EDIT" whereas variables that do not need editing are marked with "DO NOT EDIT".
When entering the folder directories make sure to use "/" in between folder names rather than "\\", e.g., 'H:study_name/_analysis/Wave_PostProcessing-master'. Once all changes have been made save the file (Ctrl + s or File > Save All) and then close the config.py file. 

**The config.py file is now edited to the project specific settings and should not need editing again for this project unless you wish to change some of the settings throughout the study. The only variable that you may wish to edit after the first run is the "ONLY_NEW_FILES" variables if this was set to 'No' (Run all files) for the first run but for the second (and onwards) run you only wish to run new files, this can be edited to 'Yes'.**  

After editing the config.py file open the Wave_PostProcessingOrchestra_v1.2.py file.  

* **Wave_PostProcessingOrchestra file:** This file will run the separate parts of the Post Processing Code. In this file you need to edit which parts of the code you wish to run. In the section **SWITCHES** change the RUN_ variables to **'Yes'** if you wish to run this part and **'No'** if you do not wish to run this part. Some parts can run independently of the others and some requires other parts to have run. You can choose to run all parts at the same time. See [explanation of code](Explanation-of-code) for a description of the different parts of the script.   

![image](https://github.com/user-attachments/assets/cfb3ef8b-d42d-41d8-b086-d48f934ec3e7)

Once you have specified which parts to run save the script and it is now ready to run. 

## Run script
1. Open the Wave_PostProcessingOrchestra.py file in PyCharm (If not already open). 
2. To run the script click the 
![image](https://github.com/user-attachments/assets/15f6a26d-e15e-4d67-82cc-0ade22f03b05)
at the top of the page. This will run the script.  

![image](https://github.com/user-attachments/assets/9c345e51-5924-4a32-9c58-a298dc8caf3b)

   - Alternatively to run the script navigate to 'Run' and select "Run Wave_PostProcessingOrchestra_v1.2.py". 

![image](https://github.com/user-attachments/assets/99f699c4-132e-4a43-952f-2f3c481cd615)

3. Messages will display at the bottom of PyCharm showing the progress of running through the different parts of the file. 

![image](https://github.com/user-attachments/assets/5fa58d18-0292-4605-9eb9-f0374d6b8a7f)


