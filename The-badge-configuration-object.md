The badge configuration object is a Lua table returned by the query() function, which the Lua script for a badge should always contain.

The simplest form of query() function looks like this:

    function query()
       return get_config()
    end

This function will just return the badge configuration specified in the badge editor. For all but static text badges, however, the more common type of script is one that uses the badge editor configuration as a starting point, and then modifies it before returning it:

    -- A badge showing the current time
    function query()
       local curtime = time.unix()
       local timeStr, err = time.format(curtime, "15:04:05", "UTC")
       local config = get_config()
       config.right.text = timeStr
       return config
    end

## The badge configuration object



