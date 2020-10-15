# **Chemical**

Currently, all Chemicals only act as colored liquid, and as a place holder for real chemistry, when Chemicals interact, they change color. The code is set up to allow for new behavior to be implemented.

# **Model**

Chemicals currently hold mass, temperature, texture, concentration, matterState, and equation.

Concentration, temperature, and matterState are currently unused, but are set up for use.

All textures are currently assumed to be a list of 3 integers, each in the range [0-255], for the rgb color values of the Chemicals. Once real Chemicals are introduced, this texture should also be able to be an image.

The behavior of equation is currently not properly implemented, and is currently used as a placeholder for IDs.

**getID**

This should return the specific ID of the Chemical, which likely will be based on the equation. Currently, only 3 example Chemicals have IDs, though Chemicals can have any attributes. These IDs are primarily used for sending chemicals to the database. This method represents all of the Chemicals which can be stored in the database.

# **Controller**

The Controller, i.e. ChemicalController2D contains exactly one Chemical.

For information on idToFunc and funcToId, see ExperimentObject.

**Combine**

This method is where Chemicals interact with each other. Currently, it combines the two masses of a Chemical together, and mixes the colors based on the relative amount of mass in each chemical. For example, if 100 units of a pure red Chemical are combined with 10 units of a pure white Chemical, then the resulting Combined Chemical will be mostly red, but somewhat approaching pink. The resulting Chemical is stored in the Chemical of the Controller which called combine().