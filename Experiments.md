# Experiments

This page contains documentation on all experiments that have been run.

## Experiment 1 : CubeRun with dogs and cats

A CubeRun model was trained using Keras built in _flow_from_directory_ function. The function infers classes based on directory structure. The model was trained on 1000 pictures of cats, and 1000 pictures of dogs. It was validated on 400 pictures of cats, and 400 pictures of dogs. It reached an accuracy of **96%** on the training set, and **83%** on the validation set. **Results in commit: ** d03ab0923c171185fc110c1868b2dc3a6b39829e

## Experiment 2 : CubeRun with MLSP 2013

The model uses categorical cross entropy, adadelta optimization and accuracy as
metric. Categorical cross enropy is NOT recommended for multi-label data, and
therefore the results are not that interesting. However, it is possible to
observe that the nerwork at least learns something.

The validation data is 100 random data points loaded from the same data set as
the training data, which is not a good solution either.

The output layer uses 'softmax' activation, which is supposedly not good for
multi-label data either.

The recommended setup for multi-label data is:

  - loss function : binary cross entropy
  - output layer  : sigmoid activation function

The accuracy of the model continued to improve for ~**25 epochs**, then it got stuck at ~**40%** training, and validation accuracy. **Results in commit:** 4322e86631da107f00fef65e85320d3bb84a4712