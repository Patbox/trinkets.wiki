Trinkets is a large library with a lot of information to digest, and that can be overwhelming. There is, however, a
large group of people that just want to use it in a very simple way, and don't want to dive into all the specifics. This
guide is, therefore, an abridged easy getting started guide for adding your own trinkets.

### Slots

An important first step is adding the slots you want to use. Trinkets data is managed with data packs, so an extremely
basic understanding on how that works is fundamental. For a simple mod, you'll want to pick one of
the [default slots](https://github.com/emilyalexandra/trinkets/wiki/Default-Slots) for your item, though further
Trinkets documentation can explain how to add your own custom slots and slot groups. For this guide, `feet/aglet` will
be used. To enable a slot for players, you need to create a file in `data/trinkets/entities/`, it can be named whatever
you want, but it is suggested to be `[modid].json`. A simple file to add the aglet slot will look like this:

`data/trinkets/entities/guidemod.json`

```json
{
  "entities": [
    "player"
  ],
  "slots": [
    "feet/aglet"
  ]
}
```

When you boot up the game, you should notice that hovering over the feet slot in the inventory will pop up that slot
group, and the aglet slot will now be accessible. On to adding an item. The simplest way to register a trinket item is
to simple register an item that extends `TrinketItem`, like the example below:

```java
public class MyAglet extends Item implements TrinketCallback {
    private final Holder<Attribute> ringSlotModifier;

    public MyAglet(Properties properties) {
        super(properties);
        this.ringSlotModifier = SlotAttributes.createAttributeForSlot("hand/ring");
    }

    @Override
    public void forEachTrinketModifier(ItemStack stack, TrinketSlotAccess slot, LivingEntity entity, Identifier id,
                                       BiConsumer<Holder<Attribute>, AttributeModifier> consumer) {
        AttributeModifier speedModifier = new AttributeModifier(id.withSuffix("guidemod/movement_speed"), 0.1, AttributeModifier.Operation.ADD_MULTIPLIED_TOTAL);

        // +10% movement speed
        consumer.accept(Attributes.MOVEMENT_SPEED, speedModifier);

        // If the player has access to ring slots, this will give them an extra one
        consumer.accept(this.ringSlotModifier, new AttributeModifier(id.withSuffix("guidemod/ring_slot"), 1, AttributeModifier.Operation.ADD_VALUE));
    }
}
```

If you register this like any other item, it should work as a trinket when equipped in the aglet slot. But currently, it
cannot be equipped anywhere, because this has not been specified. Trinket slots, by default, validate items using item
tags, located at `data/trinkets/tags/item/[group]/[slot].json`. So for this example, adding this file work:

`data/trinkets/tags/item/feet/aglet.json`:

```json
{
  "replace": false,
  "values": [
    "guidemod:my_aglet"
  ]
}
```

In game, you should be able to equip an aglet that makes you run a bit faster and gives an extra ring slot, if paired
with a mod that enables rings for players.