# Introduction
The Ethowatcher OS offers the capability to conduct [classical behavioral categorical transcriptions](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography), employing a predefined behavioral catalog. Furthermore, it facilitates the extraction of kinematic and morphological descriptors, such as tracking data, frame-by-frame measurements of **size**, **distance**, **angles**, and other pertinent attributes of the observed animals. Also, has analytical methods including [state of the art concordance analysis](https://github.com/EthoWatcher/ethowatcher/wiki/Realibility-tools) and [sequential analysis approaches](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual) that have been discussed in the existing body of knowledge but are not commonly implemented in other software of a similar nature.

Moreover, the structured data organization and open data format (XML, and tabular format with XLSX) within the Ethowatcher OS enable the application of artificial intelligence algorithms, enhancing the potential for advanced and data-driven insights. This distinctive feature sets Ethowatcher OS apart as a versatile and powerful tool for behavioral research and analysis. Its free to use, see below how to download and start using.


# You can donwload the last version FREE!!

[Click here to go to the page that provides instructions on how to install and download the software](https://github.com/EthoWatcher/ethowatcher/wiki/Install-EthoWatcher-OS). Every time you run the software you will need to accept the license, the [license are the GNU GPL-V3](https://github.com/EthoWatcher/ethowatcher/blob/master/LICENSE.md).

![image](https://user-images.githubusercontent.com/9295313/201515674-bf70b607-5aa9-4b1b-97b5-46cd2a0fae11.png)

# First steps.

To use the program you will need a user ( [go here to instructions to create a user](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#if-its-your-first-time-start-here-in-register-new-user-button)), this file will be use to mark every file you make. After creating a user you will need to register a new behavioral catalog ([go here to instructions to create a Behavioral catalog](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#if-its-your-first-time-start-here-in-register-new-user-button)). You will need to register yours experimental videos in EthoWatcher Os ([go here for more instruction of how to register a video](https://github.com/EthoWatcher/ethowatcher/wiki/Register-video-files-window)), because you will need to describe crucial information (e.g where you analise stars and end). 

## **A fantastic tip**:
You can register as many videos as you want, but be careful: register the video and save them to the same path in Windows. We recommend that you send your video files and EthoWatcher OS files to the "C:" path (e.x. C:\EthoWatcherOS). In this repository organize your different data in folder, example below. 
![image](https://user-images.githubusercontent.com/9295313/201521744-ec2f5c89-7642-4ecd-893d-6311002a08dc.png)


# Recommended path: the blinded path.

After registering the experimental videos, consider creating a list of videos that are related and blind to yourself. For more detailed information about the blinded path and video management tools, please refer to the [EthoWatcher Wiki](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#video-management-tools).



# Second step: the human classificator.

After registering the files of your behavioral experiment, including the [behavioral catalog](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-a-new-behavioral-catalog-button) and some [experimental videos](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-video-files), you can begin the Ethography process. For detailed information on classifying behavior in every selected video frame, refer to the [EthoWatcher Wiki](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography).

# Recommended path: the man who knows your difficulties can go further.

By utilizing our system, you can assess the reliability of your measurements. For more information, [read this paper]. Additionally, you can [freely download the module ](https://github.com/EthoWatcher/ethowatcher/wiki/Realibility-tools#reliability-tools) and [watch a tutorial video in Portuguese](https://youtu.be/fo-zYIRSzPg).

This program facilitates the inference of measurement reliability through two repetitive measurements of the same registered video. Importantly, it allows you to assess reliability without depending on arbitrary rules or subjective judgments of "good" or "bad."

The summary (image bellow) provides information on K (Cohen’s K), P (Prevalence), B (Bias), and the K-Kmax distance for the overall catalog and individual behavioral categories obtained by the Bootstrap algorithm. Investigate further [how to make this image of your studie](https://github.com/EthoWatcher/ethowatcher/wiki/Realibility-tools).

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/69ff18ea-e95e-4679-a177-3819fa945db3)


# Extracting kinematic and morphological behavioral transcription

# The unusuals analysis.

The tools of Kinematic and Morphological Transcription Analysis and of etography allow to perform analyzes that are important for the field of study that the program operates, but are rarely found. You can do this by:

- Time segmentation of behavioral report ([go to time segmentation report](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual#time-segmentation)). This module divides the Ethography report by a fixed period of time. For this report, the result of segmentation is given in frequency, latency and duration of each behavior for each time interval. 

- [Generate a transition matrix from behavioral recording](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual#time-segmentation)

- Segmentation of the ethography and tracking report by behavior([go to build a category-specific video file](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual#build-a-category-specific-video-file)). The behavioral targeting can partition the ethography and tracking report from a catalog category. At the end of segmentation this algorithm generates a video with the frames found in the analysis.

- Segmentation of the tracking report by area. The area-segmentation algorithm separates the tracking result into different areas of interest previously recorded in the preparation tools.

# How to start contributing.

This is an open-source project, you have access to the code in this repository. If you have any questions, want to make contributions such as drafting tutorials, propose ideas of improvements, or need to report a bug, you can do so by opening an issue on our [GitHub repository](https://github.com/EthoWatcher/ethowatcher/issues).

Feel free to engage with us and contribute to the improvement of EthoWatcher OS!

![image](https://user-images.githubusercontent.com/9295313/201516353-f71968b0-4bc7-404c-9a0d-e7b567ec41a1.png)







