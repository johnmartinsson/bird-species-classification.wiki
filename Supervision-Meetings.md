# Supervision Meetings

This page contains some notes, and questions for the weekly meetings.

* [Week 3](#week-3)

# Week 3

__Questions__:
- Some bird vocals in the MLSP data set seem to have very low energy, and it is hard to distinguish some vocal structures from noise using a simple mark higher than 3 times row/column median + dilation/erosion filter technique. What can be done? Should anything be done in the baseline?

- It is not clear in which order, and how many times the dilation, and erosion filter are applied during the signal/noise extraction stage. It is neither clear what the neighbourhood looks like. We know that it is a 4 by 4 neighbourhood, but it is not clear if this consists of 4 by 4 ones, or if the mask has any other shape. How should this be interpreted?

- In the paper refered to from the "baseline paper" they remove the 4 lowest and the 24 highest frequency bins from the spectrogram. Should I assume that this is done also in the "baseline paper"?

- Additively combine signals. Is it possible using spectrograms?