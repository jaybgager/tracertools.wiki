## What Are Quaternions
When attempting to describe an object's rotation in 3 dimensions using math, [several different approaches](https://www.mattkeeter.com/projects/rotation/) exist, each with benefits and drawbacks. Neuroglancer uses tumbler-style rotation, and represents the angle of rotation using a type of 4-component vector called a [quaternion](https://en.wikipedia.org/wiki/Quaternion). Quaternions have advantages that help them avoid common problems with other representations of 3D rotation like [gimbal locking](https://en.wikipedia.org/wiki/Gimbal_lock) and keep rapid changes in movement smooth.

You don't need to know the [actual math](https://lucidar.me/en/quaternions/quaternions-rotations) that underlies them, but for the purposes of neuroglancer, the main thing to understand is that a quaternion encodes 2 pieces of information: the rotation of an object around an axis (sometimes called an "[Euler](https://en.wikipedia.org/wiki/Leonhard_Euler) axis"), and the rotation of that axis itself in the x, y, and z directions. In neuroglancer, the first 3 components of the quaternion represent the rotation of the axis in x, y, and z respectively. 

>[!Note]
This isn't true of all systems that use quaternions. Many instead represent the axis xyz rotation using the **last** 3 components, with the first component used to describe the rotation around the axis. If you're working with quaternions outside neuroglancer, make sure you check what scheme your system uses!

Because of how the math works, the rate of change of each component of a quaternion doesn't scale evenly. That is, a rotation around the X axis of 0.5 isn't half as much as a rotation of 1.0. 

For example, rotating the view from the default starting position of [0, 0, 0, 1] where the positive Z axis (blue compass line) points directly away from the camera to a position 180 degrees around the X axis (red compass line) where the positive Z axis (blue compass line) points directly towards the camera would be represented by [1, 0, 0, 0]. Technically [-1, 0, 0, 0] would work as well, since both represent rotations of 180 degrees around the X axis in opposite directions, which result in the same final position. 

However, a rotation from [0, 0, 0, 1] of 90 degrees instead - so that the positive Z axis points directly downward - would be represented by [0.7071067811865475, 0, 0, 0.7071067811865475].

The 4th component of the quaternion represents the rotation of the view around the axis created by the first 3 components. As with the other components, trying to get an intuitive feel for how this number affects the actual rotation is difficult because of the way the math works. 

The important thing to be aware of for the purpose of neuroglancer is that all 4 components must be normalized to one another so that they represent the same amounts of change using the same numbers. The [make_ng_link](https://github.com/jaybgager/tracertools/wiki/make_ng_link) function handles this automatically, but if you'd like to understand what it's doing, read the Normalizing Quaternions section below.

## Normalizing Quaternions
One of the requirements for a quaternion to be valid is that the square root of the sum of the squares of each of its components (a quality called its "norm") must be 1.0. If you pass an invalid quaternion, it can still be used, but it must be normalized first so that its norm is 1.0. For instance:

If you passed the values `[1, -2, 3, 5]` for the `angle_3d` argument, you can calculate the norm of this quaternion as:

`norm = √(1² + -2² + -3² + 5²)`

`norm = √(1 + 4 + 9 + 25)`

`norm = √(39)`

`norm = 0.025641026`

Since 0.025641026 doesn't equal 1.0, you need to normalize the quaternion by dividing each of its components by the norm. This gives you:

`[1 / 0.025641026, -2 / 0.025641026, 3 / 0.025641026, 5 / 0.025641026]`

which comes out to

`[0.16012815380508713, 0.32025630761017426, -0.48038446141526137, 0.8006407690254357]`

The process of normalization preserves the relative values of each component in relation to the others in terms of how much rotation they encode, but ensures that the norm of any two quaternions are both 1.0, allowing them to be multiplied together easily. 

This is important because it's how neuroglancer computes changes in rotation from one position to another - by multiplying the existing position's quaternion by another that represents the change in rotation to get a resulting quaternion that represents the amount of change from the initial starting position, allowing it to be easily exported as part of the state.