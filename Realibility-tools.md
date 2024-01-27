# Reliability tools

In this section, we present algorithms for calculating Cohen’s K and associated measures (Kmax, Prevalence or P, and Bias or B) of behavioral ratings. These tools are designed to estimate and evaluate inter- and intra-observer (HO) reliability. The software employs the bootstrap technique to infer these parameters to the population and calculate 95% confidence intervals for the metrics. The development of these tools was moved to another repository ([go download the most updated Reliability tool](https://github.com/EthoWatcher/Reliability)).

You can choose to use ethographies made in EthoWatcher OS (select the tab **“Create agreement matrix using ethography files”**) or manually insert the data of the agreement matrix (select the tab **“Enter data of externally generated agreement matrix”**). 


# Recommended path, create agreement matrix using ethography files tab

We recommend using EthoWatcher OS for the ease of using this tool. Follow these steps:

1. Use EthoWatcher OS to [registered one video file](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#register-video-files).
2. If you already don't have one, [create a behavioral catalog](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools/#register-a-new-behavioral-catalog-button).
3. [Produce two categorical classifications](https://github.com/EthoWatcher/ethowatcher/wiki/Video-based-tracking-and-ethography) of the same registered video using the same catalog.

If you prefer the blind path:

1. Utilize the modules within EthoWatcher OS that [blind your video files](https://github.com/EthoWatcher/ethowatcher/wiki/Data-management-tools#video-management-tools).
2. Take one of the blinded videos and perform the two ethography.
3. Afterward, unblind the videos.

![The reliability tool](https://github.com/EthoWatcher/ethowatcher/assets/9295313/1da58d8c-9042-4b84-b4a2-13b627acb8c0)

## Load Ethography Button

Click this button to load the desired ethography. Repeat this step to load a second ethography. Then, proceed to the Bootstrap Controller.

## Bootstrap Controller

This section allows you to fine-tune important parameters and optimize the time required for bootstrap analysis. Click the **“Generate Report”** button afterward.

### Original Matrix

Adjust this value to enhance the speed of calculating the maximum Agreement Matrix (AM) of the catalog. The higher the number, the more divisions of values in the cells. Preview the result in the “Agreement Matrix.”

*TIP: Adjust to make values in the cells smaller without being equal to 0. Processing time is the value of each cell multiplied.*

### Bootstrap Matrices

Fine-tune this value to accelerate the calculation of the maximum agreement matrix of the catalog during the bootstrap technique. The higher the number, the more divisions of values in the cells. Preview the result in the “Agreement Matrix.”

*TIP: Adjust this value to be equal to the Original Matrix*

### Optimization of Prevalence and Bias Calculation

Adjust the maximum number of combinations explored by calculating bias and prevalence by modifying this number.

### Bootstrap Sample Size

Adjust the bootstrap sample size.

### Threads

Modify the amount of processing required during bootstrap analysis for the computer. 
**BEWARE**: The program may use 100% of the CPU and crash.

### Seed

Set the seed used in the bootstrap data generator. The 'seed' in this context is a starting point for the random number generator. When you set a specific seed, it initializes the randomization process, and subsequent random numbers are generated based on this seed. By using the same seed value across different runs of the analysis, you ensure that the randomization process is identical each time, leading to consistent and reproducible results.

## Generate Report

Click this button to execute the agreement analysis routines for the uploaded ethography and generate a report with the results. The report includes a graphical output summarizing the findings (see figure below).

The summary provides information on K (Cohen’s K), P (Prevalence), B (Bias), and the K-Kmax distance for the overall catalog and individual behavioral categories obtained by the Bootstrap algorithm. The average K values are represented by black vertical bars, and their respective confidence intervals by black horizontal bars. The Kmax averages are depicted with red vertical lines and their confidence intervals with red horizontal lines. The value 'd' represents Cohen's d between Kmax and K in standard deviations. (*) Indicates that K and Kmax are significantly different (p<0.05; according to [1][2]).

The gray rectangles in this graph indicate the K levels according to the benchmark of [3]: P indicates K<0 (poor agreement), S for K of 0.01-0.2 (slight agreement); F for K of 0.21-0.4 (fair agreement); M for K of 0.41-0.6 (moderate agreement); S for K of 0.61-0.80 (substantial agreement); A for K of 0.81-1 (almost perfect agreement).

In the B graph, the average bias (or B) of the BS replicas values (black vertical bars) and their respective confidence intervals (black horizontal bars) are represented. In the P graph, the average prevalence (or P) of the BS replicas values (black vertical bars) and their respective confidence intervals (black horizontal bars) are represented.

**References:**
- [1] Austin PC, Hux JE. A brief note on overlapping confidence intervals. J Vasc Surg. 2002 Jul;36(1):194-5. doi: 10.1067/mva.2002.125015. PMID: 12096281
- [2] Cumming, G. (2009). Inference by eye: Reading the overlap of independent confidence intervals. Statistics in medicine, 28(2), 205-220
- [3] Landis, J. R., & Koch, G. G. (1977). The measurement of observer agreement for categorical data. biometrics, 159-174.

![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/036f4bb9-ac38-46fa-9a96-07a5c7cc97c4)



## Video in Portuguese
Video explaning how the tools work in Portuguese:

[![image](https://user-images.githubusercontent.com/9295313/201522626-c199e29b-b4a3-445a-80a1-79e1b417e9d6.png)](https://www.youtube.com/watch?v=fo-zYIRSzPg&ab_channel=SimplificandoTech)

# Enter data externally generated agreement matrix
To manually insert data, follow these steps:

1. Insert the category names in the **“Enter Category name”** field. For each category, click **“Add new category.”**

   ![image](https://github.com/EthoWatcher/ethowatcher/assets/9295313/1e093b8c-70a7-40e5-a056-c02d2f74d9d2)

2. Once you have entered all category names, click on **“Enter Values of the Agreement Matrix Table.”**

3. Update the agreement matrix with the values. When finished, click the **“Edit Agreement Matrix Values”** button.

4. Adjust the bootstrap parameters as described in the previous sections.

5. Click on **Generate report agreement** to generate the XLSX report. 
