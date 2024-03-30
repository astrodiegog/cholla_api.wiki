# Future Development

## How to Include New Calculations

Currently we have a limited set of calculations and analyses available. How do we create new functions?

Let's say we want to create a new function that will return the kinetic energy.

First we create the recipe within `ChollaCalculator`. We add the following function as a new method

```
def kinetic_energy(self, density, mom_x, mom_y, mom_z):
    '''
    Calculate the kinetic energy

    Args:
        density (arr): hydrodynamic mass density
        mom_x (arr): x-momentum density
        mom_y (arr): y-momentum density
        mom_z (arr): z-momentum density
    Returns:
        (arr): array that will hold data
    '''
    assert np.array_equal(density.shape, self.dims)
    assert np.array_equal(mom_x.shape, self.dims)
    assert np.array_equal(mom_y.shape, self.dims)
    assert np.array_equal(mom_z.shape, self.dims)

    # initialize array with dims shape
    arr = self.create_arr()

    arr[:] = (0.5)*density*self.velmag(density, mom_x, mom_y, mom_z)**2

    return arr
```

Next, we apply the recipe using our two loading data functions. We add the following new methods to `ChollaSnapCalc`

```
def get_KE(self, namebase, dataDir, nBoxes=None):
    '''
    Calculate the Kinetic Energy for the entire sim box
    
    Args:
        namebase (str): middle string for data file names
        dataDir (str): path to the data directory
        nBoxes (list): (optional) list of boxes to load, default is all
    Returns:
        (arr): array of the KE
    '''
    
    return self.Calc.kinetic_energy(self.Snap.get_hydrodata(namebase, dataDir, 
                                                    "density", nBoxes),
                            self.Snap.get_hydrodata(namebase, dataDir, 
                                                    "momentum_x", nBoxes),
                            self.Snap.get_hydrodata(namebase, dataDir, 
                                                    "momentum_y", nBoxes),
                            self.Snap.get_hydrodata(namebase, dataDir, 
                                                    "momentum_z", nBoxes))


def get_KE_box(self, namebase, dataDir, nBox):
    '''
    Calculate the Kinetic Energy for a box
    
    Args:
        namebase (str): middle string for data file names
        dataDir (str): path to the data directory
        nBoxes (list): (optional) list of boxes to load, default is all
    Returns:
        (arr): array of the KE
    '''

    HydroBoxHead = self.Snap.head.DataHead.HydroHead.HydroBoxHeads[nBox]
        
    # ensure HydroBoxHead has local_dims before creating new calculator
    assert HydroBoxHead.head_set
    
    newCalc = ChollaCalculator(HydroBoxHead.local_dims)
    
    return newCalc.kinetic_energy(self.Snap.get_hydrodata_box(namebase, dataDir, 
                                                    "density", nBox),
                            self.Snap.get_hydrodata_box(namebase, dataDir, 
                                                    "momentum_x", nBox),
                            self.Snap.get_hydrodata_box(namebase, dataDir, 
                                                    "momentum_y", nBox),
                            self.Snap.get_hydrodata_box(namebase, dataDir, 
                                                    "momentum_z", nBox))
```

Boom! We have created the ability to calculate the kinetic energy with this API structure. The same structure follows for adding a new analysis.

To see some examples on how to use the API objects and the different arguments, checkout the example jupyter notebooks!


## Near Term Goals

Currently, we have two ways of loading in data:

1. Create an array of size of the entire simulation. Place in data from either all data boxes or a list of boxes.
2. Create an array of size of a box and place in data from that one box

I would like to implement a similar feature to Dr. Bruno Villaseñor's subvolume loading function found [here](https://github.com/cholla-hydro/cholla/pull/383/files#diff-5ceb577e1808462d0e71e13412e822570b2ac223d3cb607b1c5d0856b95f5899). Instead of inputting a list of box numbers or a specific box number, this type of data loading will take in a tuple of shape (3,2) that will serve as the bounding domain of a subvolume to load. This shouldn't be difficult to implement in principle, and Bruno has provided a great layout on how to do it as well.

## Long Term Goals

Create calculations and analyses functions for an entire simulation as a function of time.
