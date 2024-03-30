# Structure

There is no data that is saved in memory. Instead we create a tree of necessary attributes that will provide the structure to access data.

## GlobalHead

To create a `GlobalHead` we need to know a couple things:

1. The data directory where snapshot files are saved
2. The base for the naming of the snapshot files
3. Total number of snapshots (`nSnap`)
4. Total number of boxes (I call processes boxes) (`nBoxes`)
5. Whether particle data was saved
6. Whether dual-energy formalism was used
7. Whether the cosmology type was used
8. Whether the old (pre-Cholla v3.0.0) data naming format was used
9. The snapshot at which to set global variables

Using this information, we create a tree that follows the following diagram

![Tree Data Structure](tree_diagram.png)

`GlobalHead` holds an ordered list of size `nSnap` that represents its `SnapHead` children. Each `SnapHead` has its own `DataHead` child. Each `DataHead` holds two children: `ChollaHydroHead` and `ChollaParticleHead`.

Each `ChollaHydroHead` holds an ordered list of size `nBoxes` that represents its `ChollaHydroBoxHead` children. Likewise for `ChollaParticleHead`.

The idea behind having a tree design is to create a lightweight `ChollaHydroBoxHead` object that will hold three important pieces of information:

1. `nBox` - the integer index that identifies this box
2. `offset` - the cell offset from the origin
3. `local_dims` - the dimensions of this box

`ChollaParticleBoxHead` will also hold the number of particles within the box.

Going one step above to its parent class, `ChollaHydroHead` will hold the ordered list representing its `ChollaHydroBoxHead` children as well as the global dimensions of the entire simulation box. `ChollaParticleHead` is the same, while also holding the total number of particles in the entire simulation. Each `ChollaHydroBoxHead` and `ChollaParticleHead` also include methods to check whether a requested key is an expected key for its data type.

`ChollaDataHead` holds the `ChollaHydroHead` and `ChollaParticleHead` objects, as well as whether the old data saving format is used, and the number of boxes used.

`ChollaSnapHead` will hold a `ChollaDataHead` as well as information regarding the timing of this snapshot with respect to the simulation run. It will hold:

1. the snapshot number
2. time and change in time in code units
3. redshift and scale factor (if cosmology was used)

Lastly, `ChollaGlobalHead` holds information related to the entire simulation box, including:

1. Total number of snapshots
2. Unit values to convert from code units to cgs values
3. Box dimensions, domain, dx
4. Ratio of specific heats
5. $H_0$, $\Omega_{\Lambda}$, $\Omega_{b}$ (if cosmology was used)
6. Particle mass (if particle data was saved)

Each `Head` object will hold methods to set its head as well as its children's heads.
