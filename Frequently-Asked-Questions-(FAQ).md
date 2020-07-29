
---
**Q: Does Mapbase modify Hammer?**

**A:** ***Mapbase does not directly modify Hammer***. It runs as its own mod or part of another mod with Hammer configured to use that mod's files and directories. Mapbase improves the FGDs based on existing framework and does some extra shader stuff which can be seen in Hammer, but it doesn't actually change the editor itself.

---
**Q: How can I see what's changed in Mapbase?**

**A:** The most detailed list of changes is [Mapbase's Trello board](https://trello.com/b/8M9UIlGY/mapbase), which was used during development to keep track of changes, although it has been falling behind on content introduced in recent updates. There's also the [Entity List](Entity-List), which shows every single entity available in Source 2013 and Mapbase, showing how existing entities have changed and listing entities introduced by Mapbase.

---
**Q: Will support for other games be added to Mapbase in the future? Can I use Mapbase in my mod/game that does not use the SDK's HL2 code?**

**A:** Mapbase was designed to be used in Half-Life 2 mods running on Source SDK Base 2013, but it was also designed to function in more than just Half-Life 2. The upcoming MP port will allow Mapbase to be used in Source 2013 MP/Half-Life 2: Deathmatch mods. People could port it to other games themselves, but there are currently no plans for officially implementing Mapbase on any other branch of Source.

---
**Q: Does Mapbase use content from leaks?**

**A:** Mapbase does not use any content taken directly from Source-related leaks, and it never will.

**Q: Where does Mapbase's VScript library come from? Does it use leaked code?**

**A:** Mapbase's VScript library is a fully custom implementation of a scripting VM manager created by reductor in an extensive effort to bring something at least similar to VScript to Source 2013 and its users. It's only based on the Squirrel API and public interfaces from the Alien Swarm SDK. It does not contain any leaked code. They also have important structural differences, like Mapbase's introduction of enums/constants and the fact reductor's library is a static library (`.lib`), not a dynamic library (`.dll`).

**Q: Where do Tony Sergi's changes come from? Is it using leaked code?**

**A:** Tony Sergi's changes were from the Source 2007 SDK on Steam. They're not in the Source 2013 SDK because Valve did not branch off of the Source 2007 SDK when they created the new codebase, so it did not contain Tony's changes by default. They do not contain any leaked code.

---
**Q: Why does Mapbase usually put everything in an update into one commit for every update instead of putting changes into individual commits?**

**A:** The logic behind this is that deriving projects won't be cluttered with Mapbase commits, seeing their own commits more than that of Mapbase's. However, contributions are excepted from this rule for the sake of preserving history and crediting contributors for their contributions.

---
**Q: Is Mapbase slower than regular Source 2013?**

**A:** No specific and thorough comparison of FPS in between Mapbase and vanilla Source 2013 has been given, but usually, Mapbase's changes don't precipitate regular performance problems.

If you have major performance problems after merging Mapbase into your mod and/or you have made a specific and thorough comparison of the FPS in between Mapbase and vanilla Source 2013, please contact me.