A **projected texture** projects a texture as a dynamic light that affects the surfaces of brushes/models and (optionally) casts dynamic shadows. Mappers can place their own projected textures via the "env_projectedtexture" entity. [Click here for more information on projected textures in Source.](https://developer.valvesoftware.com/wiki/Env_projectedtexture)

---

Mapbase's projected textures are a mix of [Insolence's implementation of Alien Swarm projected textures](https://github.com/95Navigator/insolence-2013/commits/master), [City 17: Episode One's projected textures](https://github.com/KyleGospo/City-17-Episode-One-Source), [G-String's projected textures](https://github.com/Biohazard90/g-string_2013), [the VDC fixes](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes), and Mapbase's own improvements. Most work is intended to fix the bugs surrounding projected textures in Source 2013 and enhance their capabilities. They're also compatible with maps that preclude Mapbase.

Most of the work involved is based off of the Alien Swarm SDK, meaning env_projectedtextures use a lot of Alien Swarm I/O/KV and features, like the "Always Update" spawnflag. There's some other new features as well, like the ability to set the FOV's width and height separately, a feature from City 17: Episode One.

Mapbase raises the number of shadow depth textures to `5`, meaning you could safely use up to `4` projected textures at any time. However, you could use the `-numshadowtextures` launch parameter before starting the game to set the shadow map limit yourself. This is based on the Gmod launch parameter of the same name.

Mapbase also adds the ability to set the projected texture's Constant, Linear, and Quadratic attenuation, just like baked VRAD lights.

---

## Shader changes

Mapbase uses shader code from the aforementioned projects, including Alien Swarm, G-String, City 17: Episode One, etc. The shader changes alone fix most of the bugs the VDC fixes couldn't fix, including the "reverse projection" bug and the bug with decals not receiving casted shadows.

The changes also fix a long-standing bug with Source 2013 projected textures that calculates the attenuation with the player's view, rather than the light's origin. This is very noticeable in the comparison pictures.

<p align="center"><i>The projected textures in the following pictures have had their brightness scaled by 5 to make them more visible.</i></p>
<p align="center">
<img src="https://i.imgur.com/JQfp7DN.png" width="768"/>
</p>
<p align="center">
<img src="https://i.imgur.com/swyPU3U.png" width="768"/>
</p>

---

By default, Mapbase uses a shadow map resolution of `2048` with a filter size of `0.5`. This can be changed in `imaterialsystem.h`. See [this section on the Valve Developer Community](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes#Lowering_the_amount_of_.22grain.22_on_shadows) for more information.

## Other new options

Even though the vast majority of these changes come from other projects, Mapbase still has its own changes that help with env_projectedtexture itself. Here's some new I/O/KV that were not ported from other projects and are not known to exist elsewhere:

**KeyValues**
* **Constant** `<float>` - The light's constant attenuation, giving the light no falloff. (This value is internally corrected with x*0.5)
* **Linear** `<float>` - The light's linear attenuation, giving the light linear decline. This is the most common attenuation for projected textures. (This value is internally corrected with x*100)
* **Quadratic** `<float>` - The light's quadratic attenuation, giving the light exponentially decreasing falloff. (This value is internally corrected with x*10000)
* **Shadow Atten** `<float>` - The attenuation of the shadows, or how much the shadows should fade into the light of the projected texture, if at all. The player's flashlight uses 0.35 by default, although higher values may be needed for a visible effect.
* **Always Draw** `<bool>` - Forces the projected texture to always draw, regardless of whether the player can see its frustum. This is for projected textures that can be seen on monitors or are in the skybox.
* **Don't follow target** `<bool>` - Prevents the projected texture from actually following its target, if it has one. Intended to be used with "Light Only Target" so it only lights the target without actually following it.

**Inputs**
* **AlwaysDrawOn/Off** `<void>` - Toggles the "Always Draw" keyvalue.
* **SetConstant** `<float>` - Sets the constant attenuation.
* **SetLinear** `<float>` - Sets the linear attenuation.
* **SetQuadratic** `<float>` - Sets the quadratic attenuation.
* **SetShadowAtten** `<float>` - Sets the shadow attenuation.

---

## env_global_light

TODO