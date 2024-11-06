The Gaussian distribution was implemented by means of the command
```
truncLCdist::truncLCdistoptions(
  norm.continuous=T,
  norm.m=function(mean = 0, sd = 1) mean,
  norm.d=Rmpfr::dnorm,
  norm.p=Rmpfr::pnorm,
  norm.q=qnorm,
  norm.dld=function(x, mean = 0, sd = 1) (mean - x)/sd^2
)
```
Custom distributions can be added by providing the required `.continuous`, `.m`, `.d`, `.p`, `.q` functions.

With continuous distributions, it is recommended to add also a `.dld` function for `d log f(x)`.

* The `.d` function requires a logarithmic version that activates with the option `log=T`.
* The `.p` function requires a logarithmic version that activates with the option `log.p=T`.
* All the functions must be parameterized consistently.