# Register video files window
This section provides a tutorial on registering video files for the animal behavior experiment. The video registration settings are essential for the tracking and ethography modules.


## Video file info

Tab used to load and check video information.

Steps to **Opening a video file for REGISTRATION​** (see image below)

**Step 1**  - Click on **Load video** to open a video file to register. **TIP: Maintain all the video files of an experiment or project grouped in a single folder, to facilitate its location.​**

​**Step 2**  - First frame is shown: press Play or navigate to check video progress. Check the information or metadata of the selected video file in these fields. If this metadata appears nonsensical, so…(*) **spooky moment alert 1**  ​

​**Step 3** – If you will use this video **only for ethographic transcriptions** using your registered  behavioral catalog, go to step 4. ​

​If you want **to use this video file with**: ​

**1) the tracking and morphologic/kinematic attribute extraction algorithms, and/or​**

**2) the procedures for blinding the observer to video ID** (both in the file name and for identifiers within the video frames (like claquettes of filmed ID), then **select the appropriated box here.​**

**​Step 4** - proceed to the CALIBRATION window, by clicking **Next step** 

![image1](https://github.com/EthoWatcher/ethowatcher/assets/9295313/43cef519-a455-42a9-8939-f170a9d1a2ee)



## Spooky
![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/b7959d5f-9b90-4725-89f4-50e21c0a5d18)

If you encounter issues opening the video file, it may be due to the codec used. Please try resolving this by downloading and installing the XVID codec from [www.xvid.org/download](www.xvid.org/download). After installation, attempt to open the file again.

If the issue persists, follow these steps:

1. Open your video file using the software [Virtual Dub](http://www.virtualdub.org/) by navigating to File > Open video file.
2. Go to Video > Compression and select the XVID MPEG 4 codec.
3. Proceed to File > Save as AVI, and save the video file with a different name.

Try opening this newly saved file with EthoWatcher and let me know if it resolves the issue. If the problem persists, please open an issue. We may have a custom Python tool available to help you set your video in the correct format.



# CALIBRATING a video for REGISTRATION 

Steps to **CALIBRATING a video for REGISTRATION** (see image below)

**Step 1 - Selecting frames to hide from the observer​**

Advance the video to a frame that leaves behind all scenes that might allow identification of the animal or its treatment (e.g., filmed ID boards or notes), and then press this button. When this file is now used for an ethography (a categorical transcription), these frames will be hidden from the observer.​

**Step 2 - Defining the extraction patterns of the animal to be tracked: ​**

Forward the video to a frame that does NOT contain the animal, and that only shows the sling of the arena. ​
And then click **Select background frame.**​

-**​Select the “false” background color, then**

-**Select a Subtraction threshold by dragging this dial​**

-**Select an Erosion level​**

**TIP:**  you can (and should) do these adjustments while playing the video, to better control for the consequences of a given combination of Subtraction threshold and Erosion level on the animal’s shape​.

**Step 3 and 4 - Defining the first and last frames to be shown to the observer and analyzed by the tracking algorithms**

-forward the video to a frame where you want to **START** the transcription and the tracking. And then click **Select the last frame for the analysis.​**
-forward the video to a frame where you would like to **END** the transcription and the tracking. ​

**Step 5 -** And then Click **Next step** to proceed to define the scale and following steps.

![imagem2](https://github.com/EthoWatcher/ethowatcher/assets/9295313/a178b77f-f2d0-48cf-8f72-a63013aa9740)



## Setting background color visualization

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/472b0596-3ad5-4143-bb9f-7eb29360c5cd)

## Controls for video exhibition

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/1031cf59-cb9a-41e2-9234-4361f62cbcf8)


# Setup scale

Steps to **Calibration Scale** (see image below)


**Step 1:** Drag and place the blue and red triangles at points in the image with a known distance, and enter this distance in the box (step 1). ​

Set this distance 


Save this scale

​
**Step 2:** Indicate in the checkbox if you:​

​1 - want to use some available noise reduction tools and​

​2 - want to draw special areas over the arena, for which you want to have exclusive tracking reports​


![image4](https://github.com/EthoWatcher/ethowatcher/assets/9295313/fe3794ac-3e5f-4999-903d-44915965a82c)



# Noise treatment I: The Mobile Virtual Camera


If the floor of the arena contains patches of color like that of the object of interest, EthoWatcher tracking algorithm can be confused and includes this patch in the tracking. So, it is advisable to keep the background as homogeneous, and as different from your subject as possible.​

**The Mobile Virtual Camera** tool can help in these situations, by excluding objects that are larger than the animal in a given frame (e.g., the sum of a rat + a white patch of light nearby).


Steps to Noise treatment (see image below)


**Step 1:** Select the Mobile Virtual Camera box and drag the triangles that will appear to points that define the maximum length of the animal.​

**Step 2:** Click on “Next”  and a **green** box will appear. Place the green square over the animal's image, and then “confirm”.

**Note: you can proceed with the registration of the file without using any of these noise treatments. **

![imagem5](https://github.com/EthoWatcher/ethowatcher/assets/9295313/110946f7-ca41-49b0-821e-320da8f6b19a)



## Note

The mobile virtual camera limits the image processing only to the area selected by the established rectangle. The position of the rectangle is adjusted according to the movement of the animal's centroid, so it is important to correctly position the rectangle on top of the animal.

## Warning!!!!


![image](https://user-images.githubusercontent.com/9295313/201537826-9b5eb3a7-5274-4030-a6ae-11ee9ca8221c.png)

# Noise treatment II: The intrinsic noise

An apparently immobile object in a video sequence can be perceived as exhibiting subtle movements by tracking algorithms. This phenomenon arises from a combination of footage artifacts and minor fluctuations in lighting, causing color variations in the animal's edge pixels. Consequently, this alters the object's centroid and accumulates as detected movement in the video. To address this motion artifact, the “Intrinsic noise” tool is available, utilizing a specified “noise” value as a threshold to distinguish it from “real” motion.

To estimate this threshold, we recommend the following steps:

- 1) Capture footage of the experimental setup, featuring an immobile object similar in size and shape to the animals under study (e.g., an anesthetized animal or a Styrofoam ball). Ensure that this footage uses the same camera and shares the duration and environmental conditions of the real experiments.

- 2) Utilize the tracking procedures to determine the mean and the confidence interval (or alternatively, the standard deviation) of the total distance traveled by the stationary object between two frames throughout the entire video. Input this value in the intrinsic noise field




![image](https://user-images.githubusercontent.com/9295313/201537937-3d57a210-6051-46ad-91f4-2d6a3fe6fb11.png)


### When you find this information

Any detected displacement that is equal to or less than the intrinsic noise will automatically be marked in the report, and each occurrence of this event will be flagged in a special column of the tracking report​

Ok, we also think this is a rather crude solution, and we're sure it can be improved a lot. And that's why this version of Ethowatcher is open source and is in a collaborative development environment. Let's collaborate and improve this!​

​
**Note: you can proceed with the registration of the file without using any of these noise treatments**

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/d1c7783b-e043-4407-b158-c4de3886d731)


# Setting the Areas of Interest

Steps to **Setting the Areas of Interest**​ (see image below)

**Step 1:** Select the shape of the area you want into the arena (For now only circles and rectangles), by checking the box ​

**Step 2:** Click on the **“Add area”** and edit the name of this area in the **“area name”** panel (just click on the name. The desired shape will appear in the right superior corner of the video image. ​

**Step 3:** Click over the shape and drag it to the center of the image. ​

**Step 4:** Adjust the shape by writing its desired dimensions (radius, height, width) in the boxes at the “size” panel.  Again, click and drag the shape to the desired position in the arena.​

**Repeat these steps to place the areas you want to be processed independently** 

Data for the total area will be reported anyway. ​

**​Select (in the Area Name box) and delete areas you would like to erase​**

After entering all the desired subareas into the arena, click **Next**

![imagem6](https://github.com/EthoWatcher/ethowatcher/assets/9295313/3e499bbe-22a3-4204-8e8c-8ca2d3df2566)




# Warning!!

**If the mobile camera algorithm has been selected, an undesired effect may occur if 1) the initial frame of the analysis is with the animal outside the mobile camera area and the selected area, causing the animal to never be located.**


# Identification

Indicate here some information on the experiment, session, etc., that will appear in the ethographic and tracking reports

After entering all the desired information , SAVE video register in the folder containing your video files. 
![image](https://user-images.githubusercontent.com/9295313/201538222-ce45f2ac-2373-4d54-88c0-a17bebc60caa.png)



