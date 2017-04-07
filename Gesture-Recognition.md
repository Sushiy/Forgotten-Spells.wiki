The Gesture Recognition has main two parts:
1. [Detecting a primitive shape](#detecting-a-primitive-shape)
2. [Interpreting the gesture drawn on the primitive shape](#primitivedetector-class)

# Detecting a primitive shape
All the classes in the `primitive` namespace are dedicated for the detecting of primitive shapes.
Planned primitives are:
* circle
* triangle
* rectangle

## PrimitiveDetector Class
Records the movement of a target (mouse, magic wand, hand) and stores points in a Fixed Size Queue. 