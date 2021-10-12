# Plugin examples
### Bare minimum
This the minimum code to have loadable metamod plugin.
```cpp
#include <IMetamod.hpp>

class Plugin : public Metamod::IPlugin
{
public:
    std::uint32_t getInterfaceVersion() const
    {
        return Metamod::IMetamod::VERSION;
    }
    
    std::string_view getName() const
    {
        return "Example";
    }
    
    std::string_view getVersion() const
    {
        return "1.0";
    }
    
    std::string_view getDate() const
    {
        return __DATE__;
    }
    
    std::string_view getAuthor() const
    {
        return "Author";
    }
    
    std::string_view getUrl() const
    {
        return "https://github.com/Amaroq7/metamod-cpp";
    }
    
    std::string_view getLogTag() const
    {
        return "EXAMPLE";
    }
};
Plugin plugin;

Metamod::IMetamod *gApi;
Metamod::Game::ILibrary *gGameLib;
Metamod::Engine::ILibrary *gEngineLib;

C_DLLEXPORT Metamod::IPlugin *MetaQuery()
{
    return &plugin; // Return plugin's information to Metamod for checking api compatibility and registering it
}

C_DLLEXPORT bool MetaInit(Metamod::IMetamod *api)
{
    gApi = api; // Get Metamod funcs
    gGameLib = api->getGame(); // Get game library funcs
    gEngineLib = api->getEngine(); // Get engine funcs

    return true; // Return true to load the plugin
}
```

### ClientCmd hook
This example shows how to hook ClientCmd func. It prints info about the 1st argument of the say command.
```cpp
#include <IMetamod.hpp>
#include <game/ILibrary.hpp>
#include <game/IHooks.hpp>
#include <engine/ILibrary.hpp>
#include <engine/IEdict.hpp>

class Plugin : public Metamod::IPlugin
{
public:
    std::uint32_t getInterfaceVersion() const
    {
        return Metamod::IMetamod::VERSION;
    }
    
    std::string_view getName() const
    {
        return "Example";
    }
    
    std::string_view getVersion() const
    {
        return "1.0";
    }
    
    std::string_view getDate() const
    {
        return __DATE__;
    }
    
    std::string_view getAuthor() const
    {
        return "Author";
    }
    
    std::string_view getUrl() const
    {
        return "URL";
    }
    
    std::string_view getLogTag() const
    {
        return "EXAMPLE";
    }
};
Plugin plugin;

Metamod::IMetamod *gMetaApi;
Metamod::Game::ILibrary *gGameLib;
Metamod::Engine::ILibrary *gEngineLib;

Metamod::IHookInfo *gOnClientCmdHook;

void OnClientCmd(Metamod::Game::IClientCmdHook *hook, Metamod::Engine::IEdict *e)
{
    // pre stuff
    // ...
    
    /**
     * Calls the next hook in the chain.
     * callOriginal() will call the original funcs omitting other plugins' hooks.
     * If no callNext or callOriginal is called then the original func won't be called resulting in no commands sent to the gamedll.
     * This can to useful to f.e. hide commands on the say.
    */
    hook->callNext(e);
    
    // post stuff
    if (gEngineLib->cmdArgv(0, Metamod::FuncCallType::Direct) == "say")
    {
        using namespace std::string_literals;
        gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "Client "s + std::to_string(e->getIndex()));
        gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "say: "s + gEngineLib->cmdArgv(1, Metamod::FuncCallType::Direct).data());
    }
}

C_DLLEXPORT Metamod::IPlugin *MetaQuery()
{
    return &plugin;
}

C_DLLEXPORT bool MetaInit(Metamod::IMetamod *api)
{
    gMetaApi = api;
    gGameLib = api->getGame();
    gEngineLib = api->getEngine();
    
    gOnClientCmdHook = gGameLib->getHooks()->clientCmd()->registerHook(OnClientCmd);
    return true;
}

C_DLLEXPORT void MetaShutdown()
{
    gGameLib->getHooks()->clientCmd()->unregisterHook(gOnClientCmdHook);
}
```

### CBasePlayer TakeDamage hook
This example demonstrates how to hook virutal func of CBasePlayer class.
It also shows how to disable/enable hook using say command.

