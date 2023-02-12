One of the highest impact things cargo-dist can do is help users optimize the crap out of their final binaries while still making them debuggable locally and remotely. Situations that might merit debugging include:

* Uncontrolled Crashes (segfault, abort, ...)
* Controlled Crashes (panic, unwind, ...)
* Inspection (gdb, lldb, rr, windbg, ...)
* Profiling (perf, instruments, ...)

All of these things have wildly different tools/implementations but they're all driven by the same information