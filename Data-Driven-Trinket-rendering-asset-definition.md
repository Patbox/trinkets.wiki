Since version 4.0.0-alpha.8+26.1, Trinkets Updated supports defining Trinket rendering purely with a resource pack. Rendering with code via TrinketRenderer is also an option in cases where you need more customized rendering.

# Defining Trinket client asset.
To define the Trinket asset, you first need to create a file within your resourcepack at `asset/<namespace>/trinkets/<path>.json`,
where you should replace the namespace and path with something unique to your mod/resourcepack. For in-file item selection the namespace and path do not matter (unless you override one from another mod), but for trinkets equipment component you will need to use it.

You can find some example definitions within [Trinket's Test Mod](https://github.com/Patbox/trinkets/tree/main/src/testmod/resources/assets/trinkets-testmod/trinkets), but for full definition you can continue reading.

Example mods trinkets rendered via json:

<img width="464" height="697" alt="image" src="https://github.com/user-attachments/assets/d4fb9ef3-abe4-4c62-8ede-093c4104f212" />


The file itself contains 2 main fields:
- `targets` - A list of ids and tags that this trinket asset definition should apply to.
- `render` - List of render actions applied when rendering this trinket. Each value in the list is a object with select type and parameters.

# Builtin supported types:
## Wings (`wings`):
Makes the player show elytra wings.
### Fields:
- `asset` - Optional field, can be an identifier pointing to Vanilla equipment definition or inlined list of layers only applied for wings. See [MC Wiki article for more info about the equipment definition](https://minecraft.wiki/w/Equipment). If not set it will default to value of items `equipable` component. Defaults to not set.
- `force` - Forces the wings to apply, even if other source of wings (trinket, vanilla elytra in chest slot, etc) is set. Defaults to false.

## Replace Equipment (`equipment_replace`):
Replaces currently worn equipment textures to selected ones.
### Fields:
- `asset` - Optional field, can be an identifier pointing to Vanilla equipment definition or inlined full equipment definition. See [MC Wiki article for more info about the equipment definition](https://minecraft.wiki/w/Equipment). If not set it will default to value of items `equipable` component. Defaults to not set.
- `equipment_slot` - Optional field, sets target slot for which the equipment should be replaced. If not set it will default to value of items `equipable` component. Defaults to not set.

## Item (`item`):
Renders trinket item stack on the player.
### Fields:
- `model_part` - Defines which entity model part this should be attached to. If entity wearing this trinket doesn't have it, the item will not render. Most important model parts name are `head`, `body`, `left_arm`, `right_arm`, `left_leg` and `right_leg`. Additionally you can also put `:main_hand` to attach to entity's main hand or `:off_hand` to attach to entity's off hand.
- `offset` - Optional field, defines where the item should render at compared to the model part. Takes a list of 3 floating point numbers (x, y, z) between -1 and 1, where -1 puts the model at the negative/backwards/downwards direction for select axis and 1 puts positive/forward/upward direction for select axis. If not set defaults to [0, 0, 0] aka the center.
- `transformation` - Optional field, defines an optional transformation applied to the model. Uses the vanilla transformation format, [which you can read about on MC Wiki](https://minecraft.wiki/w/Display). You can also use [Misode's Transformation Visualizer](https://misode.github.io/transformation/) to generate and preview it. If not set it will be skipped.
- `scale_target` - Optional field, defines how the rendered item should be scaled. It has many values, following the format of `none` (not applied), `x/y/z` (scales based on one of the values) `([x|y|z])_(min/max/stretch)`, with x|y|z allowing to select according which axis it should be sourced from, where `x` is only x, `xz` is xz and so on, and latter part defines how it should be applied (min takes minimum from values, `max` takes maximum and stretch makes it `stretch` using all provided axis). If not set it will be skipped.
- `display_context` - Optional field, selects the item display context which will be used for rendering this item ([see MC Wiki for more info](https://minecraft.wiki/w/Model)). If not set defaults to none.

## Model (`model`):
Renders a selected model on the player.
### Fields:
- `model_part` - Defines which entity model part this should be attached to. If entity wearing this trinket doesn't have it, the model will not render. Most important model parts name are `head`, `body`, `left_arm`, `right_arm`, `left_leg` and `right_leg`. Additionally you can also put `:main_hand` to attach to entity's main hand or `:off_hand` to attach to entity's off hand.
- `offset` - Optional field, defines where the item should render at compared to the entity model part. Takes a list of 3 floating point numbers (x, y, z) between -1 and 1, where -1 puts the model at the negative/backwards/downwards direction for select axis and 1 puts positive/forward/upward direction for select axis. If not set defaults to [0, 0, 0] aka the center.
- `transformation` - Optional field, defines an optional transformation applied to the model. Uses the vanilla transformation format, [which you can read about on MC Wiki](https://minecraft.wiki/w/Display). You can also use [Misode's Transformation Visualizer](https://misode.github.io/transformation/) to generate and preview it. If not set it will be skipped.
- `scale_target` - Optional field, defines how the rendered model should be scaled. It has many values, following the format of `none` (not applied), `x/y/z` (scales based on one of the values) `([x|y|z])_(min/max/stretch)`, with x|y|z allowing to select according which axis it should be sourced from, where `x` is only x, `xz` is xz and so on, and latter part defines how it should be applied (min takes minimum from values, `max` takes maximum and stretch makes it `stretch` using all provided axis). If not set it will be skipped.
- `model` - Identifier pointing to a vanilla model definition ([see MC Wiki](https://minecraft.wiki/w/Model)).
- `tints` - Optional field providing a list of tint values applied to the model ([see MC Wiki, as it uses same format as plain item model tints](https://minecraft.wiki/w/Items_model_definition)). If not set model won't be tinted.
- `centered` - Optional field, toggles whatever model centering should be enabled (changes the pivot from models [0, 0, 0] point to [8, 8, 8], similar to item models). Defaults to true.

## If in Group (`if_group`):
Selectively renders the trinket elements depending if the trinket is placed in select group.
### Fields:
- `group` - Name of the group to check against (usualy first part of the slot name, for example `head`, `body`, `legs`, `feet`).
- `then` - Optional field providing a list of render actions to render when the trinket is in select group.
- `else` - Optional field providing a list of render actions to render when the trinket is not in select group.

## If in slot (`if_slot`):
Selectively renders the trinket elements depending if the trinket is placed in a select slot.
### Fields:
- `slot` - Name of the slot to check against, for example `head/hat`, `body/back`, `legs/belt`, `feet/aglet`.
- `then` - Optional field providing a list of render actions to render when the trinket is in select slot.
- `else` - Optional field providing a list of render actions to render when the trinket is not in select slot.

