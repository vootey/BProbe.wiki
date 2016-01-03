`ProbeGetMinEigenvalue` returns the smallest eigenvalue (with respect to the modulus) of the (Laplace-/Dirac-) operator in question for a given point p in ![](http://mathurl.com/jswxa39.png) (as argument). 

This method admits no options.


### Arguments

`ProbeGetMinEigenvalue` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`point` | A point in the target space ![](http://mathurl.com/jswxa39.png), which must be represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) of d numbers.


### Example

```Mathematica
<< BProbe`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];

(* prints out smallest eigenvalue of the (Laplace-/Dirac-) operator *)
(* in question at the point {1,0,0} *)
Print[ ProbeGetMinEigenvalue[{1,0,0}] ];
```