The badge configuration editor is used to configure the looks of a badge. 

*Note that the configuration produced by the badge configuration editor has to actually be used by the Lua script associated with the badge, or the configuration will not be used when rendering the badge. See [[Supershields scripting]] for more details.*

<p align="center"><img src="https://supershields.io/images/badgeconfig.png" alt="Badge configuration editor"></img>The badge configuration editor</p>

## Badge configuration editor options

- **bgcolor_l** is the background color for the left side of the badge
- **textcolor_l** is the color of the text on the left side
- **shadowcolor_l** is the color of the text shadow on the left side
- **text_l** is the actual text on the left side
- **show_l** determines whether the whole left side of the badge should be rendered, or not

- **bgcolor_r**, **textcolor_r**, ... are the same things but for the right side of the badge

- **cornerradius** determines how rounded the corners of the badge should be. Can be set to zero (0) for a completely square badge, or up to 15 for a badge with very round corners
- **layout** is a toggle between two different layout options: "Standard" and "Github social"
- **template** is a read-only field that just shows which template was used to create the badge

## What happens to the badge configuration?

When a client fetches a badge SVG, Supershields will execute the `query()` function defined in the Lua script code associated with that particular badge. The `query()` function should return a valid [[configuration object|The configuration object]] that is then used to render the badge SVG. 

The default Lua script generated for e.g. a static text badge will feature a `query()` function that just returns the configuration from the badge configuration editor. It does this by using the built-in `get_config()` function:

    function query()
        return get_config()
    end

The [[configuration object|The configuration object]] as returned by `get_config()` is created from whatever was defined in the badge configuration editor:

    configuration_object = {
        layout: [layout],
        cornerradius: [cornerradius_l],
        left: {
            text: [text_l],
            bgcolor: [bgcolor_l],
            textcolor: [textcolor_l],
            shadowcolor: [shadowcolor_l]
        },
        right {
            text: [text_r],
            bgcolor: [bgcolor_r],
            textcolor: [textcolor_r],
            shadowcolor: [shadowcolor_r]
        },
    }

See [[The configuration object]] for more information. 

