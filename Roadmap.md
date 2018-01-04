# Short-term goals
- Interpreter
  - Complete 8086 interpreter
- DD-DOS
  - Complete EXE support (relocations!)

# Medium-term goals
- Interpreter
  - Complete i486 interpreter
- Settings
- DD-DOS
  - Add shellhost/script engine
  - Add `-c COMMAND` support
- Add more unittests

# Long-term goals
- Interpreter
  - Dynamic memory -- Allocate on the go
- DD-DOS
  - Virtual disk support
  - Virtual diskette support
  - Virtual mouse support and light-pen integration
- Remake logger module
- User manual

# Current Progress
What can DD-DOS run or do so far?

- [x] Embedded "Hello World" in machine code
- [x] HELLOW.COM (Hello world, COM)
- [ ] HELLOW.EXE (Hello world, MZ)
- [ ] COMMAND.COM
- [ ] QBASIC.EXE
- [ ] QBASIC.EXE /EDITOR
- [ ] EDIT.COM (Calls `QBASIC.EXE /EDITOR`)
- [ ] Rogue (Original game!)