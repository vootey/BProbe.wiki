`ProbeGetPointList` returns the [`List`](https://reference.wolfram.com/language/ref/List.html) of already calculated points. A point is itself represented as a [`List`](https://reference.wolfram.com/language/ref/List.html) consisting of d numbers.

If for example [`ProbeScan`](ProbeScan) was not called before, the returned list is simply empty. The list is also always empty after calling [`ProbeReset`](ProbeReset) or [`ProbeInit`](ProbeInit).

This method admits no arguments nor options.


### Example

```Mathematica
<< BProbe`

t = PauliMatrix[{1,2,3}];
ProbeInit[t];
ProbeScan[2, 0.1, MinimalSurface->True];

(* save the already calculated list of points into the variable pl *)
pl = ProbeGetPointList[];

(* Create a 3D Plot consisting of the calculated points *)
ListPointPlot3D[pl, BoxRatios -> Automatic]
```
