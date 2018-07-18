# Why does this exist?

At first, while DOSBox is an almost-perfect solution, I wanted a native dosemu experience on Windows, being able to run executables in the command line and stay in the command line. Note: dosemu does not work under Windows 10's Linux subsystem.

Secondly, NTDVM only exists on 32-bit versions of Windows. By emulating the entire PC, dd-dos plans to be ran on many platforms.

Therefore, I wanted a project that can be run on any platforms, replacing NTDVM and dosemu.

# Why in D?

D is supported on major platforms (Windows, macOS, Linux, most BSDs) and instruction sets (x86, ARM, etc.), which makes it a prime candidate for multi-platform support.

D also has a nice set of language features, such as `@property`, `align`, default parameter values (still available in extern (C)), and included unit testing.

## Why strictly in betterC?

While I find D a good language, I do not need any features from the D runtime, including the Garbage Collector.

# When does a stable release will come out?

I'm clueless myself. You can still check out the [Roadmap](https://github.com/dd86k/dd-dos/wiki/Roadmap), email me, or send me a message over some messaging platform.