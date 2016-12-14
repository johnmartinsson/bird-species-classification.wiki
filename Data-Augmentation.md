# Data Augmentation

## Same Class Augmentation

The same class augmentation simply takes two signal segments s1, and s2, and additively combines them according to:

```python
s_aug = alpha * s1 + (1-alpha) * s2
```

where alpha is drawn at random from the uniform distribution [0, 1).

The result of combining two sameclass signals can be seen below, where alpha=0.6.

| Signal 1 | Signal 2 |
| --- | --- |
|need new image|

| Augmented Signal |
|---|
|[[need new image]]|

The signal should also be further augmented by additively combine s_aug with three uniformly randomly chosen noise segments.

## Noise Augmentation
Noise augmentation is simply an addition of a random noise segment on top of the augmented signal with a dampening factor of 0.4.

```python
s_aug += (noise_seg * 0.4) for noise_seg in noise_segs
```

where noise_segs are three randomly chosen noise segments from the directory of noise segments.