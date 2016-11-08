### Concepts to consider addressing/implementing

- biclustering
- heirarchical clustering
- regularization via principal components analysis
  - https://www.mathworks.com/help/stats/princomp.html
- regularization via augmented error
  - aml book 7.4.1
- GMM
- AIC vs BIC


Which columns change from month to month for an individual customer? If only age and antiguedad, we can make each customer one row.

Split categorical variables into k-1 binary columns.

To split data into testing and training sets:
Sort customers on number of contiguous months' data they have.
For each count (1-17), try to randomly select X% to be in the testing set.