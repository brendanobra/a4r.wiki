# Movement 

This document attempts to specify high level design for movement of the robot "drive base" -i.e. the thing on the ground.  This is specified as a high level API which can then be decomposed into hardware specific APIs

#Assumptions

For the 1st iteration, this assumes that a drive base can move in 4 directions:
- Forwards
- Backwards
- Left
- Right
- Stop

In addition, there are combinations of the directions that are possible, namely
- Forward + right
- Forward + left
- Backward + right
- Backward + left
- Stop 

This also implies that for each (Forward, back
