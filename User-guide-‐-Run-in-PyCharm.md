## PyCharm 
PyCharm is the chosen software within the MRC Epidemiology unit used for command line work. It is a free software which can be installed on Windows or Linux machines. For those not familiar with command line work, PyCharm simplifies the process. The following Steps need to be completed to run Wave Post Processing using PyCharm

## Required software 
In order to run the Wave Post Processing code in PyCharm the computer will need both Python and PyCharm (community - free edition) already installed. If they are not installed, please click the links below to install them. Make sure to install the correct version for your operating system. It is recommended to download Python 3.12. Future versions may be incompatible, although will be tested as they are released.

* [Python](https://www.python.org/downloads/).
* [PyCharm - Community Edition](https://www.jetbrains.com/pycharm/download/?section=windows).

## Download Wave Post Processing Code
1. Navigate to Wave Post Processing main page on GitHub [here](https://github.com/CAS254/Wave_PostProcessing)
2. Click <img width="82" alt="image" src="https://github.com/user-attachments/assets/ad0d8075-fcdd-4fa4-ba1a-23b6d21187e7"> and then "Download ZIP". 
   - This should download the Wave Post Processing project to your downloads folder.
3. Move the zip folder to the study folder that needs post processing. 
4. Unzip the folder leaving it called ???

## Editing the code

Project specific settings for post processing should be edited before executing the script. The only files in the project that will ever need editing is the Config.py and the Wave_PostProcessingOrchestra.py. Open the files in PyCharm to edit them. 

* **Config file:** This file contains all study specific settings for post processing. The settings are commented to explain their use and variables that should be edited are clearly marked with "EDIT" whereas variables that does not need editing are marked with "DO NOT EDIT".
 
* **Wave_PostProcessingOrchestra file:** This file will run the separate parts of the Post Processing Code. In this file you need to edit which parts of the code you want to run. In the section **SWITCHES** change the RUN_ variables to **'Yes'** if you wish to run this part and **'No'** if you do not wish to run this part. Some parts can run independently of the others and some requires other parts to have run, you can also choose to run all parts at the same time. See ??? for a description of the different parts of the script.   





