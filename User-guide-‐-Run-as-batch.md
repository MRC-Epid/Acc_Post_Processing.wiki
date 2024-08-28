## Required software 
In order to run the Wave Post Processing code as a batch file you need Python already installed. If not already installed, please click the link below to install it. Make sure to install the correct version for your operating system. It is recommended to download Python 3.12. Future versions may be incompatible, although will be tested as they are released.

* [Python](https://www.python.org/downloads/).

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

## Preparing batch file
A batch file is a text file that contains a list of commands for your computer to run automatically. The file has the extension .bat. By double clicking the batch file your computer will run the python scripts without having to interact with a python interpreter (e.g., PyCharm). 

Before being able to execute the script through the batch file it needs editing to work you the project specific code. Follow the instructions below to edit it:
1. Open the "Wave_PostProcessing.bat" file in the _analysis folder in a notepad. (Right click file >  Edit with Notepad (++), any version of notepad is fine).

![image](https://github.com/user-attachments/assets/904a72be-3d03-467f-86b9-33cc96ccb51f)

2. Within the first "" add the folder directory for where python (python.exe) is saved). 
   - To find the directory for python:
> > > 2.1 Open Command Prompt: On Windows, click on the Start menu, type "cmd" or "Command Prompt" into the search bar, and press Enter or click on the "Command Prompt"

![image](https://github.com/user-attachments/assets/a71c2722-dd2b-4ce2-97dd-a8b34480e46f)

> > > 2.2 In Command Prompt type 'where python' and press Enter. This will give you the folder location for your python installation.

![image](https://github.com/user-attachments/assets/c0f8a00c-a9dd-49e9-bcec-a3bd0862a832)

> > > 2.3 Copy the directory from here into the "" in the batch file.

3. Within the second "" add folder path to the Wave_PostProcessingOrchestra_v1.2.py file. 

4. Save the text file (Ctrl + s or File > Save)

## Installing Requirements
Some Python packages must be installed to be able to run the script. The required packages are specified in the requirements.txt file in the analysis folder. Follow the steps below to install the packages.
1. Open Command Prompt (see above on how to do this)
2. Navigate to the folder where the requirements file is saved:
  - First navigate to the drive where the project folder is saved. Do this by typing the drive and then enter; 

![image](https://github.com/user-attachments/assets/be533838-fe4b-482e-8e7e-c0ea28391dfb)

  - Navigate to the analysis folder by typing 'cd folder_path\Wave_PostProcessing-master' and then enter. 

![image](https://github.com/user-attachments/assets/9f371f06-df44-4c93-8ec8-3946817d82bd)

  - It should not display the correct folder path. 

3. Use the following command to install the packages in the requirements.txt file: 'pip install -r requirements.txt'

![image](https://github.com/user-attachments/assets/e153a888-7e9d-45e8-8a6b-7ffa1f75c783)

4. The command prompt should now run through all the necessary packages. 



2. Write `pip install -r requirements.txt' and press "Enter". The requirements.txt contains all packages needed to run the script. In the terminal it should now display the process of downloading the packages. The installation of the packages is complete when the original line with the folder directory appears again with the ">" at the end. This should take a couple of minutes. 

![image](https://github.com/user-attachments/assets/a690b088-413f-44aa-85e1-3712cf1ef5bf)

![image](https://github.com/user-attachments/assets/9fca5dd4-a515-41a5-9af2-2da1d8e92cd9)

![image](https://github.com/user-attachments/assets/370510d1-6540-44d8-8db7-17562a79bf3b)

**At this point everything that needs installing has been installed and should not need to be run again for this project.**