```cpp
#include <IMetamod.hpp>

#include <game/IEntitiesHooks.hpp>
#include <game/ILibrary.hpp>
#include <game/IHooks.hpp>
#include <game/IBasePlayer.hpp>

#include <engine/IEntVars.hpp>
#include <engine/ITraceResult.hpp>
#include <engine/IEdict.hpp>
#include <engine/ILibrary.hpp>

class Plugin : public Metamod::IPlugin
{
public:
    std::uint32_t getInterfaceVersion() const
    {
        return Metamod::IMetamod::VERSION;
    }
    
    std::string_view getName() const
    {
        return "Example";
    }
    
    std::string_view getVersion() const
    {
        return "1.0";
    }
    
    std::string_view getDate() const
    {
        return __DATE__;
    }
    
    std::string_view getAuthor() const
    {
        return "Author";
    }
    
    std::string_view getUrl() const
    {
        return "URL";
    }
    
    std::string_view getLogTag() const
    {
        return "EXAMPLE";
    }
};
Plugin plugin;

Metamod::IMetamod *gMetaApi;
Metamod::Game::ILibrary *gGameLib;
Metamod::Engine::ILibrary *gEngineLib;

Metamod::IHookInfo *gOnClientCmdHook;
Metamod::IHookInfo *gCBasePlayerTakeDamageHook;

bool OnCBasePlayerTakeDamage(Metamod::Game::IBasePlayerTakeDamageHook *hook,
                             Metamod::Game::IBasePlayer *plr,
                             Metamod::Engine::IEntVars *pevInflictor,
                             Metamod::Engine::IEntVars *pevAttacker,
                             float dmg, std::int32_t bits)
{
    bool result = hook->callNext(plr, pevInflictor, pevAttacker, dmg, bits);

    using namespace std::string_literals;
    gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "this: "s + std::to_string(plr->edict()->getIndex()));
    gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "pevInflictor: "s + std::to_string(pevInflictor->getIndex()));
    gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "pevAttacker: "s + std::to_string(pevAttacker->getIndex()));
    gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "dmg: "s + std::to_string(dmg));
    gMetaApi->logMsg(&plugin, Metamod::LogLevel::Info, Metamod::LogDest::Console, "bits: "s + std::to_string(bits));
    
    return result;
}

void OnClientCmd(Metamod::Game::IClientCmdHook *hook, Metamod::Engine::IEdict *e)
{
    if (gEngineLib->cmdArgv(0, Metamod::FuncCallType::Direct) == "say")
    {
        if (gEngineLib->cmdArgv(1, Metamod::FuncCallType::Direct) == "/on")
        {
            gCBasePlayerTakeDamageHook->setState(Metamod::IHookInfo::State::Enabled);
            return;
        }
        else if (gEngineLib->cmdArgv(1, Metamod::FuncCallType::Direct) == "/off")
        {
            gCBasePlayerTakeDamageHook->setState(Metamod::IHookInfo::State::Disabled);
            return;
        }
    }
    
    hook->callNext(e);
}

C_DLLEXPORT Metamod::IPlugin *MetaQuery()
{
    return &plugin;
}

std::int32_t onSpawn(Metamod::Game::ISpawnHook *hook, Metamod::Engine::IEdict *ed)
{
    static bool init = false;
    
    if (init)
        return hook->callNext(ed);
        
    gCBasePlayerTakeDamageHook = gGameLib->getCBasePlayerHooks()->takeDamage()->registerHook(OnCBasePlayerTakeDamage);
    init = true;
    
    return hook->callNext(ed);
}

C_DLLEXPORT bool MetaInit(Metamod::IMetamod *api)
{
    gMetaApi = api;
    gGameLib = api->getGame();
    gEngineLib = api->getEngine();
    
    gOnClientCmdHook = gGameLib->getHooks()->clientCmd()->registerHook(OnClientCmd);

    // Virtual func hooking is not available until first spawn call
    // In the future there's plan to add seperate function like MetaInstallVHooks()
    gGameLib->getHooks()->spawn()->registerHook(onSpawn);

    return true;
}

C_DLLEXPORT void MetaShutdown()
{
    gGameLib->getHooks()->clientCmd()->unregisterHook(gOnClientCmdHook);
    gGameLib->getCBasePlayerHooks()->takeDamage()->unregisterHook(gCBasePlayerTakeDamageHook);
}
```