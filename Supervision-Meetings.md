# Supervision Meetings

This page contains some notes, and questions for the weekly meetings.

* [Week 3](#week-3)
* [Week 4](#week-4)


# Week 4
Print out [Deep Convolutional Neural Networks and Data Augmentation for Acoustic Event Detection](https://arxiv.org/pdf/1604.07160v1.pdf)

I have confirmed that the data augmentation is performed in the time domain. This was stated later in the paper, and I had overlooked it.

__Show__:

1. [Reproduced noise and signal masks](https://github.com/johnmartinsson/bird-species-classification/wiki/Preprocessing)
2. Running on GPU reduces model fitting from 3-4 hours to 2-3 minutes.

__Questions__:

1. What is an [parametric equalizing](https://mauritz.gitbooks.io/bird-species-classifcation-using-neural-networks/content/data-augmentation.html) function, and how should it be used? This is not mentioned in the reference paper, and may not be used, they may simply additively combine the same class signals.
2. How should we load same class segments and combine them? What kind of "randomness" makes sense? Should they be stored to file? (for smaller data set this is not a problem, however, if the larger set gets augmented 5-10 times, the disk space used will increase from ~70GB to 350-700GB.
3. Should the data be normalized to zero mean and identity variance?

__Answers__:

1. Leave this out for now. However, it is a way to accentuate certain frequencies around the center frequency. Q-factor decides the bandwidth, gain decides if it should be accentuated or lowered.
2. It makes sense to load data batches at random from disk, possibly directly from a compressed file, with a fixed random seed. These batches can then be augmented with other randomly loaded signals.
3. This is not clear, however, it does not make any sense in the time domain where signals already should have zero mean. It could make sense in the spectral/image domain, where each sample is just a high-dimensional point in space.

Read up on direct current offest (DC offset), and if it makes sense to normalize the "images" to zero mean and identity variance.

# Week 3

__Questions__:

1. Some bird vocals in the MLSP data set seem to have very low energy, and it is hard to distinguish some vocal structures from noise using a simple mark higher than 3 times row/column median + dilation/erosion filter technique. What can be done? Should anything be done in the baseline?

2. It is not clear in which order, and how many times the dilation, and erosion filter are applied during the signal/noise extraction stage. It is neither clear what the neighbourhood looks like. We know that it is a 4 by 4 neighbourhood, but it is not clear if this consists of 4 by 4 ones, or if the mask has any other shape. How should this be interpreted?

3. In the paper refered to from the "baseline paper" they remove the 4 lowest and the 24 highest frequency bins from the spectrogram. Should I assume that this is done also in the "baseline paper"?

4. Additively combine signals. Is it possible using spectrograms?

__Answers__:

1. Use baseline specifications, and take it from there.
2. Empirically test the methods, and try to reproduce the results as close as possible to the paper.
3. Since they write "we follow quire closely" it can be assumed that the same method is used in their paper.
4. Empirically test with sinusoids, and see if it works. I.e., confirm __f(s1 + s2) = f(s1) + f(s2)__, where __f__ is a function which computes a spectrogram, and __s1__ and __s2__ are audio signals.
