## WHY

Imagine you want to mod some UE game and change character movement speed. Traditionally, this is done by unpacking resources, finding character asset, editing it in HEX editor or any other specific tool, packing back into custom PAK and sideloading in an overwrite mode so the game will load your modified asset. While this is what you want for something like Meshes or Textures, it presents a couple of problems for logic mods:

* **only one "mod" can edit the same asset**  
If your mod changes property with character's max walking speed and someone else wants to change jump height, they'd need to edit the same asset, means, two mods that edit the same asset will conflict.

* **edited assets can be incompatible with updates**   
If game updates the asset in question you now have to do the same, because it may introduce new game functionality or piece of data that your asset lacks, causing bugs or even crashes.

* **distributing original game assets is a grey legal zone**   
Even if not every file or asset can be copyrighted, for majority of hosters/providers it does not matter, if they receive C&D and you actually redistribute original game assets (even if slightly modified) they will take the safest path and most likely will obey the request, and you have no leverage here.


ABPML, just like some other mod loaders, aims to solve issue of logic mods. It will spawn your custom mod actor automatically on level load and instead of editing raw asset, you can fetch it at runtime and change its properties, without interfering directly with other mods or game updates.