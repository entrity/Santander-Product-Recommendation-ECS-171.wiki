## Quick Start


**Step 1: Bash**

```
git fetch
git checkout logistic-regression
```

**Step 2: R**

```
load("splitting/Step2.RData")
# Use variables "testSet" and "trainingSet". These are vectors containing customer ids (ncodpers).
```

## Intro

I have finished splitting the data into testing and training sets. (If you want a different ratio of testing to training data, it is easy to accomplish. Read on.)

Please check out the `logistic-regression` branch from the git repository: `git checkout logistic-regression`

## The data

To load the needed data, just run `load("splitting/Step2.RData")` in R. (You can output this to csv if you want, of course.) This only takes a few seconds to load.

This provides 2 essential variables (and a few other useful ones): `testSet` and `trainingSet`. These are numeric vectors whose contents are customer ids, i.e. `ncodpers`.

## Changing the ratio

If you want a different ratio of testing to training data, modify the variable `TEST_RATIO` in `splitting/step2.r`, then run the script `splitting/step2.r` in R. This should only take a few seconds to complete. (The time-consuming work is mostly done in `step1.r`.)

## step2.r

This script takes X% of each bin (1-16) to be in the `testSet`.
The bins are numbered 1-16. The number indicates how many ordered
pairs of months exist for the customer in the bin.

For example, in bin 1, all of the customers have only 2 adjacent 
months of data (i.e. one ordered pair). That means that exactly
one month of data can be used to predict exactly one (following)
month of data.

If a customer has X ordered pairs, that does not mean that the customer
has X+1 months in a row. For example a customer in bin 2 may have data
for January, February, June, July; that's 4 months, but there are only
2 opportunities to learn or make predictions.