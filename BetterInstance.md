### [Original File](https://github.com/Allazeu/api/blob/master/Lua/Roblox/BetterInstance.lua)
> _"Basically is an "improvement" to the Instance library already provided by ROBLOX."_

The BetterInstance API is essentially identical to the `Instance` library provided by ROBLOX, except with more features.
The most notable of them all are the Instance property definitions (more explanation below).

### New `Instance BetterInstance.new(string className, Instance parent, Dictionary properties)`
Proves identical to `Instance.new`, except that you can specify the properties in the arguments. Setting properties are not a must and are purely optional, however you must set a parent if you do wish to set properties (you can evade this by setting parent to `nil`)

Example: `BetterInstance.new("Part", workspace, { Name = "ayy lmao", BrickColor = BrickColor.Red() }) -- creates a red part in workspace with name "ayy lmao"`

### Clone `Instance BetterInstance.clone(Instance object, Dictionary properties)`
Clones `object` and applies `properties` to it. Once again, applying properties is purely optional. The parent property is by default, `nil`.

Example: `BetterInstance.clone(workspace.Part, {Name = "your mum", Parent = workspace})`

### Destroy `void BetterInstance.destroy(Instance object, float delay)`
Identical to `game.Debris:AddItem(object, delay);`

Example: `BetterInstance.destroy(workspace.Part, 1); -- destroys a part after one second has passed`

### Set `Instance BetterInstance.set(Instance object, Dictionary properties)`
Sets objects properties to each of the given properties from `properties` and returns the instance.

Example: `BetterInstance.set(workspace.Part, "whip and nae nae");`

# Trivia
* All of these methods are lowercase
* The set method for no necessary reason returns the object it is modifying even though you can still use the base object after calling `BetterInstance.set`
* I use this library the most over all of my other APIs
* I created this library because I did not like the idea that continually setting properties was annoying, example:
```
-- Without BetterInstance --
local x = Instance.new("Part", workspace);
x.Name = "bruh this takes to long";
x.BrickColor = BrickColor.Red();
x.Transparency = .5;
x.Reflectance = .2;

-- With BetterInstance --
local y = BetterInstance.new("Part", workspace, {
 Name = "much easier";
 BrickColor = BrickColor.Blue();
 Transparency = .5;
 Reflectance = .2;
});

-- My coding just got around 3% easier! - Centurian prized CEO and customer
```
* The original idea was to replace the Instance library completely, this is shown in the code where it overrides the Instance variable