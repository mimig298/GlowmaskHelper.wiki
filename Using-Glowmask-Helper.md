This is perhaps the most relevant page: how to actually use glowmasks with Glowmask Helper.

In vanilla Terraria, glowmasks are used by many different things, including tiles, items, projectiles, NPCs, and armor.  
Currently, Glowmask Helper supports adding glowmasks for items and NPCs. More implementations will be added in the future.

There's already a way to easily apply glowmasks to projectiles provided by tModLoader, using the `GlowTexture` property on `ModProjectile`s, which defaults to `ModProjectile.Texture + "_Glow"`.

To use Glowmask Helper in your mod, you first need to do the steps described in [[Getting Started]].

# AutoloadGlowmask Attribute

The simplest way to apply a glowmask with Glowmask Helper is to use the `AutoloadGlowmask` attribute. It works similarly to `AutoloadEquip` and `AutoloadHead`, so if you've used those before, this process will be familiar to you.

Simply write `[AutoloadGlowmask]` on a line directly above the class definition like so:  
![](https://github.com/user-attachments/assets/0b4db725-dcde-429b-bddd-441bd5904fd7)

The glowmask texture will be loaded from the same path and file name as the regular texture, but suffixed with `_Glow`. For example: if you have an item texture stored in `Content/Items/MyItem.png`, the glowmask texture should be stored at `Content/Items/MyItem_Glow.png`.

You will get an error when opening the game if the glowmask texture is not found, so make sure you have it set up correctly.