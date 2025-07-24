This is perhaps the most relevant page: how to actually use glowmasks with Glowmask Helper.

In vanilla Terraria, glowmasks are used by many different things, including tiles, items, projectiles, NPCs, and armor.  
Currently, Glowmask Helper supports adding glowmasks for items and NPCs. More implementations will be added in the future.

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

The glowmask texture will be loaded from the same path and file name as the regular texture, but suffixed with `_Glow`. For example: if you have an item texture stored in `Content/Items/MyItem.png`, the glowmask texture should be stored at `Content/Items/MyItem_Glow.png`.

You will get an error when opening the game if the glowmask texture is not found, so make sure you have it set up correctly.

# GlowmaskLoader class

If you don't want to, or simply can't use the AutoloadGlowmask attribute for whatever reason, there's also a way to add glowmasks manually. Doing it this way allows for more customization and freedom, but there are cautions you need to have. 

For this, you can directly access the `GlowmaskLoader` class. This class is the central place to add and access glowmasks, and you'll have to use it to implement any sort of special behaviour.

Adding a glowmask occurs in two steps: registering the texture and assigning it to a type. Registering the texture is obligatory, but assigning it is optional. The next sections will explain these more in-depth.

## Registering a glowmask

Registering a glowmask will assign a specific slot to it that you can access later and will cause it to be autoloaded for easy use.

To register a glowmask, use the `GlowmaskLoader.RegisterGlowmaskTexture` method. Its only parameter is the path to the glowmask texture _including_ the mod name. The return value is the glowmask slot as a `short`, which you can use to access the glowmask later.

You **must only** call this method on `SetStaticDefaults`, otherwise the glowmask texture won't be autoloaded and you'll get an error if you try to access it later.  
You will get an error at game load if you attempt to register a glowmask texture that doesn't exist.

## Assigning a glowmask

Assigning a glowmask to a type or entity will cause the game to draw it automatically and allow you to access the glowmask based on the type you assigned it to. Assigning a glowmask is optional, so you don't have to do it if you don't want these things to happen, but you must register a glowmask before you can assign it.

To assign a glowmask, use the `GlowmaskLoader.AssignGlowmaskTexture` method. This method has three overloads that may come in handy in different situations, depending on the information you have access to.  
All of these overloads take the glowmask slot as an argument. You get this slot when you register a glowmask, but you can also get it after you do (see [Getting a glowmask slot](https://github.com/mimig298/GlowmaskHelper/wiki/Using-Glowmask-Helper#getting-a-glowmask-slot)).  
The return value is a `bool` that indicates if the glowmask texture was assigned successfully.

Depending on the overload you choose, you'll have to provide different values:
* `int type` is the ID of the entity. For an item, for example, you can get it from `Item.type`, `ItemID`, or `ModContent.ItemType<>()`.
* `Type entityClass` is the type of the class the entity belongs to. You can get it by using the `typeof()` keyword with the class or the `object.GetType()` method. (e.g, `typeof(NPC)` or `ModItem.GetType()`)
* `Entity entity` is the instance of the entity that you're working with, such as an `Item` or `NPC`.
* `ModType modType` is the class you're working on, such as a `ModItem` or `ModNPC`.

You can assign a glowmask at any point during the game, so long as it's after the glowmask has been registered. However, it's recommended you do it early so that you can access the glowmask whenever you need it.

If you assign a glowmask to an item, the glowmask slot will be stored in `Item.glowMask`. Ignore its documentation saying it doesn't work for modded items; Glowmask Helper changed that.

You may prefer to combine the registering and assigning of a glowmask, so for that, there's the `GlowmaskLoader.TryAddGlowmaskTexture` method. The glowmask slot is given to you through `out short glowmaskSlot` and the return value indicates if _assigning_ the glowmask was successful. **Registering the glowmask happens no matter what.**  
This method has the same restrictions as `RegisterGlowmaskTexture`.

## Getting a glowmask slot

If you need to access a glowmask you have previously registered during the game and you don't have access to the slot, you can get it using the `GlowmaskLoader.GetGlowmaskSlot` method. This method has 4 overloads: one takes the path to the glowmask texture as a parameter, and the other three take the same overload-specific parameters as `AssignGlowmaskTexture` (see [Assigning a glowmask](https://github.com/mimig298/GlowmaskHelper/wiki/Using-Glowmask-Helper#assigning-a-glowmask)). This method will return -1 if the glowmask you're looking for doesn't exist.

If you're working with an item, you can also get its glowmask slot from `Item.glowMask` if you assigned the glowmask. `AutoloadGlowmask` assigns it for you, so this is also available if that's what you used.

# Accessing a glowmask texture

If you need to access a glowmask texture, you can get it as an `Asset<Texture2D>` from `Terraria.GameContent.TextureAssets.GlowMask` using the glowmask slot as an index. Modded glowmask textures are already loaded, but vanilla ones may not be.