VScripts are a lot like the I/O system. Each entity can have its own scripts (similar to outputs) and these scripts can be influenced by inputs.

For this tutorial, we'll create a simple script which fires the `SetHealth` input on the player with a parameter of `85`, which sets the player's health to 85. In the I/O system, this can be done directly from an output. In-game, this can be done with the `ent_fire` command. This tutorial will tell you how this can be done in VScript.

---

### 1. Creating a script file

First, go to the `scripts/vscripts` directory of your mod. If that directory does not exist, create it.

Inside of the `scripts/vscripts` directory, create a `.txt` file and change its extension to `.nut`. You can name it anything you want, like `test_script`. It should not have any spaces.

Open the file using Notepad, Notepad++, or any other text editor.

---

### 2. Adding the code

Inside of this script file, we will add code which makes the player fire the `SetHealth` input with a parameter of `85`.

First, add `function SetPlayerHealthTo85()` at the top of the file. This will be what causes `SetHealth` to fire. You can technically use any name for this function, but the name `SetPlayerHealthTo85` will be used in this tutorial for simplicity.

After you have added `SetPlayerHealthTo85`, add a `{` on the line below it. Then, add a `}` below that one.

Your file should now look like this:

```squirrel
function SetPlayerHealthTo85()
{
}
```

Now we will make the function actually fire `SetHealth` on the player.

In between the `{` and `}` lines, add a new line with the text "EntFire()".

```squirrel
function SetPlayerHealthTo85()
{
	EntFire()
}
```

`EntFire()` is a VScript function which fires an input into the map, similar to the `ent_fire` command in the in-game console.

Like inputs, this function takes parameters in between the brackets, separated by commas. These parameters are similar to what you'd use in an output. To make `EntFire()` cause the player (`!player`) to have their health changed (`SetHealth`) to 85 (`85`), it must use parameters in this order:

```squirrel
EntFire("!player", "SetHealth", "85")
```

In the function itself, it would look like this:

```squirrel
function SetPlayerHealthTo85()
{
	EntFire("!player", "SetHealth", "85")
}
```

Whenever the `SetPlayerHealthTo85` function is called, it will fire the `SetHealth` input on the player with a parameter of `85`, which sets the player's health to 85.

Now that we've written our code, it's time to access it from the map.

---

### 3. Running the file

Like outputs, an entity can run a VScript file and store its code until the entity is removed.

Entities can run VScript files through a keyvalue (**Entity scripts**) or an input (`RunScriptFile`). Both of these take the filename of the script(s) to run. The extension is optional and you do not need to insert `scripts/vscripts`. For example, if you named your file `test_script.nut` and put the file is already in `scripts/vscripts`, then you will only need to use "test_script" to refer to it in Hammer.

In Hammer, create an entity (e.g. a `logic_relay` or an `info_target`) and use either the keyvalue or the input to run your test file.

---

### 4. Calling `SetPlayerHealthTo85`

When the entity runs the script, it will have the `SetPlayerHealthTo85` stored and waiting to be fired, similar an output. We need to call that function from somewhere, which would then set the player's health to `85`.

In the I/O system, this can be done by firing `RunScriptCode` on the entity running the script. This input should have a parameter of "SetPlayerHealthTo85()", which will tell the entity to call its `SetPlayerHealthTo85` function.

You can fire `RunScriptCode` with this parameter by using something in the map or by using the `ent_fire` console command in-game.

---

### 5. Testing

Compile your map and load it in-game. Test the `RunScriptCode` input with the `SetPlayerHealthTo85()` parameter. If you followed these steps correctly, the player's health will be set to 85.

If this does not work, check the steps above and make sure you followed them correctly.
