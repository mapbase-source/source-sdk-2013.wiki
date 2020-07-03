First off, get the latest version by downloading [the latest build](https://www.moddb.com/mods/mapbase/downloads/mapbase-release-build). It should have three folders inside of a `.zip` archive.

# Installing Mapbase

"Installing" Mapbase is basically just like any other Source mod, except there's three folders instead of one. To install Mapbase, follow these instructions:

* Install Source SDK Base 2013 Singleplayer and set the branch to `-upcoming` if you haven’t already.
* Extract `mapbase_episodic`, `mapbase_hl2`, and `mapbase_shared` from the .zip archive downloaded earlier to your “SteamApps/sourcemods” directory.
* Restart Steam.

You should now have “Mapbase - Episodic” and “Mapbase - HL2” in your Steam library. If not, make sure you're using the same drive Steam is installed on and ensure that you extracted the folders correctly. (e.g. "SteamApps/sourcemods/mapbase_shared")

If you have followed all instructions correctly, Mapbase should be fully playable at this point. `mapbase_episodic` is for the HL2 episodes, `mapbase_hl2` is for the original HL2, and `mapbase_shared` just contains miscellaneous content not unique to Half-Life 2.

# Using Mapbase in Hammer

### <img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/> Setting up Mapbase for Hammer has two extra steps compared to setting up Hammer for other mods! <img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/><img src="https://developer.valvesoftware.com/w/images/c/cb/Warning.png" width="20"/>

After installing Mapbase itself, you must have three things to use it with Hammer and other SDK tools:

1. A custom game configuration. All that should be different from the original configurations are the FGD directory, the game directory, and the BSP directory.
2. A shortcut to hammer.exe that has the `-game` launch parameter followed by the absolute path to your mod (e.g. `hammer.exe -game "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_episodic"`). The [Mapbase Multi-Tool](Mapbase-Multi-Tool) can create these shortcuts automatically.
3. Map compilation tools that support custom shaders. Slartibarty's Slammin' Source or [Mapbase's custom compilers](https://www.moddb.com/mods/mapbase/downloads/mapbase-compile-tools) can be used. These tools should be placed in the same `bin` directory as `hammer.exe`. See [this article](https://github.com/mapbase-source/source-sdk-2013/wiki/Map-Compilers) for more information on Mapbase's compilers.

Mapbase's default FGDs are located in `mapbase_shared/shared_misc/bin`. You should only have to include `halflife2.fgd`. **Do not** include `base.fgd`.

For setting up the game configuration in Hammer, the game and BSP directories depend on which mod you want to map for. If you are mapping for the original Mapbase mods, you must choose between Episodic or HL2. Episodic is based on EP1/EP2 and HL2 is based on the original HL2. Episodic contains newer features and entities introduced in Episode One and Two, which means Episodic is normally more preferable. Since Source SDK Base 2013 Singleplayer comes with Episodic content automatically, neither you nor your players should need to have either episode installed in order to use Mapbase's episodic version.

Depending on which version you'll be using, the game directory should be either `mapbase_episodic` or `mapbase_hl2` and the BSP directory should be either "mapbase_episodic/maps" or "mapbase_hl2/maps".

Once you’ve set up your new configuration(s), select your configuration of choice and restart Hammer. You should be good to go at that point.

These are the game configurations I use for both versions of Mapbase respectively:

        "Mapbase - Episodic"
        {
            "GameDir"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_episodic"
            "Hammer"
            {
                "GameData0"        "C:\Program Files (x86)\Steam\SteamApps\sourcemods\mapbase_shared\shared_misc\bin\halflife2.fgd"
                "DefaultTextureScale"        "0.250000"
                "DefaultLightmapScale"        "32"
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
                "DefaultLightmapScale"        "32"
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

You can use this as a reference for which paths you need to use and/or adjust the paths to your computer and just stick the configurations in `bin/GameConfig.txt`.