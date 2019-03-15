## Trace Logger

* core/TraceLogger.cpp
    * `void TraceLogger::GetTraceRow(string &output, State &cpuState, PPUDebugState &ppuState, DisassemblyInfo &disassemblyInfo)`
    * `State` defined in types.h, `PPUDebugState` in DebuggerTypes.h

## MMC3

* core/MMC3.h (no CPP file), inherits BaseMapper.h/.cpp
* Look at NROM.h as example. Just sets PRG, CHR pages and overrides prg/chr size accessors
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