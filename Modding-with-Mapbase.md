This is a general-purpose page for both the process of making existing mods begin running on Mapbase as well as the process of creating a new mod using Mapbase from the start.

There are three distribution/usage schemes for running on Mapbase:

* **Installing Mapbase separately**
   * This would require users to install Mapbase separately in order to use your mod. This means you won't have to use and update Mapbase assets within your mod's download package, which reduces file size and responsibility, but it can be inconvenient and confusing for many users.
   * Good for small mods and map packs.
* **In the same mod download**
   * This would mean users can install Mapbase right as they're installing your own mod. This is the easiest and most balanced way of distributing a mod running on Mapbase, but it will bloat the mod package's file and you may need to update it when Mapbase updates.
   * Great for medium-sized mods with moderate coverage.
* **Completely built-in**
   * This would involve merging Mapbase's assets directly with your mod, making your mod fully independent. This will bloat the mod's package file (and a user's hard drive if they have Mapbase installed separately) and may need to be kept up with Mapbase updates, but it is the safest (and possibly only) option for mods going on Steam and is the least confusing and convenient installation method for users.
   * Perfect for large, high-profile mods with lots of players and coverage.

(TODO: Rest of article)

## Mod Templates

Mapbase's ModDB page contains two lightweight mod templates for creating mods based off of HL2 or EP1/EP2. They are set up to use the basic dependency scheme (draw from adjacent Mapbase folders) and do not contain many files. You can use them to start your mod or see how `gameinfo.txt`'s Mapbase dependency works.

## Materials (.vmt files)

Mapbase runs with modified versions of Source 2013's shaders. These modified versions are supposed to fully replace the original shaders, but because of in-engine caveats and Mapbase's choice of implementation, each `.vmt` file must manually point to the new shaders. HL2/EP1/EP2's materials are converted already, but **all of a mod's custom materials will need to be changed to use the new shaders**. Not converting them could make them look weird alongside the converted HL2 materials, and they won't use any of the shader benefits.

(TODO: Go into detail about using the multi-tool)

## Coding

If you are using an existing mod with existing custom code, it *must* be a Git repo that is forked from the original Source SDK 2013 repository run by Valve in order to merge Mapbase's code automatically. Code based off of .ZIP downloads or other methods unrelated to Git cannot take advantage of Git to merge Mapbase's code. If you do not know how to use Git, or you are not aware of what Git is, I highly recommend reading up on it if you are a programmer.

If your repo is not eligible for automatically merging Mapbase's code, you will need to either manually bring Mapbase's code to your repo or bring all of your code to Mapbase's repo. I highly recommend moving your own code to a Git-based fork of Source 2013 so you could not only do the automatic Mapbase merge, but also take advantage of Git's other features.

---

If you are creating a new mod that is going to use custom code, I highly recommend cloning this repo with Git rather than downloading it as a .ZIP. This will allow you to update your code when Mapbase updates and allows you to take advantage of Git's other benefits. If you do not know how to use Git, or you are not aware of what Git is, I highly recommend reading up on before starting.

When the repo is cloned or downloaded, you will be able to work as normal as if it were regular Source SDK 2013. DLLs placed in your mod's `bin` folder will override stock Mapbase DLLs if it draws from them. However, you need to have `discord_rpc.dll` in the same folder as `client.dll` at all times. This is a limitation with the way it is implemented and cannot be fixed easily.

---

When Mapbase updates, you can use Git to pull from this repo's `master` branch.

## More Help

If you require more assistance in setting up your mod to use Mapbase, or want more details on some of the options available to you, join Mapbase's Discord server and/or contact Blixibon on Discord, ModDB, or Steam.