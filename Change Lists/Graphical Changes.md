Although Mapbase aims to improve the mapping experience and we often talk about not changing the graphics, there are a few major exceptions. These exceptions are usually toggle-able by the mapper and/or necessary.

### Projected Textures
---
<p align="center">
<img src="https://bitbucket.org/repo/z8pz97a/images/2031199010-mapbase_demo010391.jpg" width="384" />
TODO: SECOND IMAGE
</p>

Mapbase's projected textures are a mix of [Insolence's implementation of Alien Swarm projected textures](https://github.com/95Navigator/insolence-2013/commits/master), [City 17: Episode One's projected textures](https://github.com/KyleGospo/City-17-Episode-One-Source), [the VDC fixes](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes), and Mapbase's own adjustments. The majority of this is Insolence's work, so please thank them the most.

These changes involve the game DLLs as well as the shaders. Most of the work involved is based off of the Alien Swarm SDK, meaning env_projectedtextures use Alien Swarm I/O/KV and features, like the "Always Update" spawnflag or BBox visibility tests. There's also fixes for some classic projected texture bugs that the VDC fixes couldn't deal with, like the "reverse projection" bug or (todo: mention decal fix when decal fix is implemented).

In Mapbase, up to 4 projected textures can be active at one time, including the player's flashlight. However, you could use the "-numshadowtextures" launch parameter before starting the game to set the projected texture limit. This is based on the Gmod launch parameter of the same name.

By default, Mapbase uses a shadow map resolution of `2048` with a filter size of `0.5`. This can be changed in `imaterialsystem.h`. See [this section on the Valve Developer Community](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes#Lowering_the_amount_of_.22grain.22_on_shadows) for more information.

### env_global_light
---
(put images here)

env_global_light is an orthographic projected texture, like an env_projectedtexture that only casts shadows in one direction. This is another thing Insolence ported that ended up being gleaned into Mapbase. I have taken a few liberties with it, like setting the offset cvars to 0 and turning them into keyvalues so amppers can control it, but I don't really expect it to be used very much.

Again, you can thank Insolence for this, not me.

### Dynamic RTT shadow angles
---
<p align="center">
<img src="https://developer.valvesoftware.com/w/images/6/67/Dynamic_rtt.jpg" width="448"/>
</p>

Mapbase uses [Saul Rennison's dynamic RTT shadow angles from the VDC](https://developer.valvesoftware.com/wiki/Dynamic_RTT_shadow_angles_in_Source_2007), based directly on [Insolence commits](https://github.com/95Navigator/insolence-2013/commit/410bcbcc1d5d413bd7a19875b200d30134030aa3). Dynamic RTT shadows angles are off by default and must be enabled through an input/keyvalue in shadow_control, an option which Insolence seems to have added themselves. It still has the same problems it did before, like visibly lerping from light to light.

Fun fact: These were originally implemented by accident.
