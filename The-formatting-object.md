The formatting object is an object/data structure containing formatting information for a badge. It is used by the SuperShields server to render the SVG data for the badge.

Lua scripts associated with badges should define the `query()` function (not defining this function in the badge Lua script constitutes an error and will prevent the badge from being rendered).

The `query()` function returns the badge formatting object, which the SuperShields server then uses to render the SVG data for the badge.

The simplest form of query() function looks like this:

    function query()
       return get_config()
    end

The above function will just return the formatting for the badge as specified in the badge editor. This type of `query()` function is what you'll usually find in static text badges that has no dynamic data in them.

For all but static text badges, however, the more common type of script is one that uses the badge editor configuration as a starting point, and then modifies it before returning it:

    -- A badge showing the current time
    function query()
       local curtime = time.unix()
       local timeStr, err = time.format(curtime, "15:04:05", "UTC")
       local config = get_config()
       config.right.text = timeStr
       return config
    end

## The badge configuration object



