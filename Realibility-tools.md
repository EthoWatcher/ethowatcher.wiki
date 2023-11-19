# Reliability tools

In this section, we present algorithms for calculating Cohen’s K and associated measures (Kmax, Prevalence or P, and Bias or B) of behavioral ratings. These tools are designed to estimate and evaluate inter- and intra-observer (HO) reliability. The software employs the bootstrap technique to infer these parameters to the population and calculate 95% confidence intervals for the metrics. The development of this tools was moved to another repositorie ([go download the most updated Reliability tool](https://github.com/EthoWatcher/Reliability)).

![The reliability tool](https://github.com/EthoWatcher/Reliability/blob/master/realiability_tool_module_1.png)

## Load Ethography Button

Click this button to load the desired ethography. Repeat this step to load a second ethography. Then, proceed to the Bootstrap controller.

## Bootstrap Controller

Use this section to adjust important parameters and optimize the time required for bootstrap analysis. Click the **“Generate Report”** button afterward.

## Original Matrix

Adjust this value to increase the speed in calculating the maximum AM (Agreement Matrix) of the catalog. The greater the number, the more divisions of values in the cells. Preview the result in the "Agreement Matrix."

*TIP: Adjust to make values in the cells smaller without being equal to 0. Processing time is the value of each cell multiplied.*

## Bootstrap Matrices

Adjust this value to increase the speed of calculating the maximum agreement matrix of the catalog during the bootstrap technique. The greater the number, the more divisions of values in the cells. Preview the result in the "Agreement Matrix."

## Optimization of Prevalence and Bias Calculation

Adjust the maximum number of combinations explored by calculating bias and prevalence by adjusting this number.

## Bootstrap Sample Size

Adjust the bootstrap sample size.

## Threads

Adjust the amount of processing required during bootstrap analysis for the computer. 
**BEWARE**: the program may use 100% of the CPU and crash.

## Seed

Set the seed used in the bootstrap data generator. This parameter is for result reproducibility.

## Generate Report

Click this button to run the agreement analysis routines for the uploaded ethography and produce a report with the results.

## Video in portuguese
Video explain how the tools works in portuguese:

[![image](https://user-images.githubusercontent.com/9295313/201522626-c199e29b-b4a3-445a-80a1-79e1b417e9d6.png)](https://www.youtube.com/watch?v=fo-zYIRSzPg&ab_channel=SimplificandoTech)