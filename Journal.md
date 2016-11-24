# 2016-11-23

- Added mask scaling
- Added benchmark file
- Added preprocessing step
- Fixed bottleneck from preprocessing step

The script pp.py can now preprocess a data set. The script is hardcoded to the mlsp2013 training data, but should generalize to any data set with 16-bit mono wave files with a sample rate of 16000Hz. The script assumes that a file called file2labels.csv is present in the data set directory, and will

1. read each wave file
2. mask out the noise and signal part of the wave file
3. split the noise and signal parts into equally sized segments
4. save the segments in the specified output directory
5. create a new file2labels.csv file in this directory with the labels for each signal segment

I have gotten first hand experience with for loop bottlen necks, and simply by removing the for loops in the compute_binary_mask method, and replace them with numpy array operation I got a speedup of around 30x in the wave file preprocessing.

__Daily take away__: Do not use iterative for loops

__Do tomorrow__: 
- [x] Create a couple of preprocessing images and compare to Mario nips2013
- [x] Fix the scaling error in reshape_binary_mask
- [ ] Start with data augmentation