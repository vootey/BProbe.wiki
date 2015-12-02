`ProbeReset` resets the package in a way, so that the [`ProbeScan`](ProbeScan) starts a completely new calculation. After the initialization of the package with [`ProbeInit`](ProbeInit), a call of `ProbeReset` is not necessary.

Additionally it is possible to set a new starting point via [StartingPoint](#options).


### Options

`ProbeReset` admits the following options:

Options | Description
:------:|:------------
`StartingPoint` | Under some circumstances it might make sense to use different starting points than the automatically determined one. In this case the user can specify a point in ![](http://mathurl.com/plpn9q4.png) via a [`List`](https://reference.wolfram.com/language/ref/List.html) of m values. | `StartingPoint->{0.1,0.2,5.}`