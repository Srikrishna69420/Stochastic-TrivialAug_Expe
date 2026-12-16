# Stochastic TrivialAugment

A research experiment that modifies TrivialAugment by sampling the number of augmentation operations per image and magnitudes rather than always applying exactly one operation. The notebook describes the proposed variant and evaluates it with a CIFAR-10 / WideResNet training pipeline.

## Method at a glance

The notebook samples a number of operations (currently from one or two), samples operations from the augmentation pool, and scales the sampled magnitude range relative to the number of operations. A few more types have been implemented and explored. 

## Data and results

The experiment uses CIFAR-10 downloaded by torchvision into `./data`. The report contains detailed analysis and all results obtained through this experiment. 

