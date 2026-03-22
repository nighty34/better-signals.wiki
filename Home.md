# Better Signals
This Page provides an overview on how to make your own better-signals-addon.

What you should know/already have:
- Basic understanding of how to create a mod for Transportfever-2 (https://www.transportfever2.com/wiki/doku.php?id=modding:introduction)
- Know how to import 3d-models into Transportfever-2 (https://steamcommunity.com/sharedfiles/filedetails/?id=1970798355)
- Finished 3D model of your signals 

## Introduction


## Preparation
Before you start working on the mod itself, the model should be prepared for use with the Better-Signals mod. 
The Better-Signals mod works by changing the visibility of different meshes - therefor you should make sure that all the individual signal lamps, indicators, etc. are separate meshes.

![5d759cfd-ee54-43bf-8bea-a5d3448d5d40](https://github.com/user-attachments/assets/2985bdb6-d7e1-4e11-89ff-21b3eab5d366)

In the image, you can see that the lamps are all individual objects.

## Getting started
In the following section you'll get a rough overview over how to create a signal - If you're just interested in the parameters passed by Better-Signals have a look at [Reference](https://github.com/nighty34/better-signals/wiki/Reference)

### Creating a Signal
Signals are created using TPF2s [constructions](https://www.transportfever2.com/wiki/doku.php?id=modding:constructionbasics). So if you want to create a new signal, add a new file under `res/construction/asset/misc/[signalsystem]/signalname.con`. The name of the `.con` file will be important when registering the signal with Better-Signals. 

The construction is set up like every other construction in the game. The only thing different from normal constructions is, that once the signal is registered, it will receive extra information via the `params` parameter in the `updateFn` function. 

Here is an example of a very basic signal: 

```lua
function data()
    return {
        params = {},
        type = "ASSET_TRACK", -- ASSET_TRACK let's the asset snap to tracks
        description = {
            name = _("simple_signal_name"), -- all values using _("XY") can be defined in the strings.lua
            description = _("simple_signal_description"),
        },
        availability = {
            yearFrom = 1900,
        },
        skipOnInit = true,
        categories = { "better_signals" },
        skipCollision = true,
        autoRemovable = false,
        order = 11111,
        updateFn = function(params)
            local result = {}
            result.models = {}
            result.models[#result.models + 1] = { id = "path/to/signal-mast.mdl", transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, y_offset, 0, 1 }}
            
            
            -- here all the magic happens

            if (params.signal_state and params.signal_state == 1) then -- check if signal_state is not nil - check if signal_state is green
                result.models[#result.models + 1] = { id = "path/to/signal-lmap-green.mdl", transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1 }} -- dispaly for green
            else
                result.models[#result.models + 1] = { id = "path/to/signal-lmap-red.mdl", transf = { 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1 }} -- display for red
            end

            result.cost = -1
            result.maintenanceCost = result.cost / 6

            result.terrainAlignmentLists = {
                {
                    type = "LESS",
                    faces = { { { .1, -.1, 0 }, { -.1, -.1, 0 }, { -.1, .1, 0 } , { .1, .1, 0 } } },
                    optional = true,
                },
            }
		
		
            result.groundFaces = {
                {  
                    face = { { -1, -1, 0 }, { 1, -1, 0 }, { 1, 1, 0 } },
                    modes = {
                        {
                            type = "FILL",               
                            key = "industry_floor.lua"
                        }
	            },
                    loop = true,
                    alignmentOffsetMode = "OBJECT",
                    alignmentDirMode = "OBJECT",
                    alignmentOffset = { -2.0, -1.0 },

                },
            }

            return result
        end,
    }
end
```

As you can see, all the important signal logic is handled within the `updateFn` function. The rest is pretty much identical to a normal TPF-2 construction.

For an overview over all values passed through the params, take a look at [Reference](https://github.com/nighty34/better-signals/wiki/Reference)

### Register Signal
Signals that use the Better-Signals system have to be registered with the Base-Mod in order to function.

At the Top of your mod.lua add this:

```lua
local signals = pRequire('nightfury/signals/main')
if not signals then
	return
end
```

This section will make sure that the game doesn't crash in case that the Base-Mod isn't loaded.
Now you can register a signal in the `runFn`-section:

```lua
local signals = pRequire('nightfury/signals/main')

if not signals then
	return
end

signals.signals['HansVader_Typ-L_hauptsignal'] = {
	type = "main",
}            
signals.signals['HansVader_Typ-L_vorsignal'] = {
	type = "hybrid",
	preSignalTriggerKey = "HV_typ_l_vorsignaltyp",
	preSignalTriggerValue = 1,
}
signals.signals['HansVader_Typ-L_kombisignal'] = {
	type = "main",
}
end,
```

Here is an example of a complete `mod.lua`:

```lua


local function pRequire(modulName)
    local state, result_or_error = pcall(require, modulName)
    if state then
        return result_or_error
    else
        return nil, result_or_error
    end
end

function data()
    return {
        info = {
            name = _("Belgian Signals - Better Signals"),
            description = _("This mod converts the Belgian signals to use the better signals system."),
            minorVersion = 0,
            severityAdd = "NONE",
            severityRemove = "WARNING",
            authors = {
                {
                        name = "Tirithon",
                        role = "CREATOR",
                },
                {
                        name = "Bottle",
                        role = "CREATOR",
                },
            },
                tags = { "europe", "signal" ,  "belgium", "better_signals"},
            params = {},
            dependencies = { "nightfury34_better_signals_1" },
            -- ADD IN THE OTHER MODS
            requiredMods = {
                {
                    modId = "nightfury34_better_signals_1",
                },
            },
        },
        runFn = function(settings, modParams)
            local signals = pRequire('nightfury/signals/main')

            if not signals then
                return
            end
            
            signals.signals['belgian_bottle'] = {
                type = "main",
                isAnimated = false,
            }
        end
    }
end
```

#### type
`type` defines what values your signal receives and how it will interact with the other signals. 
- main: The signal will receive its own local values and will be seen my other signals around.
- pre: The signal will receive the data from the next `main` signal and will be ignored by all other signals
- hybrid: The signal will act like a main signal, unless the condition in `preSignalTriggerKey` = `preSignalTriggerValue`. In that case, it will behave like a pre signal.

Once this is in place, the signal should be registered and will receive additional information from the Base-Mod.
If you want to see a finished `mod.lua` have a look here: [Better-Signals Typ-N: mod.lua](https://github.com/nighty34/typ-n-signals/blob/master/mod.lua)

You can check whether everything is working by selecting your signal from the asset menu and holding it close to an actual signal. If the white marking - for linking the signal - shows up, everything is working.