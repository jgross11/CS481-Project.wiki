First, at the top of ObjectIDs.js, create a constant under the comment "Constants for IDs of Chemicals". Give it a descriptive name for the chemical.

Next, also in ObjectIDs.js, update idToChemical, add a new switch case for the new constant, and create the appropriate Chemical.

Last, update Chemical.getID in Chemical.js, returning the appropriate constant based on the chemical's equation.