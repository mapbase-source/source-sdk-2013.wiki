This article is an overview for Mapbase's changes that alter the game's graphics and have a visible effect in-game. There aren't many of these changes, and they're usually just bug fixes or general quality-of-life improvements. *(although the shader changes are something to keep in mind)*

### Projected textures
---
<p align="center">
<img src="https://i.imgur.com/JQfp7DN.png" width="384"/>
<img src="https://i.imgur.com/swyPU3U.png" width="256"/>
</p>

**Main article:** *[Projected textures](Projected-textures)*

Projected textures have been drastically improved with changes from Alien Swarm and several open-source projects. See the main article for more information.

<strong style="margin-left:1em; color:#D31B1B; white-space:nowrap;"><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png"/> Warning:&nbsp;</strong> Some of the changes require materials to use custom shaders. See [Shader changes](Shader-changes) for more information.

### Radial fog
---
<p align="center">
<img src="https://cdn.discordapp.com/attachments/411055443943882752/603006454051504149/background020013.jpg" width="384"/>
<img src="https://cdn.discordapp.com/attachments/564491020344098827/603075488231063563/background020016.jpg" width="384"/>
</p>

Mapbase uses Half-Life 2: Downfall's implementation of Alien Swarm's radial fog. This means fog is calculated radially and doesn't change as you rotate the camera, unlike planar fog.

<strong style="margin-left:1em; color:#D31B1B; white-space:nowrap;"><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png"/> Warning:&nbsp;</strong> Radial fog requires materials to use custom shaders. See [Shader changes](Shader-changes) for more information.

### Dynamic RTT shadow angles
---
<p align="center">
<img src="https://developer.valvesoftware.com/w/images/6/67/Dynamic_rtt.jpg" width="448"/>
</p>

Mapbase uses [Saul Rennison's dynamic RTT shadow angles from the VDC](https://developer.valvesoftware.com/wiki/Dynamic_RTT_shadow_angles_in_Source_2007), which lerp from local lights and don't stay in one constant direction all the time. This feature is off by default and must be enabled through an input/keyvalue in shadow_control, an option from later Source games.

Fun fact: This was originally implemented by accident.

### Brush phong (phong on LightmappedGeneric)
---
<p align="center">
<img src="https://i.imgur.com/z57RxZl.jpg" width="256"/>
</p>

Todo: up-to-date image, maybe unique article for both "Shader changes" and this to link to (or even merge this and shader changes)

"Brush phong" is phong reflections on brush shaders, like `SDK_LightmappedGeneric`. It reflects the flashlight beautifully and supports exponent masking.

<strong style="margin-left:1em; color:#D31B1B; white-space:nowrap;"><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png"/> Warning:&nbsp;</strong> Brush phong requires materials to use custom shaders. See [Shader changes](Shader-changes) for more information.

### Parallax Corrected Cubemaps
---
<p align="center">
<img src="https://media.moddb.com/images/articles/1/276/275123/auto/mapbase_demo030123.jpg" width="768"/>
</p>

Mapbase adds parallax corrected cubemaps, a technique implemented by Brian Charles and popularized by [this video](https://www.youtube.com/watch?v=ZH6s1hbwoQQ). It was implemented in Mapbase via [this VDC article](https://developer.valvesoftware.com/wiki/Parallax_Corrected_Cubemaps). In order to use parallax corrected cubemaps, you must create a `parallax_obb` brush entity filling in the entire room. The brush must be a box. You then go to the `env_cubemap`s you wish to be parallax corrected and add your new `parallax_obb` entity to the "Cubemap Bounds" keyvalue.

<strong style="margin-left:1em; color:#D31B1B; white-space:nowrap;"><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png"/> Warning:&nbsp;</strong> Parallax corrected cubemaps require materials to use custom shaders and also require the map to be compiled using Mapbase's VBSP. See [Shader changes](Shader-changes) and [Map Compilers](Map-Compilers) for more information.

### Tree sway
---
Mapbase adds support for `$treeSway`, based on HL2: Downfall's implementation from the Alien Swarm SDK. It allows trees to "sway" with the wind. Some existing tree models have been given additional skins which use `$treeSway`.

<strong style="margin-left:1em; color:#D31B1B; white-space:nowrap;"><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png"/> Warning:&nbsp;</strong> Tree sway requires materials to use custom shaders. See [Shader changes](Shader-changes) for more information.