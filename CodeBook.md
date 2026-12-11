This code book describes the data, the variables and the changes made in run_analysis.R.

The data comes from the Human Activity Recognition Using Smartphones study. 30 volunteers aged 19 to 48 wore a Samsung Galaxy S II smartphone on their waist while doing 6 activities. The phone's accelerometer and gyroscope recorded the movement signals. The original data was split into a training set (70% of volunteers) and a test set (30% of volunteers).

Variables in tidy_data.txt:

subject: the ID number of the volunteer, from 1 to 30.

activity: the activity done by the volunteer. There are 6 values: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING.

All other columns are measurements. Each value is the average of that measurement for one subject and one activity. Columns starting with "Time" are time domain signals and columns starting with "Frequency" are frequency domain signals. "Accelerometer" means the signal came from the accelerometer and "Gyroscope" means it came from the gyroscope. "Body" and "Gravity" show the body motion part and the gravity part of the signal. "Jerk" is the rate of change of the signal. "Magnitude" is the size of the three-dimensional signal. X, Y and Z show the direction. "mean" means the mean value and "std" means the standard deviation.

Units: accelerometer signals are in standard gravity units (g) and gyroscope signals are in radians per second. All measurements were normalized in the original data, so the values are between -1 and 1 and have no units.

Changes made to the original data:
1. The training and test sets were merged into one data set.
2. Only the mean and standard deviation measurements were kept.
3. Activity numbers were replaced with activity names.
4. Column names were changed to clear names, for example "t" to "Time", "f" to "Frequency", "Acc" to "Accelerometer", "Gyro" to "Gyroscope", "Mag" to "Magnitude", and "BodyBody" to "Body".
5. A final tidy data set was created with the average of each variable for each subject and each activity. It has 180 rows (30 subjects x 6 activities).