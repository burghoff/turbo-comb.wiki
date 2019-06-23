### 2019.06.23:

1. Updated the parameter initialization procedure to make more of the simulation parameters optional.
2. Added more explanatory comments to Augmented_Kalman.m.
3. Added the ability to disable the post-regularization procedure. (Default behavior is currently 'lpf', which finds the signal that best fits the data under a band-limited constraint.)