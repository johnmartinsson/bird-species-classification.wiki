# Experiments

This page contains documentation on all experiments that have been run during the development of the baseline.

* [Experiment 1](#experiment-1)
* [Experiment 2](#experiment-2)
* [Experiment 3](#experiment-3)
* [Experiment 4](#experiment-4)

# Experiment 1

__CubeRun with dogs and cats__

A CubeRun model was trained using Keras built in _flow_from_directory_ function. The function infers classes based on directory structure. The model was trained on 1000 pictures of cats, and 1000 pictures of dogs. It was validated on 400 pictures of cats, and 400 pictures of dogs. It reached an accuracy of 96% on the training set, and 83% on the validation set.

Results in commit: [d03ab0923c171185fc110c1868b2dc3a6b39829e](https://github.com/johnmartinsson/bird-species-classification/commit/d03ab0923c171185fc110c1868b2dc3a6b39829e)

# Experiment 2

__CubeRun with MLSP 2013__

The model uses categorical cross entropy, adadelta optimization and accuracy as
metric. Categorical cross enropy is NOT recommended for multi-label data, and
therefore the results are not that interesting. However, it is possible to
observe that the nerwork at least learns something.

The validation data is 100 random data points loaded from the same data set as
the training data, which is not a good solution either.

The output layer uses 'softmax' activation, which is supposedly not good for
multi-label data either.

The recommended setup for multi-label data is:

  - loss function : __binary cross entropy__
  - output layer  : __sigmoid activation function__

The accuracy of the model continued to improve for ~25 epochs, then it got stuck at ~40% training, and validation accuracy.

Results in commit: [4322e86631da107f00fef65e85320d3bb84a4712](https://github.com/johnmartinsson/bird-species-classification/commit/4322e86631da107f00fef65e85320d3bb84a4712)


# Experiment 3

__CubeRun with MLSP 2013__

The model uses binary cross entropy, adadelta optimization and accuracy as
metric.

The output layer uses a sigmoid activation function.

The accuracy of the model improved to nearly 100%, when run for 60 epochs, on the training data. The model achieves a 95% accuracy on the test set. However, this is misleading as the model would achive 100% accuracy simply by assigning every class to each data point.

The model predictions were checked manually against the ground truth on both training data, and test data. The training data looked really good, however, the predictions on test data did not look so good. The model has probably been overfitted to the training data. The results after each epoch were lost by mistake, but since this is just a way of getting closer to a working model / pipeline, this is not such a big deal.

Using __binary cross entropy__ and __sigmoid activation__ did improve the results.

Needed improvements:
* The accuracy measure should use some sort of recall, i.e., the model should get penalized for predicting wrong classes.
* The validation set MUST be separate from the training set, otherwise it will not be possible to observe overfitting.

Predictions in commit: [8ec1e24d4f2a21003624b12968fcc2e12e1efe32](https://github.com/johnmartinsson/bird-species-classification/commit/8ec1e24d4f2a21003624b12968fcc2e12e1efe32)


# Experiment 4

__CubeRun with MLSP 2013__

The validation set is separate from the training set in this model, and the training was only for 20 epochs.

* The training accuracy rose from ~90% to ~99% during the first 20 epochs.
* The validation accuracy stayed around ~94% for all epochs.
* The validation loss decressed from ~0.23 to ~0.03 during the first 20 epochs.
* The validation loss decreased from ~0.6 to ~0.25 during the first 10 epochs, then it started increasing to around ~0.4 during the last 10 epochs.

This indicates that the model __starts to get overfitted already after 10 epochs__, which may explain that the last model (60 epochs) performed so badly on the test data set.

Results in commit: [27f64986d6d00490837b03d8e10ff83dea789eeb](https://github.com/johnmartinsson/bird-species-classification/commit/27f64986d6d00490837b03d8e10ff83dea789eeb)

# Experiment 5

The dataset is a subset of 20 randomly chosen species from the BirdCLEF2016 dataset. The dataset is split into 1/3 validation (for each species), and 2/3 training.

The loss function is categorical crossentropy, and the optimizer is adadelta. The metric is accuracy. This is treated as a single-label problem, where only the main/forground species is optimized for.

```bash
Wed, 30 Nov 2016 14:13:37 +0000
mini-batch:  1 / 10
Train on 1963 samples, validate on 1667 samples
Epoch 1/10
1963/1963 [==============================] - 24s - loss: 2.4857 - acc: 0.3123 - val_loss: 2.6788 - val_acc: 0.2178
Epoch 2/10
1963/1963 [==============================] - 22s - loss: 1.4970 - acc: 0.5695 - val_loss: 2.9184 - val_acc: 0.1962
Epoch 3/10
1963/1963 [==============================] - 22s - loss: 1.0138 - acc: 0.6964 - val_loss: 2.6968 - val_acc: 0.2460
Epoch 4/10
1963/1963 [==============================] - 22s - loss: 0.7037 - acc: 0.7891 - val_loss: 3.3490 - val_acc: 0.2825
Epoch 5/10
1963/1963 [==============================] - 24s - loss: 0.5174 - acc: 0.8456 - val_loss: 3.6442 - val_acc: 0.2975
Epoch 6/10
1963/1963 [==============================] - 23s - loss: 0.3879 - acc: 0.8844 - val_loss: 3.2274 - val_acc: 0.3503
Epoch 7/10
1963/1963 [==============================] - 24s - loss: 0.3134 - acc: 0.9007 - val_loss: 3.5478 - val_acc: 0.3551
Epoch 8/10
1963/1963 [==============================] - 24s - loss: 0.2173 - acc: 0.9333 - val_loss: 3.4909 - val_acc: 0.3953
Epoch 9/10
1963/1963 [==============================] - 24s - loss: 0.1977 - acc: 0.9414 - val_loss: 3.7732 - val_acc: 0.3653
Epoch 10/10
1963/1963 [==============================] - 24s - loss: 0.1686 - acc: 0.9465 - val_loss: 3.8895 - val_acc: 0.3665
mini-batch:  2 / 10
Train on 2182 samples, validate on 1667 samples
Epoch 1/10
2182/2182 [==============================] - 25s - loss: 1.2483 - acc: 0.7324 - val_loss: 2.5404 - val_acc: 0.4313
Epoch 2/10
2182/2182 [==============================] - 25s - loss: 0.4059 - acc: 0.8863 - val_loss: 3.1214 - val_acc: 0.3893
Epoch 3/10
2182/2182 [==============================] - 26s - loss: 0.2295 - acc: 0.9326 - val_loss: 3.3917 - val_acc: 0.3857
Epoch 4/10
2182/2182 [==============================] - 26s - loss: 0.1908 - acc: 0.9459 - val_loss: 3.1463 - val_acc: 0.3881
Epoch 5/10
2182/2182 [==============================] - 26s - loss: 0.1187 - acc: 0.9661 - val_loss: 3.5850 - val_acc: 0.4139
Epoch 6/10
2182/2182 [==============================] - 26s - loss: 0.1115 - acc: 0.9656 - val_loss: 3.5532 - val_acc: 0.4277
Epoch 7/10
2182/2182 [==============================] - 26s - loss: 0.1321 - acc: 0.9620 - val_loss: 3.6318 - val_acc: 0.3797
Epoch 8/10
2182/2182 [==============================] - 26s - loss: 0.0784 - acc: 0.9794 - val_loss: 3.5892 - val_acc: 0.4529
Epoch 9/10
2182/2182 [==============================] - 26s - loss: 0.0631 - acc: 0.9794 - val_loss: 3.4168 - val_acc: 0.4385
Epoch 10/10
2182/2182 [==============================] - 26s - loss: 0.0692 - acc: 0.9826 - val_loss: 3.6942 - val_acc: 0.4589
mini-batch:  3 / 10
Train on 2155 samples, validate on 1667 samples
Epoch 1/10
2155/2155 [==============================] - 24s - loss: 1.1383 - acc: 0.7875 - val_loss: 2.8149 - val_acc: 0.3683
Epoch 2/10
2155/2155 [==============================] - 26s - loss: 0.3236 - acc: 0.9109 - val_loss: 3.0819 - val_acc: 0.3797
Epoch 3/10
2155/2155 [==============================] - 26s - loss: 0.1883 - acc: 0.9452 - val_loss: 3.1149 - val_acc: 0.3515
Epoch 4/10
2155/2155 [==============================] - 26s - loss: 0.1621 - acc: 0.9568 - val_loss: 3.8599 - val_acc: 0.3743
Epoch 5/10
2155/2155 [==============================] - 26s - loss: 0.1125 - acc: 0.9712 - val_loss: 4.1774 - val_acc: 0.3719
Epoch 6/10
2155/2155 [==============================] - 26s - loss: 0.0936 - acc: 0.9745 - val_loss: 4.1143 - val_acc: 0.3461
Epoch 7/10
2155/2155 [==============================] - 26s - loss: 0.0749 - acc: 0.9800 - val_loss: 4.6720 - val_acc: 0.3545
Epoch 8/10
2155/2155 [==============================] - 26s - loss: 0.0732 - acc: 0.9805 - val_loss: 4.1372 - val_acc: 0.3737
Epoch 9/10
2155/2155 [==============================] - 26s - loss: 0.0712 - acc: 0.9810 - val_loss: 4.3063 - val_acc: 0.3527
Epoch 10/10
2155/2155 [==============================] - 26s - loss: 0.0482 - acc: 0.9856 - val_loss: 4.4243 - val_acc: 0.3641
mini-batch:  4 / 10
Train on 2127 samples, validate on 1667 samples
Epoch 1/10
2127/2127 [==============================] - 24s - loss: 0.8496 - acc: 0.8275 - val_loss: 2.9989 - val_acc: 0.4457
Epoch 2/10
2127/2127 [==============================] - 25s - loss: 0.2136 - acc: 0.9384 - val_loss: 3.2634 - val_acc: 0.4385
Epoch 3/10
2127/2127 [==============================] - 26s - loss: 0.1279 - acc: 0.9614 - val_loss: 3.9961 - val_acc: 0.4475
Epoch 4/10
2127/2127 [==============================] - 26s - loss: 0.1030 - acc: 0.9690 - val_loss: 3.6325 - val_acc: 0.4601
Epoch 5/10
2127/2127 [==============================] - 26s - loss: 0.0898 - acc: 0.9718 - val_loss: 3.5076 - val_acc: 0.4691
Epoch 6/10
2127/2127 [==============================] - 26s - loss: 0.0570 - acc: 0.9817 - val_loss: 3.6601 - val_acc: 0.4367
Epoch 7/10
2127/2127 [==============================] - 26s - loss: 0.0365 - acc: 0.9901 - val_loss: 4.0761 - val_acc: 0.4415
Epoch 8/10
2127/2127 [==============================] - 25s - loss: 0.0743 - acc: 0.9793 - val_loss: 4.0615 - val_acc: 0.4295
Epoch 9/10
2127/2127 [==============================] - 26s - loss: 0.0582 - acc: 0.9835 - val_loss: 3.6759 - val_acc: 0.4445
Epoch 10/10
2127/2127 [==============================] - 26s - loss: 0.0394 - acc: 0.9901 - val_loss: 3.9827 - val_acc: 0.4535
mini-batch:  5 / 10
Train on 2302 samples, validate on 1667 samples
Epoch 1/10
2302/2302 [==============================] - 26s - loss: 0.7962 - acc: 0.8401 - val_loss: 2.9373 - val_acc: 0.4571
Epoch 2/10
2302/2302 [==============================] - 27s - loss: 0.1970 - acc: 0.9513 - val_loss: 3.1720 - val_acc: 0.4661
Epoch 3/10
2302/2302 [==============================] - 28s - loss: 0.1398 - acc: 0.9579 - val_loss: 3.6390 - val_acc: 0.4367
Epoch 4/10
2302/2302 [==============================] - 27s - loss: 0.1279 - acc: 0.9666 - val_loss: 3.9785 - val_acc: 0.4451
Epoch 5/10
2302/2302 [==============================] - 27s - loss: 0.0776 - acc: 0.9778 - val_loss: 3.0758 - val_acc: 0.4649
Epoch 6/10
2302/2302 [==============================] - 27s - loss: 0.0654 - acc: 0.9805 - val_loss: 3.3092 - val_acc: 0.4853
Epoch 7/10
2302/2302 [==============================] - 27s - loss: 0.0649 - acc: 0.9813 - val_loss: 3.6358 - val_acc: 0.4949
Epoch 8/10
2302/2302 [==============================] - 27s - loss: 0.0637 - acc: 0.9805 - val_loss: 3.5548 - val_acc: 0.4697
Epoch 9/10
2302/2302 [==============================] - 27s - loss: 0.0633 - acc: 0.9839 - val_loss: 4.7260 - val_acc: 0.4085
Epoch 10/10
2302/2302 [==============================] - 27s - loss: 0.0520 - acc: 0.9878 - val_loss: 3.8758 - val_acc: 0.4931
mini-batch:  6 / 10
Train on 2302 samples, validate on 1667 samples
Epoch 1/10
2302/2302 [==============================] - 25s - loss: 0.7176 - acc: 0.8697 - val_loss: 2.9733 - val_acc: 0.4763
Epoch 2/10
2302/2302 [==============================] - 27s - loss: 0.1757 - acc: 0.9513 - val_loss: 3.4087 - val_acc: 0.4937
Epoch 3/10
2302/2302 [==============================] - 28s - loss: 0.1003 - acc: 0.9726 - val_loss: 3.4030 - val_acc: 0.4799
Epoch 4/10
2302/2302 [==============================] - 27s - loss: 0.0664 - acc: 0.9809 - val_loss: 4.0968 - val_acc: 0.4439
Epoch 5/10
2302/2302 [==============================] - 28s - loss: 0.0576 - acc: 0.9865 - val_loss: 3.9286 - val_acc: 0.4733
Epoch 6/10
2302/2302 [==============================] - 27s - loss: 0.0505 - acc: 0.9874 - val_loss: 4.0753 - val_acc: 0.4517
Epoch 7/10
2302/2302 [==============================] - 27s - loss: 0.0481 - acc: 0.9865 - val_loss: 4.5374 - val_acc: 0.4169
Epoch 8/10
2302/2302 [==============================] - 27s - loss: 0.0255 - acc: 0.9913 - val_loss: 4.4632 - val_acc: 0.4517
Epoch 9/10
2302/2302 [==============================] - 27s - loss: 0.0334 - acc: 0.9909 - val_loss: 4.5556 - val_acc: 0.4109
Epoch 10/10
2302/2302 [==============================] - 27s - loss: 0.0280 - acc: 0.9922 - val_loss: 4.4173 - val_acc: 0.4367
mini-batch:  7 / 10
Train on 1870 samples, validate on 1667 samples
Epoch 1/10
1870/1870 [==============================] - 21s - loss: 0.8480 - acc: 0.8503 - val_loss: 2.6427 - val_acc: 0.4991
Epoch 2/10
1870/1870 [==============================] - 22s - loss: 0.2693 - acc: 0.9390 - val_loss: 2.4147 - val_acc: 0.5105
Epoch 3/10
1870/1870 [==============================] - 23s - loss: 0.1438 - acc: 0.9615 - val_loss: 2.8575 - val_acc: 0.4943
Epoch 4/10
1870/1870 [==============================] - 23s - loss: 0.0938 - acc: 0.9706 - val_loss: 2.8597 - val_acc: 0.5081
Epoch 5/10
1870/1870 [==============================] - 23s - loss: 0.0834 - acc: 0.9802 - val_loss: 2.8569 - val_acc: 0.5183
Epoch 6/10
1870/1870 [==============================] - 23s - loss: 0.0770 - acc: 0.9775 - val_loss: 2.8868 - val_acc: 0.5225
Epoch 7/10
1870/1870 [==============================] - 23s - loss: 0.0592 - acc: 0.9856 - val_loss: 2.9457 - val_acc: 0.5255
Epoch 8/10
1870/1870 [==============================] - 23s - loss: 0.0489 - acc: 0.9872 - val_loss: 2.8433 - val_acc: 0.4967
Epoch 9/10
1870/1870 [==============================] - 23s - loss: 0.0465 - acc: 0.9856 - val_loss: 3.0872 - val_acc: 0.4559
Epoch 10/10
1870/1870 [==============================] - 23s - loss: 0.0391 - acc: 0.9882 - val_loss: 3.2565 - val_acc: 0.4637
mini-batch:  8 / 10
Train on 2168 samples, validate on 1667 samples
Epoch 1/10
2168/2168 [==============================] - 25s - loss: 0.6560 - acc: 0.8898 - val_loss: 3.3276 - val_acc: 0.4577
Epoch 2/10
2168/2168 [==============================] - 26s - loss: 0.1562 - acc: 0.9663 - val_loss: 3.3955 - val_acc: 0.4307
Epoch 3/10
2168/2168 [==============================] - 26s - loss: 0.0992 - acc: 0.9751 - val_loss: 3.6586 - val_acc: 0.4115
Epoch 4/10
2168/2168 [==============================] - 26s - loss: 0.0745 - acc: 0.9783 - val_loss: 3.6203 - val_acc: 0.4427
Epoch 5/10
2168/2168 [==============================] - 26s - loss: 0.0835 - acc: 0.9806 - val_loss: 4.1321 - val_acc: 0.4121
Epoch 6/10
2168/2168 [==============================] - 26s - loss: 0.0475 - acc: 0.9862 - val_loss: 4.0812 - val_acc: 0.4157
Epoch 7/10
2168/2168 [==============================] - 26s - loss: 0.0607 - acc: 0.9843 - val_loss: 3.7399 - val_acc: 0.4379
Epoch 8/10
2168/2168 [==============================] - 26s - loss: 0.0280 - acc: 0.9917 - val_loss: 3.4404 - val_acc: 0.4379
Epoch 9/10
2168/2168 [==============================] - 26s - loss: 0.0250 - acc: 0.9917 - val_loss: 4.2537 - val_acc: 0.4247
Epoch 10/10
2168/2168 [==============================] - 26s - loss: 0.0266 - acc: 0.9931 - val_loss: 3.8694 - val_acc: 0.4511
mini-batch:  9 / 10
Train on 2188 samples, validate on 1667 samples
Epoch 1/10
2188/2188 [==============================] - 25s - loss: 0.7216 - acc: 0.8743 - val_loss: 3.1471 - val_acc: 0.4505
Epoch 2/10
2188/2188 [==============================] - 26s - loss: 0.2036 - acc: 0.9479 - val_loss: 3.2019 - val_acc: 0.4799
Epoch 3/10
2188/2188 [==============================] - 26s - loss: 0.1558 - acc: 0.9657 - val_loss: 3.7009 - val_acc: 0.4319
Epoch 4/10
2188/2188 [==============================] - 26s - loss: 0.0945 - acc: 0.9771 - val_loss: 4.0865 - val_acc: 0.4655
Epoch 5/10
2188/2188 [==============================] - 26s - loss: 0.0714 - acc: 0.9817 - val_loss: 3.8362 - val_acc: 0.4637
Epoch 6/10
2188/2188 [==============================] - 26s - loss: 0.0829 - acc: 0.9813 - val_loss: 3.5526 - val_acc: 0.5021
Epoch 7/10
2188/2188 [==============================] - 26s - loss: 0.0665 - acc: 0.9849 - val_loss: 3.4500 - val_acc: 0.4913
Epoch 8/10
2188/2188 [==============================] - 26s - loss: 0.0324 - acc: 0.9904 - val_loss: 3.6835 - val_acc: 0.4697
Epoch 9/10
2188/2188 [==============================] - 26s - loss: 0.0390 - acc: 0.9890 - val_loss: 3.6621 - val_acc: 0.4535
Epoch 10/10
2188/2188 [==============================] - 26s - loss: 0.0262 - acc: 0.9922 - val_loss: 3.5114 - val_acc: 0.4631
mini-batch:  10 / 10
Train on 1923 samples, validate on 1667 samples
Epoch 1/10
1923/1923 [==============================] - 22s - loss: 0.6398 - acc: 0.8861 - val_loss: 2.8830 - val_acc: 0.4439
Epoch 2/10
1923/1923 [==============================] - 23s - loss: 0.1554 - acc: 0.9636 - val_loss: 2.7958 - val_acc: 0.4367
Epoch 3/10
1923/1923 [==============================] - 24s - loss: 0.0670 - acc: 0.9808 - val_loss: 3.0888 - val_acc: 0.4595
Epoch 4/10
1923/1923 [==============================] - 24s - loss: 0.0777 - acc: 0.9792 - val_loss: 3.3226 - val_acc: 0.4007
Epoch 5/10
1923/1923 [==============================] - 24s - loss: 0.0725 - acc: 0.9813 - val_loss: 3.3113 - val_acc: 0.4085
Epoch 6/10
1923/1923 [==============================] - 24s - loss: 0.0545 - acc: 0.9854 - val_loss: 3.2378 - val_acc: 0.4433
Epoch 7/10
1923/1923 [==============================] - 24s - loss: 0.0483 - acc: 0.9886 - val_loss: 3.7581 - val_acc: 0.3977
Epoch 8/10
1923/1923 [==============================] - 24s - loss: 0.0392 - acc: 0.9886 - val_loss: 3.6613 - val_acc: 0.4325
Epoch 9/10
1923/1923 [==============================] - 24s - loss: 0.0462 - acc: 0.9912 - val_loss: 3.9375 - val_acc: 0.4247
Epoch 10/10
1923/1923 [==============================] - 24s - loss: 0.0267 - acc: 0.9922 - val_loss: 4.1165 - val_acc: 0.4313
Wed, 30 Nov 2016 15:02:37 +0000
The weights have been saved in: ./weights/2016_11_30_14:13:35_cuberun.h5
```
