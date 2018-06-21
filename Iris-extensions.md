A number of open-source tools have been developed that build upon Iris' functionality.
This wiki page is a non-definitive list of these, grouped by classification.

If a tool you know of isn't documented here, please open an issue to have it added. Please include the name, URL and ~10-20 word description.


## File format extensions

* **[iris-grib](https://github.com/SciTools/iris-grib)** - Enables ``iris.load`` to interpret GRIB files

## Data retrieval

* **[iris-sample-data](https://github.com/SciTools/iris-sample-data)** - a collection of data used by Iris' docs
* **[IRData](http://brohan.org/IRData/)** - tools for accessing reanalysis data

## Algorithmic
* **[eofs](http://ajdawson.github.io/eofs/)** - EOF analysis of spatial-temporal data
* **[windspharm](http://ajdawson.github.io/windspharm/)** - a package for performing computations on global wind fields in spherical geometry

## Tools developed for Iris

A number of tools have been developed in order to improve the overall experience of Iris. These are mostly (optional) dependencies of Iris, rather than extensions of Iris themselves:

* **[cartopy](https://github.com/SciTools/cartopy)** - a cartographic python library with matplotlib support 
* **[cf-units](https://github.com/SciTools/cf-units)** - Units of measure as required by the Climate and Forecast (CF) metadata conventions
* **[mule](https://github.com/SciTools/mule)** - (an evolution of iris.experimental.um) Unified Model Fields File interface
* **[nc-time-axis](https://github.com/SciTools/nc-time-axis)** - non-gregorian datetimes in matplotlib based on the cftime package


## Proprietary  extensions

Whilst these extensions aren't open source, they are useful to know about - many of them are only proprietary because there hasn't been sufficient demand to release them under an open license. The Iris mailing list is the place to discuss these. Adding new packages to this list requires a post on the Iris mailing list giving a brief abstract/description of the package, as well as a quick rationale for the proprietary license (even if it is "didn't think about it").

* **ASCEND** - Met Office - **ascend.shape**: Seamless interaction between Iris cube and Shapely geometric objects.

