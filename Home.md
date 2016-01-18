## What is `BProbe`?

`BProbe` is a [Wolfram Mathematica](https://www.wolfram.com/mathematica/) package. It is the implementation of an algorithm which rasterizes the semi-classical limit of a fuzzy brane described by a set of matrices. The underlying theory is not described in this document, and for a comprehensive treatment is referred to TODO-paper.


## Installation & Getting Started

How to install and use this package is described in [Installation & Getting-Started](Installation-&-Getting-Started).


## How to use this package

The methods constituting this package can be divided into three categories:

* Initialization
	* [`ProbeInit`](ProbeInit) ([arguments](ProbeInit#arguments), [options](ProbeInit#options), [example](ProbeInit#example))
* Scanning
	* [`ProbeScan`](ProbeScan) ([options](ProbeScan#options), [example](ProbeScan#example))
	* [`ProbeReset`](ProbeReset) ([options](ProbeReset#options), [example](ProbeReset#example))
	* [`ProbeGetPoints`](ProbeGetPoints) ([example](ProbeGetPoints#example))
	* [`ProbeGetTangentspaces`](ProbeGetTangentspaces) ([example](ProbeGetTangentspaces#example))
* Helper functions
	* [`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy) ([arguments](ProbeGetGroundstateEnergy#arguments), [example](ProbeGetGroundstateEnergy#example))
	* [`ProbeGetEnergies`](ProbeGetEnergies) ([arguments](ProbeGetEnergies#arguments), [example](ProbeGetEnergies#example))
	* [`ProbeGetGroundstate`](ProbeGetGroundstate) ([arguments](ProbeGetGroundstate#arguments), [example](ProbeGetGroundstate#example))
	* [`ProbeGetGroundstates`](ProbeGetGroundstates) ([arguments](ProbeGetGroundstates#arguments), [example](ProbeGetGroundstates#example))
	* [`ProbeGetExpectedLocation`](ProbeGetExpectedLocation) ([arguments](ProbeGetExpectedLocation#arguments), [example](ProbeGetExpectedLocation#example))
	* [`MatrixRepSU2`](MatrixRepSU2) ([arguments](MatrixRepSU2#arguments), [example](MatrixRepSU2#example))
	* [`MatrixRepSU3`](MatrixRepSU3) ([arguments](MatrixRepSU3#arguments), [example](MatrixRepSU3#example))

The method [`ProbeScan`](ProbeScan) is central. It implements the algorithm to rasterize the semi-classical limit of the brane configuration defined by a set of matrices as submanifold of the target space ![](http://mathurl.com/jswxa39.png). After scanning, the coordinates of the collected points can be retrieved with the method [`ProbeGetPoints`](ProbeGetPoints). Information about their tangent spaces is given by [`ProbeGetTangentspaces`](ProbeGetTangentspaces).

The methods [`ProbeGetGroundstateEnergy`](ProbeGetGroundstateEnergy), [`ProbeGetEnergies`](ProbeGetEnergies), [`ProbeGetGroundstate`](ProbeGetGroundstate), [`ProbeGetGroundstates`](ProbeGetGroundstates) and [`ProbeGetExpectedLocation`](ProbeGetExpectedLocation) are helper functions which have nothing to do with the actual scanning procedure. However, they can be used to get specific information of certain points in the target space ![](http://mathurl.com/jswxa39.png).

Before the methods with the `Probe` prefix can be used, the package has to be initialized by calling the method [`ProbeInit`](ProbeInit).

In addition, this package provides matrix representations of SU(2) and SU(3) through the methods [`MatrixRepSU2`](MatrixRepSU2) and [`MatrixRepSU3`](MatrixRepSU3) for convenience, since they exhibit a class of more or less well known fuzzy branes.

For a detailed description of the methods and examples please visit the associated Wiki-pages. They are accompanied with small examples. For larger examples, see the [Examples](#examples)-section.


## Examples

### Fuzzy Sphere

See the attached [Wolfram Mathematica notebook](fuzzy_sphere.nb).