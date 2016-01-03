`ProbeGetGroundstate` is similar to [`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy). The difference is, it does not return the minimal eigenvalue itself, but the eigenvector corresponding to this eigenvalue. Hence this vector can be viewed as coherent state localized at the given point.

This method admits no options.


### Arguments

`ProbeGetGroundstateEnergy` has the following (non-optional) arguments:

Argument | Description
:-------:|:-----------
`point` | A point in the target space ![](http://mathurl.com/jswxa39.png), which must be represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) of d numbers.


### Examples

```Mathematica
<< BProbe`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];

ProbeScan[2, 0.1, MinimalSurface->True];

pl = ProbeGetPointList[]; (* fetch calculated points into pl *)

(* retrieve all coherent states corresponding to the calculated *)
(* rasterized manifold given by a list of points *)
cstates = ProbeGetGroundstate[#]& /@ pl;
```