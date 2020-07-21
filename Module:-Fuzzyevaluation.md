## class FuzzyComparison

### Instantiate an object of the class
To create an object of the class FuzzyComparison, instantiate it as ``FuzzyComparison(rasterA, rasterB, project_dir, neigh, halving_distance)``
- ``rasterA`` and ``rasterB``: raster maps to be compared, must be ``.tif`` files
- ``project_dir``: strig; the directory where your project is found; the results will be saved automatically inside it.
- ``neigh``: integer, number of cells to be considered in the neighborhood radius
- ``halving_distance``: integer, distance in cells to which the membership function decays to its half.


