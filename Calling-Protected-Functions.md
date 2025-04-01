Here is a very handy link to allow us to make our panels less likely to crash and more importantly less likely to crash the host.

https://www.tutorialspoint.com/lua/lua_error_handling.htm

I think we should use assert and pcall a lot more often in our code.  LUA doesn't seem to do everything in protected mode by default, and VST's don't seem to run in protected mode within VST hosts.  So an error in our code can crash our host.

pcall allows any LUA function to run in protected mode and allows us to throw custom errors, so as a worst case, it should just stop the function from running without crashing your LUA instance and more importantly the host.


In you LUA editor just run the PCALL function like this:

`doSomething = function()`

 `if pcall(doSomethingTry) then`

	`console("Success")`

 `else`

   `console("Fail")`

 `end`

`end`

`doSomethingTry = function()`

  `-- something smart`

`end`





Exemple 1 : 

`errorText = function(--[[ CtrlrModulator --]] mod, --[[ number --]] value, --[[ number --]] source)`
  `local success, err = pcall(function()`
    `if value ~= nil then`
      `console("value : " .. tostring(value))`
      `return true -- Indicate success if console was called`
    `else`
      `return nil, "value is nil" -- Indicate failure`
    `end`
  `end)`

  `if success then`
    `return true -- Indicate success of the pcall`
  `else`
    `console("Error in errorText: " .. tostring(err))`
    `return nil -- Indicate failure of the pcall`
  `end`
`end`


Exemple 2 : 

errorTextTable = function(--[[ CtrlrModulator --]] mod, --[[ number --]] value, --[[ number --]] source)
  local t = {}
  t[4] = "string"

  local success, error = pcall(function()
    if t[5] ~= nil then
      console(t[5])
      return true -- Success: console was called
    else
      return nil, "t[5] is nil" -- Failure: t[5] is actually nil, weknow it :)
    end
  end)


  if success then
    return true -- pcall succeeded
  else
    console("Error in errorText: " .. tostring(error))
    return nil -- pcall failed
  end

end