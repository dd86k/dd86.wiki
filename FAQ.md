# Why does this exist?

At first, while DOSBox is an great solution, I wanted a NTDVM-like experience on Windows, being able to run executables in the command line and stay in the command line. Note: dosemu does not work under Windows 10's Linux subsystem.

Secondly, NTDVM only exists on 32-bit versions of Windows. By emulating the entire IBM PC, dd-dos plans to be ran on many platforms.

Therefore, I wanted a project that can be run on any platforms, replacing NTDVM and dosemu.

# Why in D?

D is supported on major platforms (Windows, macOS, Linux, most BSDs) and platforms (x86, ARM), which makes it a prime candidate for multi-platform support.

D has a great standard that works on all platforms and lets me have precise control over my code. 

## Why strictly in betterC?

While D is a good language, I do not need any features from the D runtime, including the Garbage Collector, restricting myself to the standard C runtimes.

# When does a stable release will come out?

I'm clueless myself. You can still check out the [Roadmap](https://github.com/dd86k/dd-dos/wiki/Roadmap), email me, or send me a message over some messaging platform.