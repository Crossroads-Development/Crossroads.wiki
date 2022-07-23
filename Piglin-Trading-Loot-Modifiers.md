Crossroads adds a loot table modifier type (see https://mcforge.readthedocs.io/en/1.15.x/items/globallootmodifiers/) that allows appending to the possible items piglins can sell when bartering, without entirely replacing the existing loot table.

### New format (MC1.19 and newer)

Format (anything preceded by // is a comment, and should not be in a real JSON):

    {
        "type": "crossroads:piglin_barter",
        "conditions": [...], //Same as normal
        "override_chance": <float>, //[0.0, 1.0], chance of this loot table being used instead of vanilla/previous loot table, selected randomly per trade
        "item_name": <string>, //Item registry name
        "min": <int>, //Optional, default 1. Minimum stacksize
        "max": <int> //Optional, default 1. Maximum stacksize
    }

### Old format (Pre MC1.19)

Format (anything preceded by // is a comment, and should not be in a real JSON):

    {
        "type": "crossroads:piglin_barter",
        "conditions": [...], //Same as normal
        "override_chance": <float>, //[0.0, 1.0], chance of this loot table being used instead of vanilla/previous loot table, selected randomly per trade
        "results": [ //Define the possible items. Note: This is not a real loot table, and is much more limited. It can't handle anything not specified below
              {
                 "weight": <int>, //Optional, default 1. Weight within this loot table pool
                 "name": <string>, //Item registry name
                 "min": <int>, //Optional, default 1. Minimum stacksize
                 "max": <int> //Optional, default 1. Maximum stacksize
              },
              ... //As many items as desired
        ]
    }