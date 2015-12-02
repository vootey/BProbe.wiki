# What is `BProbe`?

`BProbe` is a [Wolfram Mathematica](https://www.wolfram.com/mathematica/) package. It is the implementation of an algorithm which rasterizes the semi-classical limit of a fuzzy brane described by a set of matrices. The underlying theory is not described in this document, and for a comprehensive treatment is referred to TODO-paper.


# Installation & Getting Started

How to install and use this package is described in [Installation & Getting-Started](Installation-&-Getting-Started).


# How to use this package

The methods constituting this package can be divided into three categories:

* Initialization
	* [`ProbeInit`](ProbeInit) ([arguments](ProbeInit#arguments), [options](ProbeInit#options), [example](ProbeInit#example))
* Scanning
	* `ProbeScan`
	* `ProbeReset`
	* `ProbeGetPointList`
* Helper functions
	* `ProbeGetMinEigenvalue`
	* `ProbeGetEigenvalues`
	* `ProbeGetState`

The method `ProbeScan` is central. It implements the algorithm to rasterize the semi-classical limit of the brane configuration defined by a set of matrices as submanifold of the target space ![](http://mathurl.com/jswxa39.png). After scanning, the collected points can be retrieved with the method `ProbeGetPointList`.

The methods `ProbeGetMinEigenvalue`, `ProbeGetEigenvalues` and `ProbeGetState` are helper functions which have nothing to do with the actual scanning procedure. However, they can be used to get specific information of certain points in the target space ![](http://mathurl.com/jswxa39.png).

Before the above mentioned methods can be used, the package has to be initialized by calling the method [`ProbeInit`](ProbeInit).

For a detailed description of the methods please visit the associated Wiki-pages. They are accompanied with small examples. For larger real-world examples, see the [Examples](#examples)-section.


# Examples

TODO