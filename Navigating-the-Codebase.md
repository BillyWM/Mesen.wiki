## Goals
0. Output **absolute** execution addresses and absolute addresses for ROM reads in Trace Log
1. Let Lua log script messages
2. Provide Lua access to mapper state, specifically PRG mappings -> absolute ROM addresses

Maybe add ", abs" tag to custom log formatter?

## Trace Logger

* core/TraceLogger.cpp
    * `void GetTraceRow(string &output, State &cpuState, PPUDebugState &ppuState, DisassemblyInfo &disassemblyInfo)`
    * `State` defined in types.h, `PPUDebugState` in DebuggerTypes.h
    * `LogExtraInfo(const char *log, uint32_t cycleCount)` is a free string for NMI or IRQ event logging etc
        * Called from `Debugger::AddTrace(const char* log)`
        * AddTrace in turn called from `CPU.cpp` (for IRQ, NMI, OAM DMA, DMC DMA):
        ```
	    void CPU::IRQ() 
	    {
                [.......]
		_console->DebugAddTrace("NMI");
        ```
        * **Invoke `Debugger::AddTrace(...)` to trace more custom events like bankswitch**
    * `SetOptions(TraceLoggerOptions options)` builds `_rowParts` and `GetTraceRow()` puts them together into string.
    * Since `GetTraceRow()` builds from `DisassemblyInfo`, `PPUDebugState`, `State` (cpu state), **just need to provide absolute address information via one of these**

## Script logs / other logs

* ScriptingContext has `Log` and `GetLog`, stores internal `_logRows`
* `ScriptHost::GetLog()` returns log from a ScriptingContext instance
    * `Debugger::GetScriptLog` gets it from ScriptHost
* Generic log doesn't have source or ordering information; **can't cleanly integrate with TraceLogger**. Would just have to hack it in: add generic log lines to trace log as well as they're generated.

## Lua

* `LuaApi::Log(lua_State *lua)` in `LuaApi.cpp` logs to script context log. Used for `emu.log` calls from script, as well as internal log calls
* **Add a new "emu.traceLog" function to API?**
* **Add "bankswitch" event type to `addEventCallback` API?**
* New functions are defined in mapping array in `LuaApi::GetLibrary`
    * `{ "addEventCallback", LuaApi::RegisterEventCallback },`
    * Same function pushes all the enums into Lua context e.g.
    ```
	lua_pushliteral(lua, "eventType");
	lua_newtable(lua);
	lua_pushintvalue(reset, EventType::Reset);
    ```
* `EventType` enum in `DebuggerTypes.h`
* ~~Events handled by debugger in `Debugger::ProcessEvent(EventType type)`~~
    * ~~For debug events, calls e.g. `AddDebugEvent(DebugEventType::Nmi);`~~
    * **This appears to be for the "Event Viewer" pane in GUI, not related to logging.**
* `LuaApi::RegisterEventCallback(lua_State *lua)` pushes relevant info into Lua (?) and calls `RegisterEventCallback` on ScriptingContext, creating a link between Lua and ScriptingContext:
    * `_context->RegisterEventCallback(type, reference);`
* ScriptingContext executes via `ScriptingContext::CallEventCallback(EventType type)` which calls `InternalCallEventCallback` which ends up calling `LuaScriptingContext::InternalCallEventCallback(EventType type)`
* **How do registered event types actually get triggered?**
    * Logging path for e.g. IRQ/NMI event goes...
    * `TraceLogger::LogExtraInfo` <-- `Debugger::AddTrace` <-- `Console::DebugAddTrace` <-- `CPU::IRQ()`
    * This explains logging an event as a Trace Log line, but how is the event communicated to Lua?
    * ... CPU::IRQ() also kicks off `Debugger::ProcessEvent` which invokes an event on a ScriptHost instance
    ```
	if(_hasScript) {
		for(shared_ptr<ScriptHost> &script : _scripts) {
			script->ProcessEvent(type);
		}
	}
    ```
    * `ScriptHost::ProcessEvent` invokes `CallEventCallback` on a `ScriptingContext` object which invokes `LuaScriptingContext::InternalCallEventCallback`

## Adding bankswitch event, logging

1. Add event type to enum
2. Add event to Lua mapping array
3. Catch bankswitching in MMC3
4. Call addTrace and processInterrupt like `CPU::IRQ` does

Also can add `TraceLog` function to `LuaApi::Log`

**MINIMUM NEEDED**:
1. Lua-trappable bankswitch event **AND** `emu.traceLog`
2. OR directly dumping bankswitch events into trace log

## MMC3

* core/MMC3.h (no CPP file), inherits BaseMapper.h/.cpp
* Look at NROM.h as simple mapper example (vs BaseMapper which has dozens of methods)
    ```
	virtual uint16_t GetPRGPageSize() override { return 0x4000; }
	virtual uint16_t GetCHRPageSize() override { return 0x2000; }

	virtual void InitMapper() override
	{
		SelectPRGPage(0, 0);
		SelectPRGPage(1, 1);

		SelectCHRPage(0, 0);
	}
    ```
    * args: (slot, page)
* `SelectPRGPage` calls `SetCpuMemoryMapping` in BaseMapper
    * This manipulates `_prgPages`, `_prgMemoryAccess`, `_prgMemoryType`, `_prgMemoryOffset`, byte arrays in BaseMapper.h
    * (SetCpuMemoryMapping calls overloaded versions of itself but eventually sets these)
* MMC3.h: see `UpdateChrMapping()`/`UpdatePrgMapping()`. Calls PRG/CHR page selection using `_registers` 8-byte array which stores values seen in register writes to `$8001`
    * `virtual void WriteRegister(uint16_t addr, uint8_t value) override`
    * Useful? Not for abs. mapping. 
* What does StreamState (in mapper code) do?
* Of interest? `GetAbsoluteAddressAndType` in BaseMapper
* Of interest? `ToAbsolutePrgAddress` in MemoryManager