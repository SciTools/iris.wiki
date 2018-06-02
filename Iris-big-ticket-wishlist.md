A place to plan significant changes to the Iris API...

## Current problems

* Datasets. Iris lacks a well-defined dataset concept. [CF-]netCDF and FieldsFiles contain per-file information that spans multiple phenomena. This has resulted in heuristics to map between per-phenomenon and per-file metadata. (E.g. the "title" attribute in a CF-netCDF file.)
* ~"Naked" grids. Iris lacks an independent grid concept. It can be approximated using a Cube with a lazy payload, but has been shown not to be intuitive.~ Implemented in https://github.com/SciTools/iris/pull/3026
* Staggered grids. Iris lacks a representation and understanding of staggered grids.
* Aggregators. 
  * Bleed-thru of kwargs from the API through to the aggregator. Aim for regrid scheme approach?
  * Unification of collapsing, aggregating and rolling window type operations.
* Aux factories.
  * Not possible to change the units of the derived coordinate directly. Require to change the units of the dependencies and the factory units. Not nice.

### Problems/deficiences
* Curvilinear grids. [Constraints](http://nbviewer.ipython.org/gist/ocefpaf/1e0589c9c977f6ae639b) and [Cube.intersection()](http://nbviewer.ipython.org/gist/rhattersley/ec532c0d5059ad8c84b2) do not work with multi-dimensional coordinates.