# Register video files window
This section provides a tutorial on registering video files for the animal behavior experiment. The video registration settings are essential for the tracking and ethography modules.


## Video file info

Tab used to load and check video infos.

**Opening a video file for REGISTRATION​**

**Step 1**  - Click here to open a video file to register. **TIP: Maintain all the video files of an experiment or project grouped in a single folder, to facilitate its location.​**

​**Step 2**  - First frame is shown : press Play or navigate to check video progress. Check the information or metadata of the selected video file in these fields. If these metadata appears nonsensical so…(*) **spooky moment alert 1)**  ​

​**Step 3** – If you will use this video **only for ethographic transcriptions** using your registered  behavioral catalog, go to step 4. ​

​If you want **to use this video file with** ​

**1) the tracking and morphologic/kinematic attribute extraction algorithms, and or​**

**2) the procedures for blinding the observer to video ID** (both in the file name and for identifiers within the video frames (like claquettes of filmed ID), then **select the appropriated box here.​**

**​Step 4** - procced to the CALIBRATION window, by clicking here 


![image](https://user-images.githubusercontent.com/9295313/201180027-1e77638f-e6a9-4ec1-9606-142f4dd780a7.png)

## Spooky
![image](https://user-images.githubusercontent.com/9295313/201180607-8bf6b506-5420-4886-9c20-2231eb16d5d6.png)


If you encounter issues opening the video file, it may be due to the codec used. Please try resolving this by downloading and installing the XVID codec from [www.xvid.org/download](www.xvid.org/download). After installation, attempt to open the file again.

If the issue persists, follow these steps:

1. Open your video file using the software [VirtualDub](http://www.virtualdub.org/) by navigating to File > Open video file.
2. Go to Video > Compression and select the XVID Mpeg 4 codec.
3. Proceed to File > Save as AVI, and save the video file with a different name.

Try opening this newly saved file with EthoWatcher and let me know if it resolves the issue. If the problem persists, please open an issue. We may have a custom Python tool available to help you set your video in the correct format.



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

An apparently immobile object in a video sequence can be perceived as exhibiting subtle movements by tracking algorithms. This phenomenon arises from a combination of footage artifacts and minor fluctuations in lighting, causing color variations in the animal's edge pixels. Consequently, this alters the object's centroid and accumulates as detected movement in the video. To address this motion artifact, the "Intrinsic noise" tool is available, utilizing a specified "noise" value as a threshold to distinguish it from "real" motion.

To estimate this threshold, we recommend the following steps:

- 1) Capture footage of the experimental setup, featuring an immobile object similar in size and shape to the animals under study (e.g., an anesthetized animal or a Styrofoam ball). Ensure that this footage uses the same camera and shares the duration and environmental conditions of the real experiments.

- 2) Utilize the tracking procedures to determine the mean and the confidence interval (or alternatively, the standard deviation) of the total distance traveled by the stationary object between two frames throughout the entire video. Input this value in the intrinsic noise field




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



