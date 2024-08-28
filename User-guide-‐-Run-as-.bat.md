## Required software 
In order to run the Wave Post Processing code as a .bat file you need Python already installed. If not already installed, please click the link below to install it. Make sure to install the correct version for your operating system. It is recommended to download Python 3.12. Future versions may be incompatible, although will be tested as they are released.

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