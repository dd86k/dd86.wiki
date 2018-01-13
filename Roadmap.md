# Short-term goals
- Interpreter
  - Complete 8086 interpreter
- DD-DOS
  - Complete EXE support (relocations!)

# Medium-term goals
- Interpreter
  - Complete i486 interpreter
- DD-DOS
  - Virtual disk support (folder)
  - Virtual diskette support (folder)
- Add more unittests

# Long-term goals
- Settings (including more CLI options)
- Interpreter
  - Dynamic memory -- Allocate on the go
- DD-DOS
  - Add shellhost/script engine
  - Add `-c COMMAND` support
  - Virtual disk support (file, e.g. VDI, VMDK)
  - Virtual diskette support
  - Virtual mouse support and light-pen integration
- User manual

# Current Progress
What can DD-DOS do so far?

- [x] Embed "Hello World" in machine code and run it
- [x] HELLOW.COM (Hello world, COM)
- [ ] HELLOW.EXE (Hello world, MZ)
- [ ] COMMAND.COM
- [ ] EDIT.COM (`QBASIC.EXE /EDITOR`)
- [ ] QBASIC.EXE
- [ ] QBASIC.EXE /EDITOR
- [ ] Compile a sample program with Turbo C 2.0
- [ ] Rogue (the original game!)