Farmer's Delight employs a list of [tags](https://mcforge.readthedocs.io/en/latest/utilities/tags/) to determine recipe and gameplay compatibility.

Below you'll find more details on each one, as of version **0.4.5** of the mod.

## Forge tags

Tags under the `forge` namespace are used on recipes, for cross-mod compatibility. Most of them are **not** official, but are used on other mods!

You can find all of them [clicking here!](https://github.com/vectorwing/FarmersDelight/tree/1.16.3/src/generated/resources/data/forge/tags/items)

### Item
- `tools/knives` - Knife-cutting recipes consult this tag instead of a "knife" tool type, to broaden compatibility with other modded knives.

## Mod tags

Tags under the `farmersdelight` namespace are used to dictate gameplay interactions, for the most part.

You can find all of them [clicking here!](https://github.com/vectorwing/FarmersDelight/tree/1.16.3/src/generated/resources/data/farmersdelight/tags)

### Block
- `heat_sources` - Blocks in this tag emit enough heat to **warm up** a Cooking Pot or Skillet to a boiling point, allowing it to cook meals. If the block has a LIT state (such as a Campfire), the mod will detect it, and only read heat if LIT is true.
- `tray_heat_sources` - Blocks in this tag are also included in `heat_sources` by default, but will display a **metal tray** to support the Cooking Pot or Skillet above them. This is purely for looks, as the pot may look like it's floating if the block isn't tall enough.
- `heat_conductors` - Blocks in this tag will **transfer heat** to the Cooking Pot and the Skillet, if placed **between** them and a block in the `heat_sources` tag. Defaults to the Hopper, and Create's Chute.
- `compost_activators` - Blocks in this tag will slightly **accelerate the decomposition of Organic Compost**, if placed adjacent to it in a 3x3x3 area.
- `unaffected_by_rich_soil` - Blocks in this tag will **not** be randomly boosted by Rich Soil when planted on it. Currently includes blocks where a boost would either be inconvenient or cause uncontrolled growth.

### Item
- `tools/knives` - An alternate tag for knives separated from the equivalent Forge tag. Used to determine items that possess the Knife's general functions in Farmer's Delight:
  - Scavenging for guaranteed or new drops from slain animals;
  - Harvesting straw from grassy plants (see `straw_harvesters`)
  - Interacting with cakes, pies and pumpkins on right-click.
- `straw_harvesters` - Items in this tag will be able to retrieve **Straw** when harvesting grassy plants or crops. By default, all `farmersdelight:tools/knives` are included here. This allows other knives, or even tools such as hoes or sickles, to be introduced for straw farming.
- `offhand_equipment` - Items in this tag are commonly held in the off-hand by players. The **Cutting Board** will consult this tag and prevent such items from being inserted into it from the off-hand. This stops accidental placements, such as putting a Shield when you wanted to use the main-hand item instead.
- `comfort_foods` - Items included here will grant 5 minutes of the **Comfort** buff when consumed. If you'd like one of your stews or meals to give this effect, just add it here! Effect length customization is being considered for future updates.
- `wolf_prey` - Items included in this tag are meats drop from animals hunted by Wolves. By default, this includes Sheep, Rabbit and Chicken. They are used to prepare **Dog Food** in a Cooking Pot.