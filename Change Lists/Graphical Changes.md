Kind of funny that we talk about Mapbase not focusing on graphical changes, huh?

Well, it's true. We don't focus on graphical changes and almost all of them can only be engaged by the mapper. This is a list of them.

### Projected Textures
---
There should be a ! here at the beginning of the line below, but the image is just too big. I'll put together a single image with everything relevant soon:
[mapbase_demo010391.jpg](https://bitbucket.org/repo/z8pz97a/images/2031199010-mapbase_demo010391.jpg)

Mapbase's projected textures are one messy mix of Insolence's ASW projected textures, City 17: Episode One's projected textures, the VDC fixes, and Mapbase's own adjustments. Thank Insolence the most for these improvements.
Up to 4 projected textures can be active at one time, including the player's flashlight, but you could use the "-numshadowtextures" launch parameter before starting the game to set the projected texture limit, based on the Gmod launch parameter of the same name.

A friend of mine once said these may be some of the most powerful projected textures available in Source 2013, but that might be an overstatement. They still suffer from certain bugs I can't fix, like the decal bug (TODO: SHADER FIX!!! G-String fixed it?) or the reverse projection bug.

By default, Mapbase uses a shadow map resolution of `2048` with a filter size of `0.5`. This can be changed in `imaterialsystem.h`. See [this section on the Valve Developer Community](https://developer.valvesoftware.com/wiki/Env_projectedtexture/fixes#Lowering_the_amount_of_.22grain.22_on_shadows) for more information.

### env_global_light
---
(put images here)

env_global_light is an orthographic projected texture, like an env_projectedtexture that only casts shadows in one direction. This is another thing Insolence ported that ended up being gleaned into Mapbase. I have taken a few liberties with it, like setting the offset cvars to 0 and turning them into keyvalues instead.

Again, you can thank Insolence for this, not me.

### Dynamic RTT shadow angles
---
(put images here)

(Dynamic shadow angles discussion, thank Saul Rennison and Insolence)