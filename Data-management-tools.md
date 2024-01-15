# Database managements tools

The Database Manegements tools has the interfaces to:
- [registering a new user](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#registration), that will be used in reports to indentificate the experimenter.
- [opening the software for registered users](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#load-registered-user-button), every time you start a new session you will need the identification.
- [registering a catalog of behavioral categories for transcription (ethography)](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-a-new-behavioral-catalog-button), used to mark behavior in the videos.
- [registering videos and preparing them for the categoric (ethographic) transcription](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-video-files), as well as for the extraction of morphologic and kinematic --variables from the animal’s image.
- [shuffle the video in a list](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#blinding-raters-to-video-files) to blind-to-condition the transcriptions.
- created a video with single behaviors, useful to analyse behaviour categories. If you need more analytical tool to improve your behavior catalog, [go to Reliability module](https://github.com/EthoWatcher/Reliability).


![image](https://user-images.githubusercontent.com/9295313/201174554-e1eb7853-c96d-4820-b5aa-72aa09b8a8ec.png)

# Registration

## If It's Your First Time, Start Here - Register New User Button

If this is your first time using EthoWatcher-OS, follow these steps:
1. Click on the **Register a new user** button inside the **Database Management Tools** tab.
2. Fill in the necessary information in the User Register. This information will appear in the final ethographic and tracking reports.
3. Click **save** and select a folder in your files containing your video files to save your new user [(see more how to create this folder)](https://github.com/EthoWatcher/ethowatcher/wiki#a-fantastic-tip). For more details, sees the image below, "REGISTER NEW USER."

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/a81dbabc-fb6d-4fc1-b524-a411af89ed40)


### Steps to register a new user


**User ID field**
Enter your username here

**Lab Info field**
Identify the user lab, sector or project/experiment here. These information will be used in the reports resulting from your analyses.
 
**Save Button**
Save the resulting file in the folder containing you video files. 

![image](https://user-images.githubusercontent.com/9295313/201176053-f60eb09a-a1d9-4df0-9230-f1982a6a6074.png)

## Load a registered user button

If you did the former step, load your Register by pressing this button. 

**Only Registered Users will be allowed to access the other EthoWatcher OS functionalities.** 


**_If you did the former step, load your Register by pressing this button._** 
**_Only Registered Users will be allowed to access your Registered Video Files_**

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/61aff291-9779-4b2e-8d34-080d843276ee)



## Register a new behavioral catalog button

If you intend to use your video to obtain categorical transcriptions (e.g., behavioral categories like feeding or locomotion) follow these steps:

1. Build and register your behavioral catalog by clicking the **Register a new behavioral catalog** button inside **Database Management Tools**.
2. Save this file in the folder containing your User Register and the Registered video files. For more details, see steps and refer to the image below titled "REGISTER A NEW BEHAVIORAL CATALOG."

**Steps for the REGISTRATION of a catalog of behavioral categories (for ethnographic transcriptions)​**
​

**Name**: Insert the name of a behavioral category here. This name will appear in the buttons used for behavioral transcriptions, as well as in the ethographic and tracking data reports.​

​
**Code**: Insert a shortcut for this behavioral category here.  ​
​**Caution: this shortcut must have ONLY ONE LETTER (a-z).**
​

**Description**: Insert a description or operational definition for the behavioral category here, in terms of its morphology kinematics, indicating the criteria to start and the recording of this category. ​
​

**Add to catalog**: Click this button to add this behavioral category, its code and its description to your catalog, Name and code will appear here.​

​
**Deleted select item**: Then insert the next category, repeat these steps. and so on. You can delete an item, by selecting it in this list and clicking here.​

​
**Save/Register catalog**: After entering all the desired categories, **SAVE this catalog in the folder containing you video files. **

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/30f4ecf7-48bf-4be6-94e2-0a9907b2c3c1)





## Register video files

Click on **Register video files** inside **Database Management Tools** tab. During this process, you will be asked to define several aspects of the ethography and tracking that will determine how EthoWatcher-OS processes your video file. Only registered video files will be processed by EthoW-OS. [Click here](https://github.com/EthoWatcher/ethowatcher/wiki/Register-video-files) to understand every parameter that you can set for the videos.

![image](https://user-images.githubusercontent.com/9295313/201178398-38932f4f-bf95-4a19-9e9f-0ef9a1d31aa7.png)


# VIDEO MANAGEMENT TOOLS

To blind the video files, you will need to perform two steps:

1. First, click on "Build a video file list to blinding" inside the **Database Management Tools** tab to register a video list with the archives related to the experiment.
2. Second, click on **"Blinding raters to video files"** inside the **Database Management Tools** tab to shuffle the video files and redact the file names.

![image](https://user-images.githubusercontent.com/9295313/201174834-5ec7fee7-3a3d-4e6a-95c1-55654e6e4115.png)


## Build a video file list to blind

Click on "Build a video file list to blinding" inside the **Database Management Tools** tab to prepare a list of registered video files (e.g., a completed experiment with all the test and control video files). This list is necessary for the "Blinding-to-condition" procedure.

![image](https://user-images.githubusercontent.com/9295313/201178686-e221830b-fe87-4c2b-b2ed-066f029aadb8.png)

Follow these steps:

1. First, click on "Open registered video" to load registered video files (more details [Click here](https://github.com/EthoWatcher/ethowatcher/wiki/Register-video-files).
2. Next, click on “Add video to list” to add videos to the list. Repeat this process until all desired videos are loaded.
3. Click on "Save" to save the current video list.

To blind video files, proceed to "Blinding" raters to video files".


## Blinding" raters to video files

Process the list produced above for blind-to-condition transcription, hiding the experimental condition from those who will perform the ethography (by changing the file names and hiding frames with file ID).
![image](https://user-images.githubusercontent.com/9295313/201179101-037d4e1e-01c0-47fe-996c-972d8be6ef8b.png)

1. Click on “Open list video” to load a list of experiment videos that will be blinded to observers. To create a list of experiment videos, refer to [‘Preparing a video file list for “blinding” procedures’](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#build-a-video-file-list-to-blind).
2. Click on “Set a destination folder for the “blinded” file list” to set a folder that will be the destination of the “blinded” video file.
3. In Step 3, line field, set a generic prefix for the “blinded” video file name.
4. Click on “Create a ‘blinded” file list” to start the process to write the videos and to save the current relation between blinded and original video files in a tabular report format.



