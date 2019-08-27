A **projected texture** projects a texture onto the surfaces of brushes/models and (optionally) casts dynamic shadows. It's normally used to create dynamic light, like the player's flashlight. Mappers can place their own projected textures via the "env_projectedtexture" entity. [Click here for more information on projected textures in Source.](https://developer.valvesoftware.com/wiki/Env_projectedtexture)

---

In most Source games, only one shadow-casting projected texture could be active at the time, including the player's flashlight. It also suffered from several noticeable bugs in earlier branches of the engine, including Source 2013.

Mapbase's projected textures are a mix of [Insolence's implementation of Alien Swarm projected textures](https://github.com/95Navigator/insolence-2013/commits/master), [City 17: Episode One's projected textures](https://github.com/KyleGospo/City-17-Episode-One-Source), [G-String's projected textures](https://github.com/Biohazard90/g-string_2013), [the VDC fixes](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes), and Mapbase's own adjustments. It sounds like a nightmarish projected Frankenstein, but overall, they've become more stable, more flexible, and much more usable. Most of the bugs they suffered from in Source 2013 have been fixed and up to 5 shadow-casting projected textures can be active at a time, including the player's flashlight. However, you could use the "-numshadowtextures" launch parameter before starting the game to set the shadow map limit yourself. This is based on the Gmod launch parameter of the same name.

Most of the work involved is based off of the Alien Swarm SDK, meaning env_projectedtextures use a lot of Alien Swarm I/O/KV and features, like the "Always Update" spawnflag. There's some other new features as well, like the ability to set the FOV's width and height separately, a feature from City 17: Episode One.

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
* **Always Draw** `<boolean>` - Forces the projected texture to always draw, regardless of whether the player can see its frustum. This is for projected textures that can be seen on monitors or are in the skybox.
* **Don't follow target** `<boolean>` - Prevents the projected texture from actually following its target, if it has one. Intended to be used with "Light Only Target" so it only lights the target without actually following it.

**Inputs**
* **AlwaysDrawOn/Off** `<void>` - Toggles the "Always Draw" keyvalue.