This is perhaps the most relevant page: how to actually use glowmasks with Glowmask Helper.

In vanilla Terraria, glowmasks are used by many different things, including tiles, items, projectiles, NPCs, and armor.  
Currently, Glowmask Helper supports adding all of these (except for projectiles, read below). Regardless, more implementations may be added in the future if they prove to be useful.

There's already a way to easily apply glowmasks to projectiles provided by tModLoader, using the `GlowTexture` property on `ModProjectile`s, which defaults to `ModProjectile.Texture + "_Glow"`.

To use Glowmask Helper in your mod, you first need to do the steps described in [[Getting Started]].

# using GlowmaskHelper.Content;

If you immediately start typing the name of the classes in Glowmask Helper, you'll get an error because the code doesn't know what you're referring to.

Just as you would when using a class provided by Terraria or tModLoader, you must add a `using` statement. All of the library classes provided by Glowmask Helper are in the `GlowmaskHelper.Content` namespace, so if you write `using GlowmaskHelper.Content;` at the top of your files, you're good to go.

# AutoloadGlowmask attribute

The simplest way to apply a glowmask with Glowmask Helper is to use the `AutoloadGlowmask` attribute, which does everything you need for you. It works similarly to `AutoloadEquip` and `AutoloadHead`, so if you've used those before, this process will be familiar to you.

Simply write `[AutoloadGlowmask]` on a line directly above the class definition like so:  
```cs
[AutoloadGlowmask]
public class MyItem : ModItem
```

This attribute can be applied to the following classes:
* `ModItem`s
* `ModNPC`s
* `ModTile`s

The glowmask texture will be loaded from the same path and file name as the regular texture, but suffixed with `_Glow`. For example: if you have an item texture stored in `Content/Items/MyItem.png`, the glowmask texture should be stored at `Content/Items/MyItem_Glow.png`.

If you apply this attribute to an armor item, Glowmask Helper will also try to add a glowmask to the armor texture.

You will get an error when opening the game if a glowmask texture is not found, so make sure you have it set up correctly.

# GlowmaskLoader class

Besides `AutoloadGlowmask`, there's also a way to add glowmasks manually. Doing it this way allows for more customization and freedom, but there are cautions you need to have. 

For this, you can directly access the `GlowmaskLoader` class. This class is the central place to add and access glowmasks, and you'll have to use it to implement any sort of special behaviour.

Adding a glowmask occurs in two steps: registering the texture and assigning it to a type. Registering the texture is obligatory, but assigning it is optional. After you add a glowmask, you can also access it in a few different ways. The next sections will explain these more in-depth.  

## Registering a glowmask

Registering a glowmask will assign a specific slot to it that you can access later and will cause it to be autoloaded for easy use.

To register a glowmask, use the `GlowmaskLoader.RegisterGlowmaskTexture` method. Its only parameter is the path to the glowmask texture _including_ the mod name. The return value is the glowmask slot as a `short`, which you can use to access the glowmask later.

You **must only** call this method on `SetStaticDefaults`, otherwise the glowmask texture won't be autoloaded and you'll get an error if you try to access it later.  
You will get an error at game load if you attempt to register a glowmask texture that doesn't exist.

## Assigning a glowmask

Assigning a glowmask to a type or entity will cause the game to draw it automatically and allow you to access the glowmask based on the type you assigned it to. Assigning a glowmask is optional, so you don't have to do it if you don't want these things to happen. You must register a glowmask before you can assign it.

To assign a glowmask, use the `GlowmaskLoader.AssignGlowmaskTexture` method that corresponds to the thing you're adding a glowmask to. All of these take the glowmask slot as an argument, as well as some identifier or type.  
Here's how you should assign glowmasks to the different types:
* Items and NPCs use `AssignGlowmaskTexture_Item` and `AssignGlowmaskTexture_NPC`, respectively. Both of these require the type, or ID, of the entity (`Item.type` or `NPC.type`)
* Equipment textures use `AssignGlowmaskTexture_Equip`, which takes the `EquipType` and the equip slot. You can get the equip slot from `Terraria.Modloader.EquipLoader`.
    * Arm glowmasks are handled separately from body glowmasks, so you'll have to use `AssignGlowmaskTexture_Equip_Arms`. This method requires you to provide the equip slot of the body equip texture.
* Tiles should be assigned through `Main.tileGlowMask`, similarly to how you would with other tile data arrays.

You can assign a glowmask at any point during the game, so long as it's after the glowmask has been registered. However, it's recommended you do it early so that you can access the glowmask whenever you need it. `SetStaticDefaults` is usually the best hook for this.

If you assign a glowmask to an item, the glowmask slot will be stored in `Item.glowMask`. Ignore its documentation saying it doesn't work for modded items; Glowmask Helper changed that.

## Getting a glowmask slot

If you need to access a glowmask you have previously registered during the game and you don't have access to the slot, you can get it using the `GlowmaskLoader.GetGlowmaskSlot` methods. Use the one that is most convenient. `GetGlowmaskSlot_Texture` is available for any glowmask if you have the texture path. The other methods are only available if you have assigned the glowmask you're trying to access. These methods will return -1 if the glowmask you're looking for doesn't exist.

Tile glowmask slots can be obtained through `Main.tileGlowMask`.  
If you're working with an item, you can also get its glowmask slot from `Item.glowMask` if you assigned the glowmask. `AutoloadGlowmask` assigns it for you, so this is also available if that's what you used.

# Accessing a glowmask texture

If you need to access a glowmask texture, you can get it as an `Asset<Texture2D>` from `GameContent.TextureAssets.GlowMask` using the glowmask slot as an index. Modded glowmask textures are already loaded, but vanilla ones may not be.

# Creating glowmask textures

The glowmask textures you use with Glowmask Helper should be the same size and structure as the regular texture of the entity you're applying it to.

You can use opacity to make the glowmask effect less intense.

Body and arms equip glowmasks are handled separately, but they access the same texture.

# Troubleshooting and debugging

If you are having an issue with your custom glowmask, Glowmask Helper provides some information which may be useful to you.

Glowmask Helper logs information in `client.log` about how many glowmasks were loaded.

You may use the in-game command `/listglowmasks` to see a list of every glowmask loaded with Glowmask Helper, with their glowmask slot, texture path, and any types it was assigned to.