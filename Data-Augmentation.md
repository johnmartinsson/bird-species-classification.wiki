# Data Augmentation

## Same Class Augmentation

The same class augmentation simply takes two signal segments s1, and s2, and additively combines them according to:

    s_aug = alpha * s1 + (1-alpha) * s2

where alpha is drawn at random from the uniform distribution [0, 1).

The result of combining two sameclass signals can be seen below, where alpha=0.6.

| Signal 1 | Signal 2 |
| --- | --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/signal_1.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/signal_2.png]]|

| Augmented Signal |
|---|
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/augmented_signal.png]]|

Log of Amplitude Spectrogram:

| Signal 1 | Signal 2 |
| --- | --- |
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/signal_1_2.png]]|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/signal_2_2.png]]|

| Augmented Signal |
|---|
|[[https://github.com/johnmartinsson/bird-species-classification/blob/master/images/augmented_signal_2.png]]|


The signal should also be further augmented by additively combine s_aug with three uniformly randomly chosen noise segments.