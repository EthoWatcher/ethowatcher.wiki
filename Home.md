# Introduction
The Ethowatcher OS allow the classical behavioral analysis also to extract kinematic and morphological descriptors (ie. tracking). The way the program organizes the data resulting from the study makes it possible to perform a series of analyzes that are already discussed in the state of the art but are not found in practice by other programs of the same genre (eg, concordance analysis, sequential analysis). In addition, the organization of the data will allow the use of artificial intelligence algorithms.

# You can donwload free the last version!!

[Click here to go to the page the give instruction on how to install and download the software](https://github.com/EthoWatcher/ethowatcher/wiki/Install-EthoWatcher-OS). Every time you run the software you will need to accept the license, the [license are the GNU GPL-V3](https://github.com/EthoWatcher/ethowatcher/blob/master/LICENSE.md).

![image](https://user-images.githubusercontent.com/9295313/201515674-bf70b607-5aa9-4b1b-97b5-46cd2a0fae11.png)


## How to start contribute.
As open source you can acess the code in this repository, any question, contributions (redation of pages, or fixes in the software) or funded a bug report to us opening a issue [report to us opening a issue](https://github.com/EthoWatcher/ethowatcher/issues).

![image](https://user-images.githubusercontent.com/9295313/201516353-f71968b0-4bc7-404c-9a0d-e7b567ec41a1.png)




# First step with the program.
To use the program you will need a user ( [go here to instructions to create a user](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#if-its-your-first-time-start-here-in-register-new-user-button)), this file will be use to mark every file you make. After creating a user you will need to register a new behavioral catalog ([go here to instructions to create a Behavioral catalog](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#if-its-your-first-time-start-here-in-register-new-user-button)). You will need to register yours experimental videos in EthoWatcher Os ([go here for more instruction of how to register a video](https://github.com/EthoWatcher/ethowatcher/wiki/Register-video-files-window)), because you will need to describe crucial information (e.x.g where you analise stars and end). You can register as many video as you want, but carrefull one time you register the video you will always need they to be in the same path in Windows. We recomend that you send your video files and EthoWatcher OS files to the C: root (Ex c://EthoWatcherOS//).

# Recommended path: the blinded path.

After register the experimental videos, you can create a list of videos that are related and blind to yourself they (go here for more information about the blinded path).

# Second step: the human classificator.

After register the files of your behavioral experiment (behavioral catalog, some experimental video) you can start the Ethography (for more information go to the [lets classificate behavioral in everey selected video frames!!](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography).


# Recommended path: the man who knows your difficulties can go further.

Using our system you can measure the reliability of your measuring (here you can find a paper about that, here you can free donwload this module, here you can see a video explain the module). More than just Hypotese test with randon parameters and withouy gain of knowlodge, you can try to find where are the reliability of you measured (without any rule of tumb or pre judge "god" or "bad" they are).

To do that in a easy way, grab one video and re-do the classification. If you want go in the blind man path, you can use the modules that blind your rvideo files again and took one of the video produced and classificate. Aftwards, you unblind and grab the repeated Ethography measure.









# Tools developed
The Ethowatcher OS modules were divided into the preparation tools for behavioral transcription, kinematic and morphological behavioral transcription (TCCM) and categorical behavioral transcription (TCC) and Transcript Analysis tools

# The preparation tools

The preparation tools allow you to record important information on animal behavior analysis. This group of tools has the module of:
- Video registration, which allows to register the variables essential for normal and blind categorical analysis, calibrate the algorithm for tracking and extraction of kinematic and morphological variables and noise reduction algorithms. The files resulting from the operations of this module are: - video files.
- Registration of catalog, which allows to register a catalog of animal behavior. This module also allows you to relate to each category a button on the keyboard to facilitate categorical analysis. The resulting files of this module are called: behavioral catalog
- Shuffle, which allows you to shuffle video files so that both the experimenter and the person who performed the shuffle do not know the content of the video. The video registrations that went through this module we call blind videos.

# kinematic, morphological and categorical transcription tools

The kinematic, morphological and categorical transcription tools (etography) allow:
- Carry out the behavioral categorical transcription (TCC) of the videos. This is the process of categorizing the video frames into one of the categories of the behavioral catalog developed a priori. In the literature that the program acts this process is called etography. To facilitate TCC the program has a number of controllers related to the video advance (e.g., modification of playback speed, changes of frames at constant intervals). In order to adapt the result of the transcription to the user of the program, we call it: etography.
- Perform kinematic and morphological behavioral transcription (TCCM) of the video recorded. In the literature this process is called "Tracking", in Portuguese tracking. However, the program accomplishes more than just determining to each frame the position of the largest object on the scene. It also extracts morphological characteristics: area of ​​the animal, angle of the animal in relation to the frame, size of the animal and width of the animal. As kinematic characteristics: variation of animal's area, variation of angle, variation of size and variation of width. Kinematic and morphological transcription is performed using parallel processing algorithms. The results are also shown graphically at the time of behavioral transcription. For suitability with the literature the result of image processing we refer to for tracking.

# Kinematic and Morphological Transcription Analysis

The tools of Kinematic and Morphological Transcription Analysis and of etography allow to perform analyzes that are important for the field of study that the program operates, but are rarely found. You can do this by:
- Time segmentation of the tracking and spelling report. This module divides the TCC report and the TCCM report by a fixed period of time. For the CBT report, the result of segmentation is given in frequency, latency and duration of each behavior for each time interval. For the TCCM report, the report segments frames that are within the time range.
- Segmentation of the CBT and CBTM report by behavior. The behavioral targeting can partition the TCC and TCCM report from a catalog category. At the end of segmentation this algorithm generates a video with the frames found in the analysis and a report
- Segmentation of the TCCM report by area. The area-segmentation algorithm separates the TCCM result into different areas of interest previously recorded in the preparation tools.

- Agreement analysis between interobserver and intraobserver. The program calculates agreement between two auto-exclusive CBTs using the Cohen-Kappa method and between two self-exclusive CBTs using the Fleiss-Kappa method.
Sequential analysis that allows to count the succession of behaviors

# How to run

You will need to install [K-Lite Mega Codec Pack](https://k-lite-mega-codec-pack.br.uptodown.com/windows/download) to correct open your videos.
