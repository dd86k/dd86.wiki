What can DD-DOS do so far?

- [x] Embed "Hello World" in machine code and run it
- [x] Execute HELLOW.COM (Hello world, COM)
- [ ] Execute HELLOW.EXE (Hello world, MZ)
- [ ] Execute an invalid EXE (PE32) and display "This program cannot be run in DOS mode"
- [ ] Execute QBASIC.EXE
- [ ] Execute QBASIC.EXE /EDITOR
- [ ] Execute MSD.EXE (Microsoft Diagnostics)
- [ ] Execute PD.EXE (PICK DIRECTORY)
- [ ] Execute EDIT.COM (`QBASIC.EXE /EDITOR`)
- [ ] Compile a sample program in Turbo C 2.0
- [ ] Play Rogue (the original game!)

# Short-term goals
- Interpreter
  - [ ] Complete 8086 interpreter
- DD-DOS
  - [ ] Complete EXE support

# Medium-term goals
- Interpreter
  - [ ] Complete i486 interpreter
- DD-DOS
  - [ ] Virtual disk support (folder)
  - [ ] Virtual diskette support (folder)

# Long-term goals
- Settings (including more CLI options)
- Interpreter
  - Dynamic memory -- Allocate on the go ("ballooning")
- Add shellhost/script engine
- Add `-c COMMAND` support
- Virtual disk support (e.g. VDI, VMDK, etc.)
- Virtual diskette support (e.g. IMG)
- Virtual mouse support and light-pen integration
- User manual