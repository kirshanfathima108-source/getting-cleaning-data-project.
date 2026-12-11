This repository contains my work for the Getting and Cleaning Data course project.

run_analysis.R is the R script that does the full analysis. CodeBook.md describes the variables, the data and the changes made.

The script loads the dplyr package, downloads the Samsung data zip file and unzips it. It reads the features, activity labels, and the training and test files. Then it merges the training and test sets into one data set and keeps only the columns with mean and standard deviation measurements. It replaces the activity numbers with descriptive activity names and renames the columns with clear names, for example "t" becomes "Time" and "Acc" becomes "Accelerometer". Finally, it creates a second tidy data set with the average of each variable for each subject and each activity, and saves it as tidy_data.txt using write.table() with row.names = FALSE.

To run it, open RStudio and run source("run_analysis.R"). The script downloads the data itself and creates tidy_data.txt in the working directory.
