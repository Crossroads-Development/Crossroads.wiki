The Copshowium Creation Chamber recipes are defined by JSON, and can be added/removed/changed by data packs.

The JSON format (anything preceded by // is a comment and should not be in a real JSON):

    {
        "type": "crossroads:copshowium",
        "active": <boolean> //Optional, default true. If false, disables this recipe
        "input": {
            "fluid": <string fluid ID>,//The registry name of the input fluid
            "amount": <integer> //This value is ignored, but must be defined. Any positive integer will work. 
        },
        "mult": <float>,//Optional, default 1. Multiplies the quantity of input fluid to determine the amount of molten copshowium produced
        "entropy": <boolean>//Optional, default false. Whether this recipe produces temporal entropy when crafted
    }