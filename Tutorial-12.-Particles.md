Particles are a set of small, same-shaped objects whos movement is ruled by simple dynamics laws and random factors of varying influence. They are useful for simulating fire, smoke, dust, explosions, fireworks, water splashes, etc. By default particles in Dagon are billboards (camera-oriented quads), but you can use any Entity as a particle. Billboard particles can be soft (gradually blended with underlying environment based on depth distance to avoid ugly clipping). Particles also drop shadows, which can be partially transparent using alpha cutout.

**Warning: particles module is currently actively developed, so API may change.**

To create a particle system, attach `ParticleSystem` modifier to your entity:
```d
auto particles = createEntity3D();
auto particleSystem = New!ParticleSystem(particles, 50);
```
Particles will render poorly without a dedicated material, so create one:
```d
auto particleMatBackend = New!ParticleBackend(gbuffer, assetManager);
auto mParticles = createMaterial(particleMatBackend);
mParticles.diffuse = aTexParticle.texture;
mParticles.shadeless = true;
mParticles.depthWrite = false;
mParticles.blending = Transparent;
particleSystem.material = mParticles;
```
Particles can be shaded using procedural or user-defined normal map. Because they are blended objects, they can't use deferred shading and so are shaded using only sun light. To render shaded particles, set the following material properties:
```d
mParticles.shadeless = false;
mParticles.particleSphericalNormal = true;
```
`particleSphericalNormal` switches simple procedural normal map that treats billboard as a hemisphere. To get more interesting results, custom normal map can be used:
```d
mParticles.particleSphericalNormal = false;
mParticles.normal = aTexParticleNormal.texture;
```