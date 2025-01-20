`dagon:newton` extension provides built-in character controller that is very easy to use. For any Entity that represents your character's visual model, you can do the following:

```d
Entity eCharacter = addEntity();
eCharacter.position = Vector3f(0, 1, 0); // Start position will be taken into account by the controller
NewtonCharacterController character = eCharacter.makeCharacter(world, 1.8f, 0.45f, 80.0f);
```

`makeCharacter` takes the following parameters:
* `NewtonPhysicsWorld world` - the world object that the character should exist in;
* `float height` - height of the character in meters;
* `float radius` - radius of the character's bounding spheres in meters;
* `float mass` - mass of the character in kg.

It is advisable to construct the world in such a way that these values closely match the real world.

The character's collision shape is composed of two bounding spheres one on top of another. They are automatically placed to match given height, so it is not recommended to set the radius substantially larger than 1/2 of the height. Recommended radius is 0.4-0.5 for a normal human height 1.6-1.8.

The origin of the controlled entity matches character's feet point.
