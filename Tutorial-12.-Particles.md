Particles are a set of small, same-shaped objects whos movement is ruled by simple dynamics laws and random factors of varying magnitude. They are useful for simulating fire, smoke, dust, explosions, fireworks, water splashes, etc. By default particles in Dagon are billboards (camera-oriented quads), but you can use any Entity as a particle. Billboard particles can be soft (gradually blended with underlying environment based on depth distance to avoid ugly clipping) and shaded (using procedural or user-defined normal map). Particles can also drop shadows, which can be partially transparent using alpha cutout.

Warning: particles module is currently actively developed, so API may change.

To create a particle system, attach `ParticleSystem` modifier to your entity:
```d
auto particles = createEntity3D();
auto particleSystem = New!ParticleSystem(particles, 50);
```
