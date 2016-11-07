## Normalize and Standardize data

I wrote this in MATLAB. It can be used to normalize training data, but I believe that the testing data should be normalized on the same mean and standard deviation that the training data produce, i.e. not on the testing data' means and stdev.

```
% Replace the data with zscores for the data so that no one column 
% is orders of magnitude above or below the others.
function zscores = mynormalize(D)
	% Calc standard deviations for columns
	sds           = std(D);
	zero_sds      = find(sds == 0);
	% Replace 0-valued standard deviations b/c we can't divide by zero
	sds(zero_sds) = Inf;
	% Calc means for columns
	means         = mean(D);
	% Replicate standard deviations vector into matrix so that we can pointwise multiply against D
	sdsr          = repmat(sds, [size(D,1), 1]);
	% Replicate means vector into matrix so that we can pointwise multiply subtract from D
	meansr        = repmat(means, [size(D,1), 1]);
	% Shift and scale D to produce return value
	zscores       = (D - meansr) ./ sdsr;
end
```