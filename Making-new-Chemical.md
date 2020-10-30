First, at the top of ObjectIDs.js, create a constant under the comment "Constants for indexing chemicals". Give it a descriptive name for the chemical.

Next, also in ObjectIDs.js, update idToChemical, add a new switch case for the new constant, and create the appropriate Chemical.

If the chemical should also appear in the test database by default, add it to the initTestChemProperties function in ObjectIDs.js, using either makeElement or makeCompound, depending on if the new chemical is an element or a compound. See the comments for those methods for required parameters.