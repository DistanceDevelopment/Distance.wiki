# ``Distance`` - an R package for distance sampling analysis

## Rationale

The most feature-complete distance sampling analysis package (``mrds``) is not very user friendly. ``Distance`` provides a simple interface to the functionality of ``mrds``. ``Distance`` is a wrapper around ``mrds``, so eventually it is hoped that all of the features of ``mrds`` will be incorporated.

## Feature comparison

There are several packages available for analysis of distance sampling data:

 * ``Distance`` - this package! An easy interface to ``mrds``.
 * [``mrds``](https://github.com/jlaake/mrds) - the package incorporated into the Windows application Distance (since it supports many features, the syntax can be rather tricky for beginners).
 * [``unmarked``](https://sites.google.com/site/unmarkedinfo/) - uses the heirarchical modelling approach of Royale et al (2004).
 * [``Rdistance``](http://cran.r-project.org/web/packages/Rdistance/index.html) - can be used to perform CDS analyses.

This table provides a feature comparison of the packages:

Feature    |  ``Distance`` | ``Rdistance`` | ``unmarked`` | ``mrds``
-------: | --------:  | ---------: | --------: | ----:
line transects | x | x | x | x
point transets | x | | x | x
interval (binned) data | x | | x | x
continuous data | x | x | | x
half-normal key | x | x | x | x
hazard-rate key | x | x |  x | x
uniform key | x | x | x | x
Gamma key |  | x |  | x
negative exponential key |  |  | x  |
adjustment terms | x | x | | x
AIC adjustment selection | x | x | 
all possible model selection | x |
individual level covariates | x |  | | x 
transect level covariates | x |  | x | x
monotonicity constraints | x |  | | x
objects are in clusters (group data) | | x | x | x
left truncation | x  | x | | x
abundance estimation | x | x | x | x
density estimation | x | x | x | x
double observer |  | x | x | x
user-defined likelihood functions | | x | | 
[``dsm``](http://github.com/dill/dsm) compatability | x | | | x



## Example analysis

From the examples in ``Distance``

```
  library(Distance)
  # Golf tee data
  data(book.tee.data)
  # just take the data from observer 1
  tee.data<-book.tee.data$book.tee.dataframe[book.tee.data$book.tee.dataframe$observer==1,]
  # run the analysis, selecting number of adjustments by AIC
  # but constraining for monotonicity
  ds.model<-ds(tee.data,4,monotonicity="strict")
  # usual R functions
  summary(ds.model)
  plot(ds.model)
```

## Coming soon

The aim is for ``Distance`` to include most of the functionality of ``mrds``. If there is a particular feature that you would like to see please use the \Issues\ tab at the top of the page. 



## References

Buckland, S.T., Anderson, D.R., Burnham, K.P., Laake, J.L., Borchers, D.L., and Thomas, L. (2001). Distance Sampling. Oxford University Press. Oxford, UK.

Buckland, S.T., Anderson, D.R., Burnham, K.P., Laake, J.L., Borchers, D.L., and Thomas, L. (2004). Advanced Distance Sampling. Oxford University Press. Oxford, UK.

Royle, J.A., Dawson, D.K, and Bates, S. Modeling Abundance Effects in Distance Sampling (2004). Ecology 85(6) pp. 1591-1597

