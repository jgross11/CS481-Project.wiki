# **Creation**

Lets say we are making equipment Pencil.

First, create a file Pencil.js. This should be placed in the ExperimentObjects directory, or ExperimentObjects/.

Second, inside Pencil.js create two classes, Pencil and PencilController2D as follows:
Note, if Pencil is a sub class of a different object than EquipmentObject, it should extend that object.
```
class Pencil extends EquipmentObject{
}
class PencilController2D extends EquipmentObjectController2D{
}
```
