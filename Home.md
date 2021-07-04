Welcome to the metamod-cpp wiki!

# What is Metamod?
Metamod is a plugin/DLL manager that sits between the Half-Life Engine and an HL Game mod, allowing the mod-like DLL plugins to add functionality to the HL server or game mod.

## Differences between other versions
- Wraps (Re)HLDS structs around C++ classes
    - ```edict_t``` -> ```IEdict```
    - ```entvars_t``` -> ```IEntVars```
    - ```cvar_t``` -> ```ICvar```
    - and so on...
- Engine & Game funcs are based on the hookchains
    - No pre/post mechanism as it is known in the other versions
    
- Built-in support for hooking the game entities' virtual functions
    - for Half-Life offsets of the entity virtual functions are used
    - for Counter-Strike and Counter-Strike:Condition Zero [ReGameDLL_CS](https://github.com/s1lentq/ReGameDLL_CS) is used
    - for other games there's no support as of now, there's plan to add for Day of Defeat and Team Fortress Classic
- Exposes ReHLDS funcs
    - not all are currently exposed, more will be added later if neccessary