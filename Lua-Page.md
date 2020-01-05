# Lua Page
_Here you will find the documentation for Lua files._

***ROBLOX Page***

## **Event Module**

`https://raw.githubusercontent.com/Allazeu/api/master/Lua/EventModule.lua`

The Event Module is a library of functions that you can use to listen for events by adding handlers. These handlers are called every time the event is fired.

### AddEvent `void EventModule:AddEvent(string eventName, function<...> handler)`

Adds an event handler that corresponds to the given `eventName`. Once `eventName` fires, `handler` is called with passed arguments `...`.

Example:
```
EventModule:AddEvent("player_killed", function(killer, victim, weapon)
 print(victim.Name .. " was killed by " .. killer.Name .. " using " .. weapon);
end);
```

### RemoveEvent `void EventModule:RemoveEvent(string eventName)`

Removes all existing event handlers that correspond to `eventName`.

Example: `EventModule:RemoveEvent("player_killed");`

_Note: this method removes ALL event handlers that correspond to this event. I actually forgot to implement a feature to remove a specific handler (oops)_

### FireEvent `void EventModule:FireEvent(string eventName, tuple args)`

Calls all existing handlers that correspond to `eventName` and passes `args` to each of them.

Example: `EventModule:FireEvent("player_killed", Johnny69, bruhmoment420, "M4A1")`

### GetEvent `table EventModule:GetEvent(string eventName)`

Gets all the existing event handlers that correspond to `eventName`.

Example: `EventModule:GetEvent("player_killed") -- returns { } because there are no active listeners`

### WaitForEvent `{...} EventModule:WaitForEvent(string eventName, tuple specificArguments)`

Yields the current thread until an event that corresponds to `eventName` AND it's arguments contain at least on of the `specificArguments` (not required). This also returns all the passed arguments of the event.

Example `print(EventModule:WaitForEvent("player_killed").Name); -- waits until the "player_killed" event has fired and prints who was the killer`

### EventExists `bool EventModule:EventExists(string eventName)`

Checks if there are any existing handlers that correspond to `eventName`.

Example:
```
if (EventModule:EventExists("player_killed")) then
 print("yep we are listening");
end
```