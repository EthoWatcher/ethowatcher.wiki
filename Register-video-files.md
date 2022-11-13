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



# Setup scale

![image](https://user-images.githubusercontent.com/9295313/201535736-91dcc010-85bb-4cb4-a74c-a1fb40d3eec5.png)


# Noise treatment I: The Mobile Virutal Camera

![image](https://user-images.githubusercontent.com/9295313/201537728-a91784a5-a109-44e4-b36e-49009b1d9af8.png)

## Note

The mobile virtual camera limits the image processing only to the area selected by the established rectangle, the position of the rectangle is adjusted according to the movement of the animal's centroid, so it is important to correctly position the rectangle on top of the animal.

## Warning!!!!


![image](https://user-images.githubusercontent.com/9295313/201537826-9b5eb3a7-5274-4030-a6ae-11ee9ca8221c.png)

# Noise treatment II: The intrinsic noise

An apparently immobile object in a video sequence can be perceived as exhibiting subtle movements by tracking algorithms. This is due to a sum of footage artifacts, tiny fluctuations in lighting, etc., which cause color fluctuations in the animal's edge pixels. This ends up changing the object's centroid, and it adds up to be detected as movement along the video. This motion artifact can be alleviated by the "Intrinsic noise" tool, which will use a certain "noise" value as a threshold to distinguish it from "real" motion. 


To estimate this threshold, we suggest:

- 1) film the experimental setup, containing an immobile object and similar in size and shape to the animals that will be studied (an anesthetized animal, a Styrofoam ball). This footage must use the same camera and be of the same duration and environmental conditions of the real experiments. 

- 2) Using the tracking procedures of the, determine the mean and the confidence interval (or else the standard deviation) of the total distance traveled by the object (which was stationary) between two frames during the entire movie. 
Sum the confidence interval (or the standard deviation) to the average of the displacements per frame.


![image](https://user-images.githubusercontent.com/9295313/201537937-3d57a210-6051-46ad-91f4-2d6a3fe6fb11.png)


### When you find this information

![image](https://user-images.githubusercontent.com/9295313/201538004-4f0eb430-8286-4763-9394-7421738f81ae.png)

# Setting the Areas of Interest

![image](https://user-images.githubusercontent.com/9295313/201538106-6bad5a9c-baf1-4d50-8e7a-623c0dfcdef1.png)


## Warning!!

If the mobile camera algorithm has been selected, an undesired effect may occur if 1) the initial frame of the analysis is with the animal outside the mobile camera area and the selected area, causing the animal to never be located.


# Identification

Indicate here some information on the experiment, session, etc., that will appear in the ethographic and tracking reports

After entering all the desired information , SAVE video register in the folder containing you video files. 
![image](https://user-images.githubusercontent.com/9295313/201538222-ce45f2ac-2373-4d54-88c0-a17bebc60caa.png)



