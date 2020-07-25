**Capabilities** (referring to _Forge_ capabilities) are properties of module variants, which may allow integration with another mod. They are best combined with one or more [Traits](https://github.com/eutropius225/Tetraits/wiki/Traits) that provide functionality. 

Capabilities are specified in the module JSON, in one of the variants.

For example, in tetra/modules/double/basic_pickaxe.json, you may have:

```json
{
  "variants": [
    {
      "key": "basic_pickaxe/psimetal",
      "durability": 115,
      "integrity": -2,
      "magicCapacity": 14,
      "damage": 3,
      "attackSpeed": -0.2,
      "glyph": {
        "tint": "iron_glyph",
        "textureX": 176
      },
      "models": [
        {
          "location": "tetra:items/module/double/head/basic_pickaxe/metal",
          "tint": "0000ff"
        }
      ],
      "capabilities": {
        "pickaxe": [3, 5]
      },
      "tetraits": {
        "traits": {
          "psi:equipment": [true, true],
          "psi:tool": true
        },
        "capabilities": {
          "psi:equipment": 12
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
          "psi:equipment": [true, true],
          "psi:tool": true
        },
        "capabilities": {
          "psi:equipment": 12
        }
      }
```

section is unique to Tetraits, and is where capabilities can be defined. The format is as such:

```json
"tetraits": {
  "capabilities": {
    "namespaceA:capA": <data>,
    "namespaceB:capB": <data>
  }
}
```
Where `<data>` depends on the capability.

The `"tetraits"` block can contain both Capabilities and [Traits](https://github.com/eutropius225/Tetraits/wiki/Traits).

Putting `null` for `<data>` is the same as not including the entry at all, so even if the capability doesn't require extra data, you should put something, like `true`, for example.

There is one capability that comes by default:
* `psi:equipment`: imitate a tool from Psi, in terms of holding and setting Psi spells. This won't do much without the `psi:sword` or `psi:tool` traits, and the tooltip won't show without the `psi:equipment` trait.

You can also create your own capabilities!

`<instance>` is the root folder of your Minecraft instance, where `<instance>/mods` is the mods folder.

Capabilities, like Traits, are written in [*Clojure*](https://github.com/eutropius225/Tetraits/wiki/Getting-Started-with-Clojure), and can be found in `<instance>/tetraits/capabilities/`. There, you may see the builtin capabilities, which can even be amended or removed.

When making a new capability, its location should be `<instance>/tetraits/capabilities/<namespace>/<path>.clj`.
This capability will be referred to as `<namespace>:<path>`. Note that you can make other folders within your `<namespace>` folder,
if you wish to organise your capabilities.

Your script should return an `IFn`, such as with the [`fn`](https://clojuredocs.org/clojure.core/fn) macro.

The function is expected to take five parameters: `stack`, `cap`, `side`, `cache` and `data`.

* `stack` - the ItemStack that is the tool
* `cap` - the Forge Capability that is being requested
* `side` - the side the capability is being requested for
    * This will more than likely be `nil`, but its meaning varies by the capability being requested.
* `cache` - an `IFn` that allows for caching an instance of a capability
    * This function lets you keep a reference to anything you need.
      Typically, this would be an object that implements the capability, but you can store anything in it.

    * Invoke with one parameter `(cache <object>)` to store something in the cache.
    * Invoke with no parameters `(cache)` to retrieve whatever is stored in the cache.
        * If nothing has been cached yet, this will return `nil`.
* `data` - the data serialized from `<data>`
    * May be a map, array, or a json primitive (but never `null`/`nil`).

Your function is expected to return an object, which is the type parameter of `cap`, or `nil` if the tool doesn't have the given Forge Capability.

What this means, is if you wish to attach the Forge Capability declared like [this](https://github.com/Vazkii/Psi/blob/663b8ae99ddc956f46e71d965246cd0afe22102f/src/main/java/vazkii/psi/api/PsiAPI.java#L76),
then you should check if
```clj
(= cap vazkii.psi.api.PsiAPI/SOCKETABLE_CAPABILITY)
```
and return an `ISocketable` if it is so.

The easiest way to do this, if the expected return type is an interface, is to use the
[`reify`](https://clojuredocs.org/clojure.core/reify) macro.

If the expected return type is *not* just an interface, then you may wish to use the
[`proxy`](https://clojuredocs.org/clojure.core/proxy) macro instead.

The builtin capabilities can be found [here](https://github.com/eutropius225/Tetraits/tree/master/src/main/resources/tetraits/builtin/capabilities/), for reference.