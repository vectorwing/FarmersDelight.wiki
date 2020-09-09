The **Cooking Pot** is similar to a Furnace, but with six slots for ingredients and one for a container. If you're converting a normal crafting recipe for a bowl food into a cooking recipe, keep in mind that the bowl should ideally **not** be an ingredient, but rather the container, as documented below.

## Template

```
{
  "type": "farmersdelight:cooking",
  "ingredients": [
    {
      "item": "namespace:your_item"
    },
    {
      "item": "namespace:your_tag"
    },
    [
      {"item": "namespace:item_variant_1"},
      {"item": "namespace:item_variant_2"}
    ]
  ],
  "result": {
    "item": "namespace:your_result"
  },
  "container": {
    "item": "namespace:your_container"
  },
  "cookingtime": 200
}
```

## Elements

**Required:**
* **ingredients:** Up to six different entries specifying the ingredients that go into the pot. Accepts items, tags and similar.
* **result:** The resulting meal. Any item can be prepared, but items without a coded or overriden container will not be held into the pot, dropping to output.

**Optional:**
* **container:** An override for the item's container. If specified, the Cooking Pot will hold the result, serving it only in the item specified here.
* **cookingtime:** An override for the time taken, in ticks, for the meal to be prepared. Default is 200 ticks (10 seconds).