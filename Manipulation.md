# Manipulation

Now that we know how to grab and return some data from files, how can we manipulate the raw data to something we would like to look at?

## Cookbooks

We have two modules that serve as recipes to manipulate the saved data: `ChollaCalculator` and `ChollaAnalysis`.

`ChollaCalculator` directly interacts with the primitive data saved, while `ChollaAnalysis` uses the outputs from different calculator functions.

A `ChollaCalculator` object is initialized with the dimensions of the dataset that we're working with, which could be either one box or the entire simulation box. It holds a method that will initialize an empty array of that dimension size filled with zeroes.

There are 6 ingredients saved in hydro data files:

1. Density
2. Energy
3. Momentum - x
4. Momentum - y
5. Momentum - z
6. Gas Energy (if dual energy formalism is used)

There are 8 ingredients saved in particle data files:

1. Particle ID
2. Cloud-in-Cell density
3. Position - x
4. Position - y
5. Position - z
6. Velocity - x
7. Velocity - y
8. Velocity - z

Using these ingredients, we currently have methods that will return

1. Hydro Velocity-x
2. Hydro Velocity-y
3. Hydro Velocity-z
4. Hydro Velocity magnitude
5. Pressure (with and without dual energy formalism)
6. Specific internal energy (with and without dual energy formalism)
7. Gas temperature $T_b$
8. Hydro Overdensity $\bar{\rho} = \rho / \rho_m$ (where $\rho_m$ is median of the density)
9. Hydro density projection along some axis

With these calculator functions, we currently have methods that will return

1. Cosmological phase space ($T_b - \bar{\rho}$)


## Cooking

Sounds great! Now how do we actually use these recipes on a specific set of data?

We create a `ChollaSnapCalc` object using a `ChollaSnapHead`, which internally creates a `ChollaSnap` object as an attribute. The `ChollaSnap` attribute can handle all of the reaching for the data, while methods within `ChollaSnapCalc` handle what are the arguments passed into the `ChollaCalculator` attribute also created.

Currently we have 8 get methods:

1. `get_vmag`
2. `get_pressure`
3. `get_intenergy`
4. `get_gastemp`
5. `get_overdensity`
6. `get_xprojection`
7. `get_yprojection`
8. `get_zprojection`

Each of these methods have two different versions that leverage `ChollaSnap`'s ability to either request data for the entire simulation box or a specific box number.

We initialize a `ChollaSnapAnalysis` object also using a `ChollaSnapHead` which will create a `ChollaSnapCalc` object as an attribute and an `ChollaAnalysis` object as an attribute. We currently have a method to return the temperature-density phase space.
