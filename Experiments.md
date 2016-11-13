# Experiments

This page contains documentation on all experiments that have been run.

## Experiment 1 : CubeRun with dogs and cats

A CubeRun model was trained using Keras built in _flow_from_directory_ function. The function infers classes based on directory structure. The model was trained on 1000 pictures of cats, and 1000 pictures of dogs. It was validated on 400 pictures of cats, and 400 pictures of dogs. It reached an accuracy of 96% on the training set, and 83% on the validation set.