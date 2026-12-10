# Notice — Australian basic foods data

`afcd.json` in this folder is a converted copy of the **Australian Food Composition Database – Release 3**,
published by Food Standards Australia New Zealand (FSANZ), retrieved 2026-11-02 from
https://www.foodstandards.gov.au/science-data/food-nutrient-databases/afcd/australian-food-composition-database-download-excel-files. Typical portion sizes for fruit and vegetables come
from the **AUSNUT 2023 – Food measures** (https://www.foodstandards.gov.au/sites/default/files/2025-08/AUSNUT%202023%20-%20Food%20measures.xlsx),
joined on the Public Food Key, retrieved the same day.

Citation: Food Standards Australia New Zealand (2025). Australian Food Composition Database – Release 3. Canberra: FSANZ.

## Licence

FSANZ publishes this data under the **FSANZ Data User Licence Agreement**
(https://www.foodstandards.gov.au/science-data/monitoringnutrients/afcd/datauserlicenceagreement), based on Creative Commons Attribution-ShareAlike
3.0 Australia. This converted copy is distributed under the same licence,
as the share-alike condition requires. Nothing here implies that FSANZ
endorses this app, and the FSANZ logo is not used.

Required statements:

> There are limitations associated with food composition databases. Food composition data used in the database or databases may represent an average of the nutrient content of a particular sample of foods and ingredients, determined at a particular time. The nutrient composition of foods and ingredients can vary substantially between batches and brands because of a number of factors, including changes in season, processing practices and ingredient source, and methods of calculation.

> This data is based on Australian data and Australian data may not be appropriate for use in other countries.

## What changed from the original

- Trimmed the 58 AFCD nutrient columns to the 19 the app shows (see `columns`).
- Added kcal (derived from kJ, see `derived`).
- Beverages and other liquids carry the per-100 mL profile (`u` = "ml"); everything else per 100 g.
- Added a plain-food rank per food (`pl`, 0 = plainest) from the name alone so search can lead with the plain form; a deterministic rule, no data change.
- Attached one AUSNUT 2023 measure as the typical size of a fruit or vegetable (`ts`), with its measure id.
- Set a brand field (`b`) from a trailing bracketed brand in the FSANZ name, e.g. "(Sanitarium Weet Bix)"; the name itself is unchanged.
- Converted to JSON with short keys.

Derived value: kcal = kJ ÷ 4.184, rounded to one decimal — the only value in this file FSANZ did not publish.

## Typical sizes borrowed from the generic food (L14b rule 2)

A raw variety with no FSANZ measure of its own carries FSANZ's measure for
the generic food of the same name; the app's source line says so.

- Apple, bonza, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, fuji, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, golden delicious, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, granny-smith, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, jonathan, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, pink lady, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, red delicious, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Apple, royal gala, unpeeled, raw: 1 medium apple (165.6 g) — FSANZ AUSNUT 2023 food measures, measure 44123 (borrowed from the generic apple: Apple, red skin, unpeeled, raw, F000110)
- Cucumber, Lebanese, unpeeled, raw: ½ cup, sliced (52 g) — USDA FoodData Central SR Legacy, FDC 168409 (Cucumber, with peel, raw), ½ cup slices = 52 g (borrowed from the generic cucumber: Cucumber, common, unpeeled, raw, F003320)
- Cucumber, telegraph, unpeeled, raw: ½ cup, sliced (52 g) — USDA FoodData Central SR Legacy, FDC 168409 (Cucumber, with peel, raw), ½ cup slices = 52 g (borrowed from the generic cucumber: Cucumber, common, unpeeled, raw, F003320)
- Grape, black muscatel (muscat), raw: 1 cup (151 g) — USDA FoodData Central SR Legacy, FDC 174683 (Grapes, red or green (European type, such as Thompson seedless), raw), 1 cup = 151 g (borrowed from the generic grape: Grape, green, raw, F004260)
- Grape, black sultana, raw: 1 cup (151 g) — USDA FoodData Central SR Legacy, FDC 174683 (Grapes, red or green (European type, such as Thompson seedless), raw), 1 cup = 151 g (borrowed from the generic grape: Grape, green, raw, F004260)
- Grape, cornichon, raw: 1 cup (151 g) — USDA FoodData Central SR Legacy, FDC 174683 (Grapes, red or green (European type, such as Thompson seedless), raw), 1 cup = 151 g (borrowed from the generic grape: Grape, green, raw, F004260)
- Grape, red globe, raw: 1 cup (151 g) — USDA FoodData Central SR Legacy, FDC 174683 (Grapes, red or green (European type, such as Thompson seedless), raw), 1 cup = 151 g (borrowed from the generic grape: Grape, green, raw, F004260)
- Grape, waltham cross, raw: 1 cup (151 g) — USDA FoodData Central SR Legacy, FDC 174683 (Grapes, red or green (European type, such as Thompson seedless), raw), 1 cup = 151 g (borrowed from the generic grape: Grape, green, raw, F004260)
- Melon, honey dew, white skin, peeled, raw: 1 cup, diced (170 g) — USDA FoodData Central SR Legacy, FDC 169911 (Melons, honeydew, raw), 1 cup, diced (approx 20 pieces per cup) = 170 g (borrowed from the generic melon: Melon, honey dew, peeled, raw, F005515)
- Melon, honey dew, yellow skin, peeled, raw: 1 cup, diced (170 g) — USDA FoodData Central SR Legacy, FDC 169911 (Melons, honeydew, raw), 1 cup, diced (approx 20 pieces per cup) = 170 g (borrowed from the generic melon: Melon, honey dew, peeled, raw, F005515)
- Mushroom, common, vitamin D enhanced, fresh, raw: 1 medium mushroom (35 g) — FSANZ AUSNUT 2023 food measures, measure 47581 (borrowed from the generic mushroom: Mushroom, common, fresh, raw, F005946)
- Orange, navel, peeled, raw: 1 small/medium orange (123.2 g) — FSANZ AUSNUT 2023 food measures, measure 44390 (borrowed from the generic orange: Orange, peeled, raw, F006277)
- Orange, valencia, peeled, raw: 1 small/medium orange (123.2 g) — FSANZ AUSNUT 2023 food measures, measure 44390 (borrowed from the generic orange: Orange, peeled, raw, F006277)
- Parsley, curly, fresh, raw: 1 bunch (40 g) — FSANZ AUSNUT 2023 food measures, measure 47661 (borrowed from the generic parsley: Parsley, continental, fresh, raw, F006321)
- Potato, coliban, peeled, raw: 1 medium potato (226.1 g) — FSANZ AUSNUT 2023 food measures, measure 47694 (borrowed from the generic potato: Potato, red skin, peeled, raw, F007368)
- Potato, desiree, peeled, raw: 1 medium potato (226.1 g) — FSANZ AUSNUT 2023 food measures, measure 47694 (borrowed from the generic potato: Potato, red skin, peeled, raw, F007368)
- Potato, new, peeled, raw: 1 medium potato (226.1 g) — FSANZ AUSNUT 2023 food measures, measure 47694 (borrowed from the generic potato: Potato, red skin, peeled, raw, F007368)
- Potato, pontiac, peeled, raw: 1 medium potato (226.1 g) — FSANZ AUSNUT 2023 food measures, measure 47694 (borrowed from the generic potato: Potato, red skin, peeled, raw, F007368)
- Potato, sebago, peeled, raw: 1 medium potato (226.1 g) — FSANZ AUSNUT 2023 food measures, measure 47694 (borrowed from the generic potato: Potato, red skin, peeled, raw, F007368)
- Radish, white skinned, peeled, raw: 1 radish (20 g) — FSANZ AUSNUT 2023 food measures, measure 47830 (borrowed from the generic radish: Radish, red skinned, unpeeled, raw, F007606)
- Onion, mature, red skinned, raw: 1 medium onion (142 g) — FSANZ AUSNUT 2023 food measures, measure 47622 (borrowed from the generic onion: Onion, mature, brown skinned, peeled, raw, F006225)
- Avocado, shepard, raw: 1 medium avocado (159 g) — FSANZ AUSNUT 2023 food measures, measure 47187 (borrowed from the generic avocado: Avocado, hass, raw, F000162)
- Cucumber, Lebanese, peeled, raw: ½ cup, sliced (52 g) — USDA FoodData Central SR Legacy, FDC 168409 (Cucumber, with peel, raw), ½ cup slices = 52 g (borrowed from the generic cucumber: Cucumber, common, unpeeled, raw, F003320)
- Grapefruit, pink flesh, peeled, raw: 1 medium grapefruit (258 g) — FSANZ AUSNUT 2023 food measures, measure 44294 (borrowed from the generic grapefruit: Grapefruit, yellow flesh, peeled, raw, F004262)

## Typical sizes from USDA FoodData Central (L14b rule 4)

Only raw, common fruit and vegetables with no FSANZ whole-unit or serve
measure. USDA FoodData Central, SR Legacy (April 2018), https://fdc.nal.usda.gov/fdc-datasets/FoodData_Central_sr_legacy_food_csv_2018-04.zip, public domain,
retrieved 2026-11-02.

| FSANZ food | USDA food | USDA portion | Weight | Shown as |
|---|---|---|---|---|
| F009193 Tomato, common, raw | FDC 170457 Tomatoes, red, ripe, raw, year round average | 1 medium whole (2-3/5" dia) | 123 g | 1 medium tomato |
| F009190 Tomato, cherry, raw | FDC 170457 Tomatoes, red, ripe, raw, year round average | 1 cup cherry tomatoes | 149 g | 1 cup cherry tomatoes |
| F003320 Cucumber, common, unpeeled, raw | FDC 168409 Cucumber, with peel, raw | ½ cup slices | 52 g | ½ cup, sliced |
| F003319 Cucumber, common, peeled, raw | FDC 169225 Cucumber, peeled, raw | 1 medium | 201 g | 1 medium cucumber |
| F001905 Broccoli, fresh, raw | FDC 170379 Broccoli, raw | 1 cup chopped | 91 g | 1 cup, chopped |
| F002378 Cauliflower, fresh, raw | FDC 169986 Cauliflower, raw | 1 cup chopped (1/2" pieces) | 107 g | 1 cup, chopped |
| F008749 Spinach, baby, fresh, raw | FDC 168462 Spinach, raw | 1 cup | 30 g | 1 cup |
| F007535 Pumpkin, butternut, peeled, fresh, raw | FDC 169295 Squash, winter, butternut, raw | 1 cup, cubes | 140 g | 1 cup, cubes |
| F000431 Bean, green, fresh, raw | FDC 169961 Beans, snap, green, raw | 1 cup 1/2" pieces | 100 g | 1 cup |
| F005191 Lettuce, cos, raw | FDC 169247 Lettuce, cos or romaine, raw | 1 cup shredded | 47 g | 1 cup, shredded |
| F005192 Lettuce, iceberg, raw | FDC 169248 Lettuce, iceberg (includes crisphead types), raw | 1 cup shredded | 72 g | 1 cup, shredded |
| F006702 Pineapple, peeled, raw | FDC 169124 Pineapple, raw, all varieties | 1 cup, chunks | 165 g | 1 cup, chunks |
| F005520 Melon, watermelon, peeled, raw | FDC 167765 Watermelon, raw | 1 cup, diced | 152 g | 1 cup, diced |
| F005519 Melon, rockmelon, peeled, raw | FDC 169092 Melons, cantaloupe, raw | 1 cup, diced | 156 g | 1 cup, diced |
| F004260 Grape, green, raw | FDC 174683 Grapes, red or green (European type, such as Thompson seedless), raw | 1 cup | 151 g | 1 cup |
| F005515 Melon, honey dew, peeled, raw | FDC 169911 Melons, honeydew, raw | 1 cup, diced (approx 20 pieces per cup) | 170 g | 1 cup, diced |
| F007555 Pumpkin, peeled, fresh, raw | FDC 168448 Pumpkin, raw | 1 cup (1" cubes) | 116 g | 1 cup, cubes |
| F006585 Pear, brown skin, unpeeled, raw | FDC 169118 Pears, raw | 1 medium | 178 g | 1 medium pear |
| F006601 Pear, green skin, unpeeled, raw | FDC 169118 Pears, raw | 1 medium | 178 g | 1 medium pear |
| F006606 Pear, Packham's triumph, unpeeled, raw | FDC 169118 Pears, raw | 1 medium | 178 g | 1 medium pear |
| F006612 Pear, William Bartlett, unpeeled, raw | FDC 169118 Pears, raw | 1 medium | 178 g | 1 medium pear |
| F002015 Cabbage, white, raw | FDC 169975 Cabbage, raw | 1 cup, shredded | 70 g | 1 cup, shredded |
| F002006 Cabbage, red, raw | FDC 169977 Cabbage, red, raw | 1 cup, shredded | 70 g | 1 cup, shredded |

## Coverage

- Foods: 1588 (liquids per 100 mL: 213)
- Fruit and vegetables: 395; with an official typical
  size: 177; grams-only (no whole-unit measure published):
  218

Grams-only fruit and vegetables:
- F000089 Apple, dried
- F000122 Apricot, canned in pear juice
- F000123 Apricot, canned in pear juice, drained
- F000124 Apricot, canned in pear juice, juice only
- F000130 Apricot, dried
- F000141 Artichoke heart, canned in brine, drained
- F000149 Asparagus, canned in brine, drained
- F000155 Asparagus, green, raw
- F000253 Bamboo shoot, canned in water, heated, drained
- F000257 Banana chip
- F000416 Bean, broad, dried
- F000418 Bean, broad, fresh, boiled, drained
- F000419 Bean, broad, fresh, raw
- F000421 Bean, butter, fresh, boiled, drained
- F000422 Bean, butter, fresh, raw
- F000428 Bean, green, fresh, cooked, no added fat
- F000430 Bean, green, fresh, boiled, drained
- F000434 Bean, green, frozen, boiled, drained
- F000446 Bean, mung, whole, dried, uncooked
- F000452 Bean, red kidney, fresh, boiled, drained
- F000453 Bean, red kidney, fresh, raw
- F001013 Beetroot, fresh, purple, peeled, baked, no added fat
- F001266 Blackberry, purchased frozen
- F001289 Blueberry, purchased frozen
- F001300 Bok choy, fried, no added fat
- F001301 Bok choy, raw
- F001302 Bok choy, steamed
- F001899 Broccoli, fresh, baked, no added fat
- F001900 Broccoli, fresh, boiled, drained
- F001904 Broccoli, fresh, microwaved
- F001913 Brussels sprout, fresh, boiled, drained
- F001914 Brussels sprout, fresh, raw
- F001988 Cabbage, Chinese flowering, boiled, drained
- F001993 Cabbage, Chinese, boiled, drained
- F001996 Cabbage, Chinese, raw
- F001997 Cabbage, mustard, boiled, drained
- F001998 Cabbage, mustard, raw
- F002003 Cabbage, red, boiled, drained
- F002009 Cabbage, savoy, boiled, drained
- F002010 Cabbage, savoy, raw
- F002014 Cabbage, white, boiled, drained
- F002238 Capsicum, green, fresh, fried, no added fat
- F002246 Capsicum, red, fresh, fried, no added fat
- F002263 Carrot, baby, baked, no added fat
- F002265 Carrot, baby, peeled, fresh, boiled, drained
- F002266 Carrot, baby, peeled, fresh, raw
- F002285 Cassava, peeled, fresh, boiled, drained
- F002286 Cassava, peeled, fresh, raw
- F002287 Cassava, white flesh, peeled, fresh, boiled, drained
- F002288 Cassava, white flesh, peeled, fresh, raw
- F002289 Cassava, yellow flesh, peeled, fresh, boiled, drained
- F002290 Cassava, yellow flesh, peeled, fresh, raw
- F002374 Cauliflower, fresh, baked, no added fat
- F002377 Cauliflower, fresh, boiled, drained
- F002389 Celery, fresh, fried, no added fat
- F002513 Cherry, black, canned in syrup
- F002514 Cherry, black, canned in syrup, drained
- F002517 Cherry, black, canned in syrup, syrup only
- F002522 Cherry, raw
- F002883 Chicory, boiled, drained
- F002884 Chicory, raw
- F002894 Chilli (chili), green, fried, no added fat
- F002896 Chilli (chili), green, raw
- F002900 Chilli (chili), red, fried, no added fat
- F002901 Chilli (chili), red, raw
- F002907 Chives, raw
- F003201 Corn, kernels, purchased frozen, boiled, drained
- F003202 Corn, kernels, purchased frozen, raw
- F003220 Corn, kernels, canned in brine, drained
- F003248 Cranberry, dried, sweetened
- F003249 Cranberry, raw
- F003328 Cumquat (kumquat), raw
- F003331 Currant, dried
- F003496 Date, dried
- F003509 Dill, fresh, raw
- F003761 Eggplant, unpeeled, fresh, raw
- F003784 Endive, fresh, raw
- F003832 Fig, dried
- F004141 Fruit salad, canned in fruit juice
- F004142 Fruit salad, canned in fruit juice, drained
- F004143 Fruit salad, canned in fruit juice, juice only
- F004192 Garlic, peeled, fresh, fried, no added fat
- F004193 Garlic, peeled, fresh, raw
- F004212 Ginger, peeled, fresh, fried, no added fat
- F004213 Ginger, peeled, fresh, raw
- F004244 Goji berry, dried
- F004594 Jackfruit, peeled, raw
- F004819 Kohlrabi, peeled, fresh, boiled, drained
- F004820 Kohlrabi, peeled, fresh, raw
- F005163 Leek, fresh, fried, no added fat
- F005172 Lemon peel, raw
- F005193 Lettuce, mignonette, raw
- F005244 Loquat, peeled, raw
- F005255 Lychee, peeled, raw
- F005288 Mandarin, canned in syrup
- F005289 Mandarin, canned in syrup, drained
- F005292 Mandarin, canned in syrup, syrup only
- F005300 Mango, pulped, canned
- F005712 Mixed dried fruit
- F005813 Mixed vegetables, purchased frozen, carrot, corn & pea/bean, boiled, drained
- F005916 Mulberry, raw
- F005948 Mushroom, common, vitamin D enhanced, fresh, fried, no added fat
- F006194 Okra, boiled, drained
- F006195 Okra, raw
- F006224 Onion, mature, brown skinned, peeled, fresh, fried, no added fat
- F006249 Onion, spring, fresh, fried, no added fat
- F006250 Onion, spring, fresh, raw
- F006332 Passionfruit, pulp, canned
- F006333 Passionfruit, raw
- F006528 Pawpaw (papaya), peeled, raw
- F006535 Pea, green, fresh, boiled, drained
- F006536 Pea, green, fresh, raw
- F006538 Pea, green, frozen, boiled, drained
- F006541 Pea, green, whole, dried
- F006545 Pea, yellow, whole, dried
- F006555 Peach, canned in pear juice, juice only
- F006595 Pear, canned in pear juice, juice only
- F006710 Pineapple, canned in pineapple juice, juice only
- F006713 Pineapple, canned in syrup, syrup only
- F006825 Plum, dark, canned in syrup
- F006827 Plum, dark, canned in syrup, syrup only
- F006830 Plum, salted
- F007235 Potato, chips, regular, fast food outlet, deep fried, blended oil, salted
- F007242 Potato, chips, regular, purchased frozen, baked, no added fat
- F007244 Potato, coliban, peeled, baked, no added fat
- F007245 Potato, coliban, peeled, boiled, drained
- F007250 Potato, desiree, peeled, baked, no added fat
- F007252 Potato, desiree, peeled, boiled, drained
- F007269 Potato, fries, fast food outlet, deep fried, monounsaturated oil, salted
- F007279 Potato, fries, independent takeaway outlet, deep fried, blended oil, salted
- F007305 Potato, new, peeled, baked, no added fat
- F007306 Potato, new, peeled, boiled, drained
- F007314 Potato, pale skin, peeled, baked, no added fat
- F007320 Potato, pale skin, peeled, boiled, drained
- F007358 Potato, pontiac, peeled, baked, no added fat
- F007359 Potato, pontiac, peeled, boiled, drained
- F007364 Potato, red skin, peeled, baked, no added fat
- F007366 Potato, red skin, peeled, boiled, drained
- F007383 Potato, sebago, peeled, baked, no added fat
- F007384 Potato, sebago, peeled, boiled, drained
- F007494 Prune (dried plum)
- F007533 Pumpkin, butternut, peeled, fresh, baked, no added fat
- F007534 Pumpkin, butternut, peeled, fresh, boiled, drained
- F007538 Pumpkin, golden nugget, peeled, fresh, baked, no added fat
- F007539 Pumpkin, golden nugget, peeled, fresh, boiled, drained
- F007540 Pumpkin, golden nugget, peeled, fresh, raw
- F007543 Pumpkin, jarrahdale, peeled, fresh, baked, no added fat
- F007544 Pumpkin, jarrahdale, peeled, fresh, boiled, drained
- F007545 Pumpkin, jarrahdale, peeled, fresh, raw
- F007553 Pumpkin, peeled, fresh, baked, no added fat
- F007554 Pumpkin, peeled, fresh, boiled, drained
- F007557 Pumpkin, Queensland blue, peeled, fresh, baked, no added fat
- F007558 Pumpkin, Queensland blue, peeled, fresh, boiled, drained
- F007559 Pumpkin, Queensland blue, peeled, fresh, raw
- F007571 Quandong, fruit, flesh
- F007610 Raisin
- F007612 Rambutan, raw
- F007614 Raspberry, canned in syrup
- F007615 Raspberry, canned in syrup, drained
- F007616 Raspberry, canned in syrup, syrup only
- F007618 Raspberry, purchased frozen
- F007630 Rhubarb, stewed, sugar sweetened, no added fat
- F007712 Rocket, fresh, raw
- F007716 Rosemary, fresh, raw
- F008203 Seaweed, boiled, drained
- F008204 Seaweed, nori, dried
- F008226 Shallot, peeled, fresh, fried, no added fat
- F008227 Shallot, peeled, fresh, raw
- F008267 Silverbeet, fresh, raw
- F008371 Snow pea, fresh, boiled, drained
- F008372 Snow pea, fresh, fried, no added fat
- F008373 Snow pea, fresh, raw
- F008761 Spinach, Mature English, fresh, raw
- F008763 Spinach, water, fresh, raw
- F008803 Sprout, alfalfa, fresh, raw
- F008806 Sprout, bean, fresh, raw
- F008812 Squash, scallopini, fresh, boiled, drained
- F008813 Squash, scallopini, fresh, raw
- F008831 Starch, potato
- F008945 Strawberry, canned in syrup
- F008946 Strawberry, canned in syrup, drained
- F008947 Strawberry, canned in syrup, syrup only
- F008951 Strawberry, purchased frozen
- F008983 Sultana
- F009037 Sweet potato, white flesh, peeled or unpeeled, fresh or frozen, baked, roasted, fried, stir-fried, grilled or BBQ'd, no added fat
- F009081 Tamarind, paste, pure
- F009088 Tangerine or tangor, peeled, raw
- F009094 Taro, peeled, fresh, raw
- F009206 Tomato, paste, no added salt
- F009209 Tomato, puree, commercial
- F009217 Tomato, sundried
- F009221 Tomato, whole, canned in tomato juice, drained
- F009222 Tomato, whole, canned in tomato juice, undrained
- F009491 Vine leaf, grape, canned
- F009514 Water chestnut, peeled, canned, drained
- F009532 Watercress, raw
- F009764 Zucchini, golden, fresh, unpeeled, boiled, drained
- F009788 Mixed leafy greens, pre-packaged, all types
- F009820 Onion, mature, red skinned, peeled, fried, no added fat
- F009880 Currant, fresh
- F009881 Mixed berry, frozen
- F009883 Cherry, pitted, frozen
- F009885 Pineapple, peeled, frozen
- F009886 Lychee, peeled, frozen
- F009887 Mango, peeled, frozen
- F009888 Passionfruit, pulp, frozen
- F010071 Tomato, whole, canned in tomato juice, no added salt, undrained
- F010439 Sage, fresh, raw
- F010451 Marjoram, fresh, raw
- F010452 Oregano, fresh, raw
- F010466 Thyme, fresh, raw
- F010998 Pumpkin, kent/jap, peeled, fresh, boiled, drained, no added fat
- F010999 Sweet potato, purple flesh, peeled, baked, no added fat
- F011000 Papaya, yellow, peeled, raw
- F011001 Papaya, red, peeled, raw
- F011003 Brussels sprout, fresh, baked, no added fat
- F011004 Pumpkin, kent/jap, peeled, fresh, raw
- F011005 Pumpkin, kent/jap, peeled, fresh, baked, no added fat

<!-- ausnut:start -->
# Notice — Australian dishes and more (AUSNUT 2023 data, A12)

`ausnut.json` in this folder is a converted copy of part of **AUSNUT 2023**,
published by Food Standards Australia New Zealand (FSANZ), retrieved 2026-11-13 from
https://www.foodstandards.gov.au/science-data/food-nutrient-databases/ausnut/data-files (the "AUSNUT 2023 - All Files" ZIP). It holds ONLY the
2540 foods whose Public Food Key is not already in `afcd.json`
(1201 AUSNUT foods are already there as basics and were not copied twice).

Citation: Food Standards Australia New Zealand (2026). AUSNUT 2023 data files: Food details, Food nutrient profiles, Food measures. Canberra: FSANZ.

## Licence

FSANZ's copyright page (https://www.foodstandards.gov.au/copyright, read 2026-11-13) states that,
unless expressly noted otherwise, material on its website is provided under a
**Creative Commons Attribution 4.0 (CC BY 4.0)** licence (https://creativecommons.org/licenses/by/4.0/),
with this attribution: **© Food Standards Australia New Zealand**. The attribution must not, in any way, suggest that FSANZ endorses you or your use of the work.
The Contents tab of each file used (Food details, Food nutrient profiles, Food measures, classification system) carries a field summary and links to FSANZ's 'About' PDFs only; no licence or third-party note (read 2026-11-13). Nothing here implies that FSANZ endorses this app, and
the FSANZ logo is not used.

Files used:
- AUSNUT 2023 - All Files_0.zip: sha256 bac6f8afc27a33ad5f84a1327fc30fd4dc8a4286d440b42368dce4c8f8f9fc58 (https://www.foodstandards.gov.au/sites/default/files/2026-03/AUSNUT%202023%20-%20All%20Files_0.zip)
- AUSNUT 2023 - Food details.xlsx: sha256 e7496d8fe2941ce80740f1731d7cb6e39836bc82d1a18d4007bc027780970293 (in the ZIP)
- AUSNUT 2023 - Food nutrient profiles.xlsx: sha256 dcd0c36932d63d01421aa218ad9c0b2271edea3aa6d7279daad4dae1f0701b94 (in the ZIP)
- AUSNUT 2023 - Food measures.xlsx: sha256 0dbbebd93c7fcd9e1fa3c99351f97a013bef0c044ae8ef0fa09164b72aaff775 (in the ZIP)
- AUSNUT 2023 - Food and dietary supplement classification system.xlsx: sha256 c4d109e0d49e0be5e584d6a8c8447363cbb9af26ec3cbaf829b3bb733e2adf4c (in the ZIP)

## What changed from the original

- Kept only the foods not already in the basics pack (see `excludes`).
- Trimmed the 58 AUSNUT nutrient columns to the 19 the app shows (see `columns`).
- Added kcal (derived from kJ, see `derived`).
- Everything is per 100 g (see `per100`).
- Added a plain-food rank per food (`pl`, 0 = plainest) from the name alone so search can lead with the plain form; a deterministic rule, no data change.
- Attached one AUSNUT 2023 measure as the typical size (`ts`) under the dish rule (see `measures.rule`), with its measure id.
- Set a brand field (`b`) from a trailing bracketed brand in the FSANZ name; the name itself is unchanged.
- Converted to JSON with short keys.

Derived value: kcal = kJ ÷ 4.184, rounded to one decimal — the only value in this file FSANZ did not publish.
Per 100: g — AUSNUT 2023 is published per 100 g only; no per-100 mL profile is derived, so liquids here are logged by weight (or by a published serve such as a can or a cup).

## Typical sizes (the dish rule)

The A12 rule for a dish or packaged food, or None (grams-only). Candidates are FSANZ AUSNUT 2023 measures for THIS food (never borrowed) between 20 and 500 g, excluding densities, spoons, bare volumes, blocks, loaves, supplements and packaging (NEVER_UNITS), and excluding family/king/jumbo/bite-size/shaved sizes (NEVER_SIZES). Tier 0: FSANZ's own "serve"/"portion". Tier 1: a unit named in the food's own name ("1 parmigiana", "1 dim sim", "1 individual pavlova"). Tier 2: any other single eating unit in FSANZ's words (piece, slice, sandwich, wrap, burger, bar, biscuit, scoop, handful …) and, for a drink only, a can, bottle, glass, cup or mug. Within a tier, sizes rank regular/medium/individual, unsized, large, then small/snack — and a small/snack size drops behind every other tier. Ties go to FSANZ's own order (the lower measure id). The label is FSANZ's words.

Never a unit: bag, block, box, bunch, capsule, container, cup or sachet, cup or tub, density, jar, jar or pouch, loaf, microwavable bag, microwavable cup, microwave bag, millilitre, millilitres, multi-pack, multipack, pack, packet, pouch, pouch or tub, punnet, sachet, tablespoon, tablet, teaspoon, tray, tub, tub or container.
Drink vessels (drinks only): bottle, can, carton, cup, drink bottle, espresso cup, glass, mug, pint, pot, schooner, shot, stubby, wine glass.
Never a size: bite-size, family, family pack, family size, family value, half loaf, jumbo, king, king or twin, party, pub size, shaved, small/mini/party.

## Coverage

- Foods: 2540; FSANZ derivation flags: Recipe 1752, Label Data 373, Analysed 215, Imputed 103, Borrowed 82, Estimated 15
- With a typical size under the dish rule: 1150; grams-only: 1390
- Liquids (FSANZ published a specific gravity): 604, of which
  drinks: 352 — all per 100 g, as published
<!-- ausnut:end -->
