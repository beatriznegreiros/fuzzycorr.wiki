## class FuzzyComparison

### Instantiate an object of the class
To create an object of the class FuzzyComparison, instantiate it as ``FuzzyComparison(rasterA, rasterB, project_dir, neigh, halving_distance)``
- ``rasterA`` and ``rasterB``: raster maps to be compared, must be ``.tif`` files
- ``project_dir``: strig; the directory where your project is found; the results will be saved automatically inside it.
- ``neigh``: integer, number of cells to be considered in the neighborhood radius; default is 4.
- ``halving_distance``: integer, distance in cells to which the membership function decays to its half; default is 2.

### Functionalities
- ``fuzzy_numerical(comparison_name, map_of_comparison)``: compares a pair of raster maps using fuzzy numerical spatial comparison.
   - ``comparison_name``: string, name of the comparison
   - ``map_of_comparison``: boolean, create a map of comparison in the project directory if True; default is True.

- ``fuzzy_rmse(comparison_name, map_of_comparison)``: compares a pair of raster maps using fuzzy root mean square error as spatial comparison
   - ``comparison_name``: string, name of the comparison
   - ``param map_of_comparison``: boolean, create map of local squared errors (in the project directory) if True; default is True

