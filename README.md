## README for KFollett-mapping data-Wi26 project

This repository is for the DataSquad project on mapping Gift Officers in the United States. This project was completed during the Winter of 2026.


## Files to Run 
1. Before running any files, make sure to set up a Github account and download R and RStudio onto your local device.
    * How to download R and RStudio https://rstudio-education.github.io/hopr/starting.html
    * How to connect Github and RStudio https://happygitwithr.com/rstudio-git-github
2. Clone this Github Repository into RStudio
    * **GITHUB** Navigate to the Github repository -> Click on the green "Code" Button -> copy the HTTPS url to the clipboard
    *  **IN RSTUDIO** File -> New Project -> Version Control -> Git -> paste the repository url into  "Repository URL"
3. Run officer_state_location.qmd
   * All the code for this project resides in this file. To run this file make sure you have installed all the libraries, then find the run button and click "Run All Chunks Below"
   * You an install packages via : install.packages("library_name") in the console.
        * You may have to install all of these packages before running the file: tigris, sf, dplyr, ggplot2, usmap, readr

## Data

There are two csv files to refernce in this project: all_states_dummy_data.csv and california_dummy_data.csv. These csv files are needed to create the graphs in the images folder.

### all_states_dummy_data.csv 
This csv file includes two important columns to create the usmap, the states and their corresponding Gift Officer. If there are multiple gift officers per state, seperate them by a forward slash.

### california_dummy_data.csv
This csv file includes specific information to create a map for California. The required columns are the zipcode and gift officer. 


If you want to read different csv files into **officer_state_location.qmd** find the lines of code with "read_csv" and change the files accordingly. The new csv files should have the same column names as specified in the example csv files.

## Images
This folder contains the image version of the graph, making it easy to download onto your local device. 
