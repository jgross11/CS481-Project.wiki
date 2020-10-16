# **Model**

The generic Equipment model mostly keeps track of position and size for displaying and interacting on screen.

It stores position and size as lists. Do not directly access these fields, instead use the methods in the Controller, for example, x(), y(), width(), and height().

# **Controller**

Mostly handles movement and positioning of the model. The majority of the functionality of Equipment will be implemented in sub classes of Equipment.