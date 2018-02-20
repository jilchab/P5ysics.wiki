# Transform

Accessor for position, rotation, scale and parent transform.

### Navigate this page:
1. [Properties](##properties)
1. [Methods](##methods)

## Properties
`(p5.Vector) position`

The local position of the GameObject

`(float) rotation`

The local angle of the GameObject

`(p5.Vector) scale`

The local scale of the GameObject

`(Transform) parent`

The parent transform of the GameObject

`(Transform[]) children`

The array of child transforms of the GameObject

`(Transform) toWorldSpace (read only)` 

Return a transform with the world position, rotation and scale of the GameObject

## Methods

`Translate(p5.Vector v)`

`Translate(float x, float y)`

Translate the GameObject

`Rotate(float angle)`

Rotate the GameObject with angle in degree

`Scale(p5.Vector v)`

`Scale(float x, float y)`

Scale the GameObject