**Traits** are properties of module variants, which perform functionality of their own.

Traits are specified in the module JSON, in one of the variants.

For example, in `tetra/modules/double/basic_pickaxe.json`, you may have:

```json
{
  "variants": [
    {
      "key": "basic_pickaxe/manasteel",
      "durability": 115,
      "integrity": -2,
      "magicCapacity": 14,
      "damage": 3,
      "attackSpeed": -0.2,
      "glyph": {
        "tint": "iron_glyph",
        "textureX": 176
      },
      "models": [{
        "location": "tetra:items/module/double/head/basic_pickaxe/metal",
        "tint": "0000ff"
      }],
      "capabilities": {
        "pickaxe": [3, 5]
      },
      "tetraits": {
        "traits": {
          "botania:mana_regen": 60
        }
      }
    }
  ]
}
```
Where `"variants"` is the list of module variants.

The

```json
      "tetraits": {
        "traits": {
          "botania:mana_regen": 60
        }
      }
```

section is unique to Tetraits, and is where traits can be defined. The format is as such:

```json
"tetraits": {
  "traits": {
    "namespaceA:traitA": <data>,
    "namespaceB:traitB": <data>
  }
}
```

Where `<data>` depends on the trait.

The `"tetraits"` block can contain both Traits and [Capabilities](https://github.com/eutropius225/Tetraits/wiki/Capabilities).

Putting `null` for `<data>` is the same as not including the entry at all, so even if the trait doesn't require extra data, you should put something, like `true`, for example.

There are several traits that come by default:
* `botania:mana_regen`: regenerate one point of durability each tick if the tool is damaged, consuming `<data>` mana for each point of durability restored. The mana value is in μmp (micro mana pools).
* `botania:blade_beam`: fire a beam when the tool is swung, like the Terra Blade. This consumes 100 μmp, or damages the tool if that is not available. If combined with `botania:mana_regen`, it is recommended that it the latter be set to consume 100 μmp per point of durability, to avoid any funny business. `<data>` is ignored.
* `psi:equipment`: imitate a tool from Psi, in terms of psi regeneration and/or spell tooltip. `<data>` is a list of the form `[<doRegen>, <addTooltip>]`. `<data>` is ignored.

  For example, `"psi:equipment": [true, false]` would enable `doRegen`, but not `addTooltip`.

  * If `<doRegen>` is not `false` or `null`, regenerate one point of durability each tick while the tool is not selected, and the player is above 50% psi. This consumes 150 psi.
  * If `<addTooltip>` is not `false` or `nill`, add a tooltip with the name of the selected spell. This will just show no selected spell if the tool cannot [handle spells](https://github.com/eutropius225/Tetraits/wiki/Capabilities).
* `psi:sword`: activate spells when hitting a mob, like the Psimetal Sword. If the tool can't [handle spells](https://github.com/eutropius225/Tetraits/wiki/Capabilities), this won't do anything. `<data>` is ignored.
* `psi:tool`: activate spells when mining a block, like the Psimetal tools. If the tool can't [handle spells](https://github.com/eutropius225/Tetraits/wiki/Capabilities), this won't do anything. `<data>` is ignored.

You can also create your own traits!

`<instance>` is the root folder of your Minecraft instance, where `<instance>/mods` is the mods folder.

Traits are written in [*Clojure*](https://github.com/eutropius225/Tetraits/wiki/Getting-Started-with-Clojure), and can be found in `<instance>/tetraits/traits/`. There, you may see the builtin traits, which can even be amended or removed.

When making a new trait, its location should be `<instance>/tetraits/traits/<namespace>/<path>.clj`.
This trait will be referred to as `<namespace>:<path>`. Note that you can make other folders within your `<namespace>` folder,
if you wish to organise your traits.

Your script should return an `IFn`, such as with the [`fn`](https://clojuredocs.org/clojure.core/fn) macro.

The function is expected to take two parameters: `evt` and `data`.

* `evt` - the name of the event
* `data` - the data serialized from `<data>`
    * May be a map, array, or a json primitive (but never `null`/`nil`).

Your function is expected to return an `IFn`, or `nil` itself, which will be called with a different set of parameters depending on the event.

A list of events can be found [here](https://github.com/eutropius225/Tetraits/blob/master/src/main/java/eutros/tetraits/handler/TraitHandler.java),
which also details the parameters each event takes.

The builtin traits can be found [here](https://github.com/eutropius225/Tetraits/tree/master/src/main/resources/tetraits/builtin/traits/), for reference.