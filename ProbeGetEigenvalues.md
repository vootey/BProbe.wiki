`ProbeGetEigenvalues` is similar to [`ProbeGetMinEigenvalue`](ProbeGetMinEigenvalue). The difference is, it does not only return the minimal eigenvalue, but all eigenvalues of the (Laplace-/Dirac-) operator in question.

This method admits no options.

### Arguments

`ProbeGetEigenvalues` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`point` | A point in the target space ![](http://mathurl.com/jswxa39.png), which must be represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) of d numbers.


### Example

```Mathematica
<< BProbe`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];

(* prints out the eigenvalues of the (Laplace-/Dirac-) operator *)
(* in question at the point {1,0,0} *)
Print[ ProbeGetEigenvalues[{1,0,0}] ];
```