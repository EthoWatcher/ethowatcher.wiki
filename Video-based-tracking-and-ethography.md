Let's start the classification process.

Perform tracking (extraction of kinematic and morphological variables) and/or transcription of animal behavior from a recorded video ([more details in the “REGISTER VIDEOS FILES”](https://github.com/EthoWatcher/ethowatcher/wiki/Register-video-files)), with a developed behavioral catalog ([more details in “REGISTER A NEW BEHAVIORAL CATALOG”](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-a-new-behavioral-cat)).

To enter this process, go to: Ethography and tracking tools and click in : “Video-based tracking and ethography” button.


![IMAGEM7](https://github.com/EthoWatcher/ethowatcher/assets/9295313/862eba13-606a-4522-80d2-3f8445dcdd75)

# Configuring the Video-based tracking and ethography
![image](https://user-images.githubusercontent.com/9295313/201538522-c4b9f84d-7068-4b79-9101-77a75a5a793e.png)


## Step 1  - Open registered video

Open a registered video to start configuring the video-based tracking and ethography tools.

## Step 2 – Select the transcriptions to be performed from the selected video.

Click on the “Categorical transcription (Ethography)” button to perform only the ethography of the selected video; the “Tracking” button to perform the tracking of the animal in the scene, or click on the “Ethography and Tracking” button to perform both transcriptions.


## Step 3 – Behavioral catalog. 

Click the **“Open behavioral catalog”** button to load the behavioral catalog.

**Note:** This option will only appear if you have clicked on Ethography or “Ethography and Tracking” in step 2.

## Step 4 – Behavioral record syntax. 

Select the syntax used in ethography by checking the box:
1. Auto-exclusive events: Only one behavior from the catalog can be recorded at a time.
2. Overlapping/Nested events: More than one behavioral category can be recorded per frame.

**Note:** The time segmentation, behavior segmentation, and reliability analysis modules work with the auto-exclusive syntax. This option will only appear if you have clicked on Ethography or “Ethography and Tracking” in step 2.

## Status tracking image

Wait for the tracking module to extract the kinematic and morphological variables from all images, reaching 100%.

**Note:** This option will only appear if you have clicked on the “Tracking” or “Ethography and Tracking” button in step 2.

## Step 5 - Press play to start

Click the **“Press play to start”** button to begin transcription.


# Ethography tab

Click the button with the category name to begin marking frames with it. The button with the category name in orange is the one currently marking frames, while those in green are available for selection. Click **“Delete the last entry”** to delete the last marked category if needed. Go to the **“Area of interest”** section if you wish to change the drawn area of interest in the image. To control the descriptors drawn on the image, navigate to the **“Tracking”** tab. At the end of ethography, go to the **“Select an ethnographic report file”** tab to save the results of ethography.

![image](https://user-images.githubusercontent.com/9295313/201539300-8e19b6eb-dd73-4e8f-9493-87b90c5e09df.png)

**Note:** The shortcuts recorded in building the catalog can be used to switch between categories during ethography.

# The Tracking Tab

## Areas of interest

Select the **area of interest** that will be drawn on the image during ethography. The kinematic and morphological variables extracted from the selected area will also be drawn (see the **Tracking tab** to select the descriptors to be drawn) if tracking has been performed. At the end of the tracking inspection, go to **“Select an ethnographic report file”** to save the results of tracking.


## Drawing the descriptors

Check the following options:

- **“Center of mass”**: Draws the animal's centroid on the X and Y axes (px), represented by a green point.
- **“Length and width of the animal”**: Draws the longest and shortest lines that describe the animal (mm), represented by a yellow line.
- **“Rectangle with superimpose the object”**: Draws the area of the animal (mm²), represented by a purple rectangle.
- **“Angle of main object”**: Draws the angle of the animal in relation to the X axis (degrees), represented by a blue line.

![image](https://user-images.githubusercontent.com/9295313/201539471-c07aafe6-6ce8-415a-bc36-ef872a135b5e.png)


# Select an ethographic report file

## Ethography report

In this area, you can control the information that will be written in the ethography report. Check the box **“Save the result also as the totals for each XX seconds”** to segment the ethography report into segments of XX seconds, where XX is the desired and specified number of seconds in this field. Check the box **“Sequential analysis”** to add the transition matrix of the registered ethography behaviors to the report. Click the **“Plot the graph”** button to draw the graph of this matrix. Finally, click on **“Save ethography report”** to save the ethography report to a folder on your computer.

**Note:** If you wish to perform time segmentation and sequential analysis of ethography after recording, go to the **“Sequential analysis”** or **“Time segmentation”** interface in the **“Data analysis tools”** tab.



## Tracking report

Click the **“Save tracking report”** button to save the tracking report, or the **“Save tracking images”** button to save the tracking images on your computer. A report or image will be produced for each demarcated area of interest.

**Note:** It is also possible to use the tracking and ethography reports to produce a video containing the segmentation of one or more behaviors. For more information, go to **“Build a category-specific video file”** in the **“Database management tools”** tab.



