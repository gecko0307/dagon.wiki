`baseColorFactor`/`baseColorTexture` - also called diffuse color or albedo. Defines a color of a surface. The alpha channel defines surface transparency for alpha-blended and alpha-clipped materials.

`emission` - self-illumination color.

`energy` - self-illumination brightness.

`roughnessFactor` - roughness of a surface.

`metallicFactor` - metallicity of a surface.

`roughnessMetallicTexture` - combined roughness-metallic texture. Metallicity should be in `R` channel, roughness in `G` channel, as per glTF 2.0 specification. `B` and `A` channels are ingnored, but preserved for future use.

`normal` - per-pixel normal of a surface in tangent space.

`height` - per-pixel height of a surface. When using parallax mapping, it is used to displace texture coordinates and give a surface more bumpy look.

`parallax` - parallax mapping method: 
* `ParallaxNone` (0) - parallax mapping turned off
* `ParallaxSimple` (1) - simple parallax mapping based on eye vector
* `ParallaxOcclusionMapping` (2) - parallax occlusion mapping