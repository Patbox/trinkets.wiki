### Entity Slots
Entity slot files define what slots an entity has available.
By default, entities have access to no slots, so they need to be added in order to be used.
Simple mods will likely only need to add some of the default slots to entities for use and not need to make their own.
The default slots can be found [here](https://github.com/emilyalexandra/trinkets/wiki/Default-Slots).
These files are loaded from `data/trinkets/entities/[id].json`
| Field | Description |
| --- | --- |
| `replace` | Either `true` or `false`. Defaults to `false`. When `true`, lower level datapack modifications will be replaced. Useful for datapacks or modpacks that completely replace slot information. |
| `slots` | An array of string slot IDs in the format `group/slot`. |
| `entities` | An array of string entity IDs to apply to. `player` for players. |

This following example will add the default belt, aglet, and ring slots to all players:
```json
{
  "entities": [
    "player"
  ],
  "slots": [
    "legs/belt",
    "feet/aglet",
    "hand/ring"
  ]
}
```

### Slot Tags
By default, slots only accept items in the corresponding slot tag. Slot tags are located at `data/trinkets/tags/items/[group]/[slot].json` and are simple item tags.

### Slots
Trinkets provides a collection of common slots, including slot textures, translation keys, and basic data.
These can be found [here](https://github.com/emilyalexandra/trinkets/wiki/Default-Slots).
However, Trinkets also supports letting mod and modpack makers create their own slots and slot groups for arbitrary usage.
Slots require a bit of data, but the first step is the json file, which are loaded from `data/trinkets/slots/[group]/[slot].json`. Do note that all slots are required to be part of a slot group, which are automatically constructed from name but can have additional data.
| Field | Description |
| --- | --- |
| `replace` | Either `true` or `false`. Defaults to `false`. When `true`, lower level datapack modifications will be replaced. Useful for datapacks or modpacks that completely replace slot information. |
| `amount` | The amount of slots of this type to add, defaults to `1`. Duplicates extend vertically. This value can be adjusted using EAMs in game. |
| `order` | The ordering number, used for positioning withing slot groups. |
| `icon` | The icon to use for an empty slot of this type. For instance, rings use `trinkets:item/empty_trinket_slot_ring`. |
| `drop_rule` | The default behavior for dropping items from these slots. Items can override this behavior. One of `ALWAYS_KEEP`, `ALWAYS_DROP`, `DEFAULT`, or `DESTROY`. |
| `validators` | A list of identifiers in the validator registry for determining what items can go into this slot. The default available validators are `trinkets:all`, `trinkets:none`, and `trinkets:tag`, however, more can be added by mods for specialized use. If not provided, defaults to `trinkets:tag`, only allowing items with the slot tag. |
| `quick_move` | A list of identifiers in the quick move registry for determining when items can be quick moved (also known as shift clicked) into the slot. Only applied to items that are always valid to be inside of the slots. The default available quick move predicates are `trinkets:always` and `trinkets:never`, however, more can be added by mods for specialized use. If not provided, defaults to `trinkets:all`.

New slots will also require lang entries, which can be provided using the translation key format `trinkets.slot.[group].[slot]`.

An example of the builtin `hand/ring` slot
```json
{
  "icon": "trinkets:item/empty_trinket_slot_ring"
}
```

### Slot Groups
In addition to slots, slot groups can be modified, though don't require data by default. Slot group configuration is located at `data/trinkets/slots/[group]/group.json`.
| Field | Description |
| --- | --- |
| `default_slot` | A string name representing which slot should be the "default" slot, displayed when the rest of the group is hidden. Mutually exclusive with `slot_id`. |
| `slot_id` | The raw slot id to place a group over. It is very unlikely that anyone other than a Trinkets developer will need to use this, but is documented for posterity. Mutually exclusive with `default_slot`. |










