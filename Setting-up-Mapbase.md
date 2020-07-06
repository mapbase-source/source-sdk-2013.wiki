First off, get the latest version by downloading [the latest build](https://www.moddb.com/mods/mapbase/downloads/mapbase-release-build). It should have three folders inside of a `.zip` archive.

# Installing Mapbase

"Installing" Mapbase is basically just like any other Source mod, except there's three folders instead of one. To install Mapbase, follow these instructions:

* Install Source SDK Base 2013 Singleplayer and set the branch to `upcoming` if you haven’t already.
* Extract `mapbase_episodic`, `mapbase_hl2`, and `mapbase_shared` from the .zip archive downloaded earlier to your “SteamApps/sourcemods” directory.
* Restart Steam.

You should now have “Mapbase - Episodic” and “Mapbase - HL2” in your Steam library. If not, make sure you're using the same drive Steam is installed on and ensure that you extracted the folders correctly. (e.g. `SteamApps/sourcemods/mapbase_shared`)

If you have followed all instructions correctly, Mapbase should be fully playable at this point. `mapbase_episodic` is for the HL2 episodes, `mapbase_hl2` is for the original HL2, and `mapbase_shared` just contains miscellaneous content not unique to Half-Life 2.

See [Mapbase Setup Troubleshooting](Mapbase-Setup-Troubleshooting#Installing-Mapbase) if you encounter issues installing Mapbase.

# Using Mapbase in Hammer

### <img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/> Setting up Mapbase for Hammer has two extra steps compared to setting up Hammer for other mods! <img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/>

---

After installing Mapbase itself, you must have three things to use it with Hammer and other SDK tools:

1. A custom game configuration which gets the assets and directories of the mod of your choice.
2. A shortcut to `hammer.exe` that has the `-game` launch parameter followed by the absolute path to your mod (e.g. `hammer.exe -game "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_episodic"`). The [Mapbase Multi-Tool](Mapbase-Multi-Tool) can create these shortcuts automatically.
3. Map compilation tools that support custom shaders. Slartibarty's Slammin' Source or [Mapbase's custom compilers](https://www.moddb.com/mods/mapbase/downloads/mapbase-compile-tools) can be used. These tools should be placed in the same `bin` directory as `hammer.exe`. See [this article](https://github.com/mapbase-source/source-sdk-2013/wiki/Map-Compilers) for more information on Mapbase's compilers.

---

The custom game config tells Hammer what game/mod you're mapping for. For example, this is what a custom game config for `mapbase_episodic` looks like:

![image](https://user-images.githubusercontent.com/19228257/86517032-3d33f180-bdeb-11ea-9e7f-09335821ee23.png)

If you are only setting up for Mapbase itself and not a mod using Mapbase, the custom game config would point to `mapbase_episodic` or `mapbase_hl2`. If you are setting up for a separate mod using Mapbase, the custom game config would point to that mod's name instead.

Mapbase's default FGDs are located in `mapbase_shared/shared_misc/bin`. You should only have to include `halflife2.fgd`. **Do NOT** include `base.fgd`. Some derivative mods may also have their own FGD which should be used instead (e.g. Map Labs with `maplab.fgd`).

Once you’ve set up your new configuration(s), select your configuration of choice and restart Hammer using the shortcut mentioned earlier in the setup. Once you've done that and installed compatible compile tools, you should be good to go for mapping with Mapbase.

See [Mapbase Setup Troubleshooting](Mapbase-Setup-Troubleshooting#Using-Mapbase-in-Hammer) if you encounter issues setting up Mapbase for Hammer.

### Raw configs

Instead of creating a game config in Hammer, you could also modify `bin/GameConfig.txt` directly and insert configs into it.

These are the game configurations I use for both versions of Mapbase respectively:

        "Mapbase - Episodic"
        {
            "GameDir"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_episodic"
            "Hammer"
            {
                "GameData0"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_shared\shared_misc\bin\halflife2.fgd"
                "DefaultTextureScale"        "0.250000"
                "DefaultLightmapScale"        "16"
                "GameExe"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\hl2.exe"
                "DefaultSolidEntity"        "func_detail"
                "DefaultPointEntity"        "info_player_start"
                "BSP"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vbsp.exe"
                "Vis"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vvis.exe"
                "Light"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vrad.exe"
                "GameExeDir"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2"
                "MapDir"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\sourcesdk_content\ep2\mapsrc"
                "BSPDir"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_episodic\maps"
                "CordonTexture"        "tools\toolsskybox"
                "MaterialExcludeCount"        "0"
            }
        }

        "Mapbase - HL2"
        {
            "GameDir"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_hl2"
            "Hammer"
            {
                "GameData0"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_shared\shared_misc\bin\halflife2.fgd"
                "DefaultTextureScale"        "0.250000"
                "DefaultLightmapScale"        "16"
                "GameExe"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\hl2.exe"
                "DefaultSolidEntity"        "func_detail"
                "DefaultPointEntity"        "info_player_start"
                "BSP"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vbsp.exe"
                "Vis"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vvis.exe"
                "Light"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\bin\vrad.exe"
                "GameExeDir"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2"
                "MapDir"        "C:\Program Files (x86)\Steam\SteamApps\common\Half-Life 2\sourcesdk_content\hl2\mapsrc"
                "BSPDir"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_hl2\maps"
                "CordonTexture"        "tools\toolsskybox"
                "MaterialExcludeCount"        "0"
            }
        }

## Troubleshooting

**See [[Mapbase Setup Troubleshooting]].**