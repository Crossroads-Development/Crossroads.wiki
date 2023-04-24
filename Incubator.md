Incubator recipes are defined by JSON, and can be added/changed/removed by data packs.
The recipe requires that the 'primary input' item is either non-perishable or not spoiled if perishable. 
The 'datacopy' setting is special; it's specifically for the recipe to turn embryos into spawn eggs, and copies the mob type to the spawn egg. For normal recipes, leave it off. 

The JSON specification is below. Anything preceded by // is a comment, and should not be in an actual JSON.

    {
        "type": "crossroads:incubator",
        "active": <boolean>,//Optional, default true. If false, disables this recipe
        "main_input": <item ingredient>,//First ingredient. Will only be accepted if non-perishable or unspoiled
        "secondary_input": <item ingredient>,//Other ingredient. Unlike main_input, no special handling. 
        "datacopy": <boolean>,//Optional, default false. Used by embryos to copy mob type to the created spawn egg. 
        "output": {
            "item": <string item ID>,//Registry name of the output item
            "count": <integer>//Optional, default 1. Number of items produced
        }
    }