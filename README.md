# Kitchen weights data

Grams per US cup for 46 cooking and baking ingredients, as CSV and JSON. Made for recipe scalers, meal planners and anyone converting an American recipe to a kitchen scale.

## Files

- `grams-per-cup.csv`
- `grams-per-cup.json`, the same values keyed by ingredient

## Example

```js
const weights = require("./grams-per-cup.json");
const cupsToGrams = (item, cups) => weights[item] * cups;

cupsToGrams("All-purpose flour", 2.5); // 312.5
```

For tablespoons divide the cup value by 16, and for teaspoons by 48.

## Values

| Ingredient | Grams per cup |
|---|---|
| All-purpose flour | 125 |
| Bread flour | 137 |
| Whole wheat flour | 120 |
| Cake flour (unsifted, dipped) | 137 |
| Chickpea flour (besan) | 92 |
| White rice flour | 158 |
| Semolina | 167 |
| Cornmeal (yellow) | 122 |
| Cornstarch | 128 |
| Granulated sugar | 200 |
| Brown sugar (packed) | 220 |
| Brown sugar (unpacked) | 145 |
| Powdered sugar (unsifted) | 120 |
| Powdered sugar (sifted) | 100 |
| Honey | 339 |
| Maple syrup | 315 |
| Molasses | 337 |
| Butter | 227 |
| Vegetable or canola oil | 218 |
| Olive oil | 216 |
| Coconut oil | 218 |
| Whole milk | 244 |
| Heavy cream (liquid) | 238 |
| Sour cream | 230 |
| Plain yogurt (whole milk) | 245 |
| Cream cheese | 232 |
| Peanut butter (smooth) | 258 |
| Cocoa powder (unsweetened) | 86 |
| Chocolate chips (regular) | 168 |
| Rolled oats | 81 |
| White rice, uncooked (long-grain) | 185 |
| Brown rice, uncooked (long-grain) | 185 |
| Quinoa, uncooked | 170 |
| Lentils, uncooked | 192 |
| Shredded cheddar | 113 |
| Grated parmesan | 100 |
| Dry breadcrumbs | 108 |
| Shredded coconut (sweetened) | 93 |
| Raisins (not packed) | 145 |
| Walnuts (chopped) | 117 |
| Almonds (whole, blanched) | 145 |
| Sesame seeds | 144 |
| Table salt | 292 |
| Baking powder | 221 |
| Baking soda | 221 |
| Water | 237 |

## How accurate is this?

The values are for a level US cup, based on USDA FoodData Central. How you fill the cup changes the result, flour most of all, so weigh the ingredient when precision matters.

The table is kept by RecipeFab. To convert an amount without code, use the [grams to cups converter](https://recipefab.com/kitchen-calculators/grams-to-cups-converter/), which also lists its sources.

Corrections are welcome as issues.
