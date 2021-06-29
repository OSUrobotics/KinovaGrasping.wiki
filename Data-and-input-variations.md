# Input Variations

## Shapes


## Sizes


## Orientations
The hand orientations are composed of normal (0 deg. rotation), slanted (45 deg. rotation), and top (90 deg. rotation) to adapt the grasping strategy to handle diverse hand positions as shown in the figure below.
 

## Hand Orientation Variation (HOV)
> Variation in the pose of the object for each hand orientation (normal, rotated, top) by (+/- 5  degrees), w.r.t. the palm

### HOV hand-object pose dataset generation:
1. Move the object within the graspable region of the hand
2. Rotate the hand relative to the object (±5 degrees)
3. Check each location to ensure no collision between the hand and object