## Process

1. Split data into testing and training sets
  1. Split customer ids into two sets:
    1. `splitting/step1.r` => `Step1.RData`
    1. `splitting/step2.r` => `Step2.RData`
1. Remove 27734 rows with 9 blanks
  1. `etl/inspect_blanks.r`
  1. `D = d[-blanks.ind_empleado,]`
  1. `save(D, 'D_minus_rows.rda')` => `D_minus_rows.rda`
1. Transform categorical features into sets of binary features
  1. `etl/categories_to_binaries.r` => `D_no_cats.rda`
  1. Fix NA values (erronously preserved in `D_no_cats.rda`). Also replace 217 `NA`s in columns `ind_nomina_ult1` and `ind_nom_pens_ult1` with zeroes. => `D_fix_nas.rda`
1. Collapse categories with only 2 possible values (which are currently in 2 columns) into a single binary column.
1. Infer missing "renta" values
  1. Current approach is to take the mean value for the province.
  1. Given more time, we can come back and do a linear regression to predict the missing values: `etl/infer_renta.r`
1. Transform pairs of rows into "ordered pair" data samples: `etl/make_ordered_pairs.r`
1. Perform vanilla logistic regressions: `logistic_regressor.r`

## Gradient Descent

### Variable learning rate

e-Chap 7:31

### Steepest descent

e-Chap 7:31

### Conjugate gradient descent

e-Chap 7:35

### Newton's method

Use `grad` and `hessian` from `pracma` library in R:

http://stackoverflow.com/a/28190060/507721

## Regularization

### PCA

### Ridge Regression (or Lasso or Elastic Net)

### Augmented Errors

#### Weight elimination

```
Ein = (wTx - y) + lambda/N sum( w(ij)/(1+w(ij)) )
```

#### Weight decay

```
Ein = (wTx - y) + lambda/N sum( w(ij)^2 )
```


### Early Stopping

From AML book:

> Early stopping is related to weight decay.... You initialize w0 near zero; if you stop early at wt*, you have stopped at weights closer to w0, i.e. smaller weights. Early stopping indirectly achieves smaller weights, which is what weight decay directly achieves. To determine when to stop training, use a validation set to monitor the validation error at iteration t as you minimize the training-set error. Report the weights wt* that have minimum validation error when you are done training.

## Benchmarking

How long does training take? After X seconds, what are the errors Ein and Eout? Cf. table on 3-Chap 7:33.