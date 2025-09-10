The process of forming sentence features using the Likelihood Ratios (LR) and InfoGain algorithms was as follows:
1. Calculated the LR of each word in the F2 and F5 aspects. (program 0)
2. Selected words that had an LR greater than the baseline LR. (program 1)
3. Calculated the InfoGain for each word that had an LR greater than the baseline LR. (program 1)
4. Determined the threshold for InfoGain. (manual)
5. Removed words that exceeded the threshold value, creating temporary features. (manual)
6. The temporary features formed were tested on the MLPSentFeat model, and the accuracy was recorded. (program 2)
7. Tested all sentence features of the MLPSentFeat model by removing one feature at a time, starting with the lowest InfoGain value. (program 3)
8. Compared the accuracy of the model with the current features to the accuracy of the model with all temporary features.
If a decrease in accuracy was found, the feature removal was stopped. The word serving as the threshold for selecting sentence features was also removed. (manual)
9. The features that were not removed were established as certain sentence features and were tested on the MLPSentFeat model. (program 4)