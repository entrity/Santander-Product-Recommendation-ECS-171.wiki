## "ncodpers"

I think that we can effectively treat each row in `X` as a separate customer if we implement one of Charlton's suggestions as follows:

For the "purchases" features, instead of having a binary column for each product, let's have an integer column, which holds the number of months since the customer's first purchase that the column's product was purchased. (This needs to be done for the testing data as well.)

So a history might look like this:

```
2015-01  1 0 0 0 ...
2015-02  2 0 1 1 ...
2015-03  3 0 2 2 ...
2015-04  4 1 3 3 ...
```

## "ind_empleado" and similar categorical variables

If there are `k` possible labels for a given categorical variable, how many columns should we use in `X` to represent the variable? The statisticians in my groups say the answer is `k-1`.