The EthoWatcher OS has implemented three unusual analyses, namely [**Transitional matrix**](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual/#transition-matrix), [**Time segmentation**](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual/#time-segmentation), and build a [**category-specific video segmentation**](https://github.com/EthoWatcher/ethowatcher/wiki/The-analysis-of-the-unusual/#build-a-category-specific-video-file). These features provide additional functionalities for a comprehensive analysis of behavioral data.

To utilize the Transitional Matrix module or Time Segmentation module, navigate to the Data Analysis Tools tab and click on the respective Time Segmentation or Transition Matrix button. To use **the category-specific video segmentation module,** go to the Database management tools and click on **Build a category-specific video file** button.

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/81423bb8-1d8a-4075-adcc-5f5bca3fb626)

# Transition matrix 
To generate a Transition Matrix, start by clicking on **“Select an Ethographic Report File”**. In case you don't have an ethographic report, please refer to [the tutorial to generate data](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography). Upon successful selection, a matrix will be displayed in the Transitional Matrix widget.

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/7e0f3234-713b-4b6a-9c43-a30b8f5c73e1)

After generating the Transition Matrix, you have the option to create a Kinematic Graph as an additional step. If you only want the graph, you can skip to the Save button and save the results in tabular format.

# Kinematic Graph
To generate the graph, click on **“Show a Kinematic Graph for the Transition Matrix Above”**. This action will open an interface to create the graph.

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/2f2d9ed0-f48f-4f34-bad0-11053650a2ed)

First, go to the top-left corner of the interface (A) in the figure above; there, you'll find all the behavioral categories represented as black circles. Click and drag each of them to the desired position (B) in the figure above. After positioning all the circles, click **“Plot Transitions,”** and red arrows will appear, connecting the black circles (C) in the figure above. During this step, it's still possible to rearrange the circle positions. When you finish positioning the black circles, click on the **“Save”** button to save the graph as a PNG. After completing this step, click to close the graphical interface.


# Time segmentation
To initiate the time segmentation analysis, click on **“Open Ethography File”**. If you don't have an ethographic report, please refer to [the tutorial to generate data](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography).

Verify the ethography information in the Step 2 panel. If the information is correct, select the time interval, in seconds, for segmentation. Click on **“Save Analysis”** to store the results in a tabular format.
![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/31923946-c2c8-4577-9e50-4df7ef6a2b23)

# Build a category-specific video file

Click on **“Select an Ethographic Report File”** to initiate the creation of the video file with the selected behavior. If you don't have an ethographic report, please refer to [the tutorial to generate data](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography).

If the ethography was successfully loaded, the behavior categories will appear in the **Choose Category** panel. Select the behaviors that will be saved in the video in this section. Afterward, if you desire an XML report segmented by behavior with the tracking data included, click on **“Select the Corresponding Tracking Report File”** and find the corresponding tracking file. Finally, click on **“Edit File”** to start creating the video file.

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/364af55d-cff3-4a9e-9ef0-7b518c98b713)
