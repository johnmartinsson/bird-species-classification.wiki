# Compute Spectrogram

The spectrogram is computed using a Han window of size 512, and an overlap of 75%.

# Extract Noise/Signal/Information Less Parts of Spectrogram


# Additively Combine Spectrograms

In order for this to work we need to know that computation of spectrograms is distributive over addition. That is, is the following true?

```python
wave_to_spectrogram(wave_1) + wave_to_spectrogram(wave_2) = wave_to_spectrogram(wave_1 + wave_2)
```

We know that DTF is distributive over addition. That is,

    F{f1(x, y) + f2(x, y)} = F{f1(x, y)} + F{f2(x, y)}

Since computing a spectrogram is simply running a Short-Time Fourier Transform (STFT) over an input signal, it should be the case that __spectrogram(x1) + spectrogram(x2) = spectrogram(x1 + x2). However, this needs to be more rigourous for a formal statement. We will confirm using simple sinusoids.


[Audio Visualizer Spectrogram](http://imgur.com/vRGr1ey)

[Spectrogram with masks](http://imgur.com/vws8OW6)