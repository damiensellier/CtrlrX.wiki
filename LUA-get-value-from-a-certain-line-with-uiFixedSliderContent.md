If you need to get the value for a certain line/key/index from a uiFixedSlider or uiFixedImageSlider, the way would be to feed a lua table from the uiFixedSliderContent and look for the corresponding value of the Lua table key :

https://github.com/RomanKubiak/ctrlr/discussions/719#discussioncomment-13454177


`myMethod = function(--[[ CtrlrModulator --]] mod, --[[ number --]] value, --[[ number --]] source)`
    `local fixedContent = mod:getComponent():getProperty("uiFixedSliderContent")`
    `console("fixedContent : "..fixedContent)`

    `local parsedTable = {}`

    `-- Step 1: Normalize newlines. Replace all '\n' (literal backslash-n) with a true newline character.`
    `-- JUCE String might return it as a literal "\n" sequence.`
    `local normalizedContent = fixedContent:gsub("\\n", "\n")`
    `console("Normalized Content:\n"..normalizedContent)`

    `-- Step 2: Now that we have actual newlines, iterate over them.`
    `-- We append "\n" to ensure the last line is processed even if it doesn't end with one.`
    `for line in (normalizedContent .. "\n"):gmatch("(.-)\n") do`
        `-- Trim leading/trailing whitespace from the line`
        `line = line:gsub("^%s*(.-)%s*$", "%1")`

        `-- Process only non-empty lines`
        `if line ~= "" then`
            `local key, val = line:match("([^=]+)=(.+)") -- Capture parts before and after '='`
            `if key and val then`
                `-- Trim whitespace from key and value`
                `key = key:gsub("^%s*(.-)%s*$", "%1")`
                `val = val:gsub("^%s*(.-)%s*$", "%1")`

                `-- Decide on your key type (keep this flexible):`
                `parsedTable[tonumber(key) or key] = val`
            `end`
        `end`
    `end`

    `console("Parsed Table:")`
    `for k, v in pairs(parsedTable) do`
        `console("  Key: " .. tostring(k) .. ", Value: " .. tostring(v))`
    `end`
`end`