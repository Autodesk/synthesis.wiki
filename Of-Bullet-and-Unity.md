* [Home](https://github.com/Autodesk/synthesis/wiki/Bullet-OpenTK-Simulation-Documentation-2016)
  * Of Bullet and Unity

The unity project can, and has been, heavily referenced in the development of this project, as you will see if you look through both projects. The general architecture of both projects is similar, with differences only at the top and bottom of the composition hierarchy.

The difference at the top exists because unity runs in its own game engine, while ours is its own special snowflake. All of the tick, input, camera, and drawing logic is done ourselves. This doesn’t exist in the unity project because the unity environment hides this layer.
The difference at the lower levels (in terms of object composition) is due to the replacement of unity’s physx engine being replaced with bullet physics. These differences make themselves much more apparent, as the bullet library is built around being more classically object-oriented, with a proper type hierarchy, while unity works by adding generic components to things. This may not make sense now, but if you look through both of the projects, you’ll figure it out pretty quick.

Finally, Bullet physics focuses itself more around the mathematics and theory of the physics environment, while unity was made with practicality in mind. You will probably need to learn how transformation matrices and quaternions work, along with slightly more advanced math about vectors.