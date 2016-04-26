# IEP 1 - Enhanced indexing

## Background

Currently, to select a subset of a Cube based on coordinate values we use something like:
```python
cube.extract(iris.Constraint(realization=3,
                             model_level_number=[1, 5],
                             latitude=lambda cell: 40 <= cell <= 60))
```
The issues with this form of indexing include:
* It uses a completely different syntax to position-based indexing, e.g. `cube[4, 0:6]`.
* It uses a completely different syntax to pandas and xarray value-based indexing, e.g. `df[4, 0:6]`.
* It is long-winded.

Similarly, to select a subset of a Cube using positional indices but where the dimension is unknown requires code akin to:
```python
key = [slice(None)] * cube.ndim
key[cube.coord_dims('model_level_number')[0]] = slice(3, 9, 2)
cube[tuple(key)]
```

The only form of indexing that is well supported is indexing by position where the dimension is known:
```python
cube[4, 0:6, 30:]
```

## Proposal

Provide pandas-style indexing helpers on the Cube to extend support to all permutations of positional vs. named dimensions and positional vs. coordinate-value based selection.
```python
# Dimensions/coordinates by name, index by position
cube.iloc(time=0, height=[0, 1])  # pandas style
cube.isel(time=0, height=[0, 1])  # xarray style

# Coordinates by position, index by value
cube.loc[3, [1, 5], 40:60]

# Coordinates by name, index by value
cube.loc[dict(realization=3, model_level_number=[1, 5], latitude=40:60)]  # xarray
cube.loc(realization=3, model_level_number=[1, 5], latitude=40:60)
cube.sel(realization=3, model_level_number=[1, 5], latitude=40:60)  # xarray
```
### TODO
* Consistent terminology
* `coord.name()` vs. `var_name` vs. "dimension name"?
* Names that aren't valid Python identifiers
* Inclusive vs. exclusive
 * Default: Inclusive? (as for pandas & xarray)
 * Use boolean otherwise.
* Multi-dimensional coordinates
* Non-orthogonal coordinates
* Bounds
* Boolean array indexing
* Lambdas?
* What to do about constrained loading?
* Relationship to [iris.cube.Cube.intersection](http://scitools.org.uk/iris/docs/v1.9.2/iris/iris/cube.html#iris.cube.Cube.intersection)?
* Relationship to interpolation (especially nearest-neighbour)?
 * e.g. What to do about values that don't exist?
  * pandas throws a KeyError
  * xarray supports (several) nearest-neighbour schemes via [`data.sel()`](http://xarray.pydata.org/en/stable/indexing.html#nearest-neighbor-lookups)
  * Apparently [holoviews](http://holoviews.org/) does nearest-neighbour interpolation.

## References
1. Iris
 * [iris.Constraint](http://scitools.org.uk/iris/docs/v1.9.2/iris/iris.html#iris.Constraint)
 * [Subsetting a cube](http://scitools.org.uk/iris/docs/v1.9.2/userguide/subsetting_a_cube.html)
2. [pandas indexing](http://pandas.pydata.org/pandas-docs/stable/indexing.html)
3. [xarray indexing](http://xarray.pydata.org/en/stable/indexing.html)
4. [PEP 472 - Support for indexing with keyword arguments](http://legacy.python.org/dev/peps/pep-0472/)