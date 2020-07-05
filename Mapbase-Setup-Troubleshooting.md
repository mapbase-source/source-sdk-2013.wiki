This article tries to cover common issues encountered by users trying to set up Mapbase for Hammer. If you cannot find the solution to your problem here, you may be able to find help on [Mapbase's Discord server](https://discord.gg/nd8tXNg).

---
---

* ### My grid has disappeared and my brushes, models, etc. are either wireframe or missing!

<p align="left">
<img src="https://user-images.githubusercontent.com/19228257/86537988-b3525a00-beb8-11ea-9c1b-c2f6d3d49b61.png" width="640"/>
</p>

This is because Hammer was launched without a valid `-game` parameter while using a Mapbase config. Make sure you are using a shortcut to launch Hammer and make sure the shortcut was set up correctly. Please return to the setup page for more information on setting up a shortcut.

---
---

* ### Hammer crashes every time I try to place a Mapbase entity!

This is usually because the user has set up multiple FGDs in the Mapbase config. `halflife2.fgd` includes `base.fgd` automatically, so you should normally only be using the `halflife2.fgd` in your Mapbase config.

Some mods (e.g. Map Labs) may also have their own FGD which includes both `halflife2.fgd` and `base.fgd`.

<p align="left">
<img src="https://user-images.githubusercontent.com/19228257/86538355-4096ae00-bebb-11ea-8c9a-ddb50a102a3d.png" width="768"/>
</p>

---

