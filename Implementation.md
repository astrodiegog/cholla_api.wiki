# Implementation

With a `GlobalHead` already set, how can we use it to grab some data?

## ChollaBox Object

A `ChollaHydroBox` object is initialized with a `ChollaHydroBoxHead` and a snapshot number. Likewise for a `ChollaParticleBox` object.

Each of these box objects include three methods:

1. Get the file path to this box
2. Get a data key
3. Place data onto an array

## ChollaSnap Object

A `ChollaSnap` object is initialized with a `ChollaSnaphead`. This object holds four methods:

1. Get a requested hydro data key for the entire simulation box
2. Get a requested particle data key for the entire simulation box
3. Get a requested hydro data key for a specific box number
4. Get a requested particle data key for a specific box number

The two methods that grab data for the entire simulation box can take the optional parameter `nBoxes` to still initialize a data array of the entire simulation box, but only load a certain list of box numbers.

To use these methods, we need also the information related to the directory's path, the base of the file naming system, and whether the old format was used. All of these pieces of information are saved on `ChollaGlobalHead`

