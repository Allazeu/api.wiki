### [Original File](https://github.com/Allazeu/api/blob/master/Lua/Net.lua)
> _"An internet library to interact with online APIs."_

The Net Module allows for a script to remotely call and use data retrieved online. This includes:
* Other APIs
* JSON data (encoding and decoding)

Assuming that the script does not have their own proper internet retrieving module, one can simply require this library by using the folowing:

`local net = loadstring(game:HttpGet('https://raw.githubusercontent.com/Allazeu/api/master/Lua/Net.lua'))();`

### Require `... Net:require(string uri)`
Downloads the string from `uri`, performs a `loadstring(uri)()` on it, and returns it's result. Most of the time the returned result is a table that contains methods. But this is not limited to that and can return what is essentially returned by the uri.

_Note: this executes remote code, please make sure you know what you are requiring so that nothing bad happens_

Example:

`local net = Net:require('https://raw.githubusercontent.com/Allazeu/api/master/Lua/Net.lua'); -- returns the net library`

### Decode `table Net:decode(string JSON)`
Decodes a JSON string into a readable Lua table.

Example: `Net:decode('{"bruh" : 69}'); -- returns a table with key "bruh" of value 69`

### Encode `string Net:encode(dictionary toJSON)`
Encodes a dictionary into JSON string format and returns it.

Example: `Net:encode({bruh = 69}); -- returns {"bruh" : 69}`

# Trivia
* This is the first API on here that has code that was ["borrowed"](https://github.com/rxi/json.lua/blob/master/json.lua)

* There is a remark comment around [line 409](https://github.com/Allazeu/api/blob/4e89c9dc0870741372cd5a48658e50a43fea8e3f/Lua/Net.lua#L409) that states compares how large the "borrowed" code was compared to the core API.

* All methods on this API are lowercase

* The `encode` method's code has it's argument value as `JSON` although the input is not a JSON string

* This API should be categorized in the RLua section as it uses the `game` object, however this is not respected.

* This is also the first API with a page that contains a Trivia section.