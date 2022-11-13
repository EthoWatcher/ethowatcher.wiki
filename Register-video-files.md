# Register video files window
In this section you will use to register the videos files from the animal behavior experiment. The video registration setting are usseful to tracking and etghography modules.


## Video file info

Tab used to load and check video infos.
![image](https://user-images.githubusercontent.com/9295313/201180027-1e77638f-e6a9-4ec1-9606-142f4dd780a7.png)

## Spooky
![image](https://user-images.githubusercontent.com/9295313/201180607-8bf6b506-5420-4886-9c20-2231eb16d5d6.png)

The codec used to open the video file may be the problem. Try downloading and installing the XVID codec  (www.xvid.org/download ) and then try to open again. If even then it don´t works, try the following:  1 – Open your video file in the software Virtualdub (http://www.virtualdub.org/), in the File>Open video file 2 – Go to Video> Compression, and select XVID Mpeg 4 codec 3 –Go to File > Save as AVI, save you video file with a different name. Try opening this new file with the EthoWatcher, and tell me if it is working (or not), ok? 

If even that didn't work open Issue, we may have a custom tool, in python, to set your video in a correct format. 


# CALIBRATING a video for REGISTRATION 

![image](https://user-images.githubusercontent.com/9295313/201181336-b92b8973-6314-417b-aecf-a7d925b70946.png)

## Setting background color visualization

![image](https://user-images.githubusercontent.com/9295313/201182282-fd690b71-e45b-4c3e-a212-f329f36dfad8.png)

## Controls for video exhibition
![image](https://user-images.githubusercontent.com/9295313/201184074-ae6f56b5-5c03-4442-9bde-bfb996944209.png)


### Step 1 - Load video button

Click here to open a video file to register. Maintain all the video files of an experiment or project grouped in a single folder, to facilitate its location .


### Step 2 - Video file name, video file path, height(px), width(px), frames per second (FPS) fields

Check the information or metadata of the selected video file in these fields.  

### Step 3 -IMPORTANT: Select modules for video file processing 

If you will use this video **only for ethographic transcriptions** using your registered  behavioral catalog, go to step 4. 
If you want to use this video file with 1) the tracking and morphologic/kinematic attribute extraction algorithms, and or the procedures for blinding the observer to video ID (both in the file name and for identifiers within the video frames (like claquettes of filmed ID), then select the appropriated box here.


### Step 4- Next Step button

Click here to procced to the CALIBRATION session.


## Calibration session

Calibrating a video file for REGISTRATION 

![](https://i.imgur.com/28dwarx_d.webp?maxwidth=760&fidelity=grand)


### Step 1  - Selecting frames to hide from the observer


### Step 2 - Defining the extraction patterns of the animal to be tracked

Defining the extraction patterns of the animal to be tracked:
- Subtraction threshold and 
- Erosion

### Step 3 and 4 
Defining the first and last frames to be shown to the observer and analyzed by the tracking algorithms 








