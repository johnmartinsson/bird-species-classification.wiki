# Preprocessing

The methods used for preprocessing in this thesis follows [Mario Lasseck](http://www.animalsoundarchive.org/RefSys/Nips4b2013NotesAndSourceCode/WorkingNotes_Mario_NipsFormat.pdf), and [Elias Sprengel](http://ceur-ws.org/Vol-1609/16090547.pdf).

1. [Compute Spectrogram](#compute-spectrogram)
2. [Extract Noise and Signal](#extract-noise-and-signal-parts-of-spectrogram)

# Compute Spectrogram

The spectrogram is computed using a Han window of size 512, and an overlap of 75%.

| Amplitude Spectrogram | Log Amplitude Spectrogram |
| --- | --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/amp_spectrogram.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/log_amp_spectrogram.png]]|

|Original Paper |
| --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/original_spectrogram.png]]|

The log amplitude spectrogram and the spectrogram from the original paper are very similar. However, there seems to be some discrepancy in the higher frequencies (observe that the authors spectrogram is reversed). Part of the signal structure seems to be lost. This is because I have resampled my signals to 16000Hz, and the authors have probably resampled their signals to 22050Hz. At least that is my best guess (it is not explicitly stated in the paper), since this is the sample frequency used in a paper they reference. And I have tested this empirically which yields even more similar spectrograms.

# Extract Noise and Signal Parts of Spectrogramh

| Noise and Signal Extraction |
| --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/LIFECLEF2014_BIRDAMAZON_XC_WAV_RN3508_noise_signal.png]]|

The noise and signal parts of a spectrogram are extracted by computing a binary image representation of the spectrogram. The the binary image will have value zero at cell (i, j) if the value of the spectrogram at cell (i, j) is __threshold__ times larger than the i:th row median and the j:th column median of the spectrogam. We then continue to process the binary image with a couple of image filtering techniques.

The __threshold__ is set to __3__ for signal extraction, and __2.5__ for noise extraction. The difference with the noise extraction is that the resulting mask is inverted at the end. This means that there could be parts (2.5-3) which are not marked as either noise or signal, this is to remove parts of the signal that is considered to have no useful information to the network.

* dilation, erosion, and dilation on the binary image (in that order) using a 4 by 4 neighbourhood.
* median filtering (__this is not working at the moment, and messes up the removal of small objects somehow__)
* remove small objects which have a size smaller than __group size__ and a connectivity of 1

In this [example of the process](http://i.imgur.com/a7DvGJB.png) we can see the preprocessing done in the baseline which we are trying to reproduce (left), and the preprocessing done in our implementation (right).

| Our Method | Mario Lasseck |
| --- | --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile001_1.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile001.png]]|
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile002_1.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile002.png]]|
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile003_1.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/nips4b_birds_trainfile003.png]]|

# Additively Combine Spectrograms

__EDIT__: It makes more sense to do this in the time domain.

In order for this to work we need to know that computation of spectrograms is distributive over addition. That is, is the following true?

We know that DTF is distributive over addition. That is,

    F{f1(x, y) + f2(x, y)} = F{f1(x, y)} + F{f2(x, y)}

Since computing a spectrogram is simply running a Short-Time Fourier Transform (STFT) over an input signal, it should be the case that

    spectrogram(x1) + spectrogram(x2) = spectrogram(x1 + x2).

However, this needs to be more rigourous for a formal statement. We will confirm this empirically using simple sinusoids.


[Audio Visualizer Spectrogram](http://imgur.com/vRGr1ey)
[Spectrogram with masks](http://imgur.com/vws8OW6)