The configuration object is an object/data structure containing configuration (mostly formatting) information for a badge. It is used by the Supershields server to render the SVG data for the badge.

When the Supershields server gets an HTTP request from a client for a badge, it loads the Lua script for that badge and then calls the `query()` function defined in the script. The return value from the `query()` function is the configuration object, and determines what the SVG image returned to the client will look like.

The simplest form of query() function looks like this:

    function query()
       return get_config()
    end

The above function will just return the formatting for the badge as specified in the [[badge configuration editor|The badge configuration editor]]. This type of `query()` function is what you'll usually find in static text badges that has no dynamic data in them.

For all but static text badges, however, the more common type of script is one that uses the configuration from the [[badge configuration editor|The badge configuration editor]] as a starting point, and then modifies it before returning it:

    -- A badge showing the current time
    function query()
       local curtime = time.unix()
       local timeStr, err = time.format(curtime, "15:04:05", "UTC")
       local cfg = get_config()
       cfg.right.text = timeStr
       return cfg
    end

## The configuration object

The return value from `query()` should be a Lua table containing all the formatting required to render the badge. It is encouraged to use the return value from `get_config()` as a starting point as that will lessen the risk of forgetting to set some important attribute. Most of them have sane defaults though.

    -- Example configuration object
    local cfg = {
       layout = "standard",
       cornerradius = 3,
       linkurl = "https://example.com",
       fetch_interval = 300,
       min_fetch_interval = 60,
       left_right_margin = 10,
       border = {
          color = "#c41",
          width = 3
       },
       left = {
          bgcolor = "#505050",
          textcolor = "#fff",
          shadowcolor = "#101010",
          text = "Hello",
          show = true,
          pre_text_image = {
             x = 5,
             y = 5,
             width = 25,
             height = 25,
             data = "https://supershields.io/images/logo.svg"
          },
          post_text_image = {
             x = 5,
             y = 5,
             width = 25,
             height = 25,
             data = "data:image/svg+xml;base64,PHN2ZyBmaWxs..."
          },
          border = {
             color = "#555",
             width = 4
          }
       },
       right = {
          bgcolor = "#505050",
          textcolor = "#fff",
          shadowcolor = "#101010",
          text = "World!",
          show = true
       }
    }

### Configuration object members:

- `object.layout` is a string that determines the basic type of badge. Currently there are only two types: "standard" and "social"

- `object.cornerradius` is a numeric value describing the roundness of the corners of the badge (higher=rounder). Values should be between 0 and 15 (above 15 produces undefined results...)

- `object.linkurl` is an HTTP URL that users will end up on if they click the badge

- `object.fetch_interval` is a numeric value describing how often a smart badge should poll supershields.io for new data AND it is also used as the HTTP cache max-age (unless the value is lower than your SuperShields account level allows, in which case the lowest allowed number is used instead). For smart badges the `fetch_interval` is only a starting value - the actual value will be adjusted dynamically depending on how often data for the badge is updated.

- `object.min_fetch_interval` is a numeric value that sets a lower limit for how small the `fetch_interval` can get when it gets adjusted dynamically by a smart badge. Like `fetch_interval`, if you set this value lower than your account level permits, the lowest value allowed for your account level will be used instead.

- `object.left_right_margin` is a numeric value describing how big the space between the left and right parts of a badge should be. For "standard" layout badges, this margin is typically zero, while for "social" layout badges, it is usually 10.

- `object.border` is an object (Lua table) describing the border around the badge (NOTE: only used for "standard" layout badges):

  - `object.border.color` is a string with the color of the border

  - `object.border.width` is a numeric value describing the width of the border

- `object.left` is an object (Lua table) describing the left part of the badge:

  - `object.left.border` is an object (Lua table) describing the border of the left side of the badge (NOTE: only used for "social" layout badges). See `object.border` above for information about object members.

  - `object.left.bgcolor` is a string describing the background color of the left side of the badge

  - `object.left.textcolor` is a string describing the text color of the text on the left side of the badge

  - `object.left.shadowcolor` is a string describing the color of the text shadow on the left side of the badge

  - `object.left.text` is a string containing the text that should be displayed on the left side of the badge

  - `object.left.show` is a boolean that determines if the whole left side of the badge should be rendered or not

  - `object.left.pre_text_image` is an object (Lua table) describing an image that should be rendered before (to the left of) any text on the left side of the badge

    - `object.left.pre_text_image.x` is a numeric value describing the x-offset of the image (used to adjust image position)

    - `object.left.pre_text_image.y` is a numeric value describing the y-offset of the image (used to adjust image position)

    - `object.left.pre_text_image.width` is a numeric value describing how wide the image should be when rendered

    - `object.left.pre_text_image.height` is a numeric value describing how tall the image should be when rendered

    - `object.left.pre_text_image.data` is the base64-encoded image data, or a URL to where the image is located

  - `object.left.post_text_image` is an object (Lua table) describing an image that should be rendered after (to the right of) any text on the left side of the badge

    - `object.left.post_text_image.*` see `object.left.pre_text_image` members

  - `object.left.border` is an object (Lua table) describing the border around the left side of the badge, if there is such a border

    - `object.left.border.*` see `object.left.border` members

- `object.right` is an object (Lua table) describing the right part of the badge. Its format is identical to `object.left`.

  - `object.right.*` see `object.left` members


