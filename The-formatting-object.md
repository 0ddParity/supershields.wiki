The formatting object is an object/data structure containing formatting information for a badge. It is used by the SuperShields server to render the SVG data for the badge.

When the SuperShields server gets an HTTP request from a client for a badge, it loads the Lua script for that badge and then calls the `query()` function defined in the script. The return value from the `query()` function is the formatting object, and determines what the SVG image returned to the client will look like.

The simplest form of query() function looks like this:

    function query()
       return get_formatting()
    end

The above function will just return the formatting for the badge as specified in the badge editor. This type of `query()` function is what you'll usually find in static text badges that has no dynamic data in them.

For all but static text badges, however, the more common type of script is one that uses the badge editor configuration as a starting point, and then modifies it before returning it:

    -- A badge showing the current time
    function query()
       local curtime = time.unix()
       local timeStr, err = time.format(curtime, "15:04:05", "UTC")
       local fmt = get_formatting()
       fmt.right.text = timeStr
       return fmt
    end

## The formatting object

The return value from `query()` should be a Lua table containing all the formatting required to render the badge. It is encouraged to use the return value from `get_formatting()` as a starting point as that will lessen the risk of forgetting to set some important attribute. Most of them have sane defaults though.

    -- Example formatting object
    local fmt = {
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
             data = "/images/logo.svg"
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



