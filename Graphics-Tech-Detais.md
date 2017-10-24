This is a brief description of Dagon's graphics tech.

Clustered Forward Shading
-------------------------
Dagon uses forward rendering and implements clustered shading, which is a state-of-the-art technique to render large numbers of dynamic lights in a forward pipeline. 

The main idea behind it is reducing the number of lights involved in a computation of a fragment's shading by organizing the light data in a clever way. A given portion of 3D space (the domain) is splitted up to a number of tiles (clusters). Currently Dagon splits the domain only along the world-space XZ plane (frustum-based solutions also exist, which use eye-space tiling). Any cluster can handle up to 32 lights. 

Actual light attributes (positions, colors, radii, etc) are stored in floating-point texture, an Nx4 table, where N is a maximum possible number of lights. To read lights in the shader, two additional buffers are used. The first is an index buffer, an 1D texture that stores light indices per cluster (the indices point to columns in aforementioned light attribute table). The second buffer is a slice buffer, a 2D texture, each pixel of which corresponds to a cluster and stores index buffer offset and a number of lights for that cluster. Offset and number of lights are packed into one 32-bit integer (so there are maximum 65535 clusters and 65535 lights per cluster, though the real situations will never come close to this theoretical limit - for example, Dagon uses 10000 clusters and 32 lights per cluster).

These two buffers are filled on the CPU side. For each point light, the engine selects clusters which are being affected by it (by detecting sphere-AABB intersection) and appends this light's index into the index buffer. For each cluster, an offset/size pair is calculated and written into the slice buffer. Then these buffers are uploaded to the video memory. 

The fragment shader then maps the world position of a fragment to a cluster via a slice buffer (because slice buffer is a texture, automatic nearest-neighbour interpolation is used for this, which makes cluster fetching pretty fast). This gives us an index buffer offset and a number of lights. Knowing them, we can then read light attibutes and compute shading as usual.

GPU part of this technique has very little overhead compared to classic per-object lights approach. CPU overhead  imposed by buffer updating code is much smaller comparing to classic approach (sorting all lights by distance for each object) - complexity of a CPU part is always O(n).

Of course, fixed nature of buffers imply that only a portion of the world can be affected by lights. A practical solution is to have cluster grid always centered to camera: this way you can have thousands of lights, but only nearest ones are taken into account. Distant lights that don't fit in the grid can be rendered as billboards.

The most serious drawback is limited radius of lights (e.g., all point lights treated as light volumes), which is more or less serious simplification of how light behaves in reality. Attenuation model for a light volume cannot be physically correct. Nevertheless, the visual effect is usually very convincing, and it's worth noting that deferred pipeline has the same restriction.

Spherical Area Lights
---------------------
Area lights are an interesting topic that is given much attention recently. They provide more realistic and physically correct approximation of real-world lights than traditional point light sources. An area light is a polygonal or volumetric shape that emits light from its surface. Such lights are useful to represent ball lamps, fluorescent tubes, LED panels, etc.

Dagon supports spherical area lights, which are easiest to implement and cheapest for real-time rendering. Spherical area lights can be seen as direct generalization of point lights. They have a position and a radius. For a given point on  a surface, instead of a vector to the center of the light, a vector to the closest point on a sphere is used to evaluate BRDF. Then the lighting is computed as usual using standard Blinn-Phong and Lambert models. 

Dagon's built-in clustered renderer treats all point lights as spherical area lights - if the light has zero radius, it becomes classic point light.

Cascaded shadow maps
--------------------
Cascaded shadow maps are the most popular technique to render plausible quality shadows at any distance from the viewer. Several shadow maps (cascades) are used with different projection sizes. First cascade covers a relatively small area in front of the viewer, so nearest shadows have the best quality. Next cascade cover larger area and hence is less detailed, and so on. Key point is that distant shadows occupy much less space on screen so that aliasing artifacts become negligible. The result is a smooth decrease of shadow detalization as the distance increases.

Dagon uses 3 cascades centered at the camera position. The engine doesn't transform them to fill the frustum - all cascade positions are the same, and projection sizes are constant. While frustum-oriented approach in principle has an advantage of covering entire visible scene, it won't allow rendering shadows from faraway objects at the backside from the camera. For instance, to have correct shadows from high buildings in the city large cascades should be extended far beyond the frustum. And this is actually what Dagon does.

Because cascades have the same resolution, Dagon passes them in one texture unit as an array texture of `sampler2DArrayShadow` sampler type. To access it in GLSL via `texture` function, you should use 4-vector XYZW where XY are texture coordinates, Z is a cascade index (0, 1 or 2), and W is a fragment depth (reference value). Look into `shadowLookup` function in standard shaders to learn how things work.