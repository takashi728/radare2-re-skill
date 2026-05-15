---
name: reverse-engineering
description: |
  Radare2 reverse engineering skill. Use when user says "reverse engineer", "analyze binary",
  "use r2", "radare2", "r2 command", "crackme", "patch binary", "malware analysis",
  "disassemble", "decompile", "binary analysis", "RE", "static analysis", "dynamic analysis",
  "debug binary", "binary patching", "firmware analysis", or mentions any binary/file analysis task.
  Provides comprehensive radare2 command reference, workflows, and automation patterns.
  Companion agents: r2-investigator (static analysis), r2-patch-builder (binary patching).
license: MIT
metadata:
  tools: [bash, r2, python3, pip]
---

# Reverse Engineering with Radare2

This skill equips the AI with full radare2 (r2) knowledge for binary reverse engineering. Companion cheat sheet at [cheatsheet.md](cheatsheet.md) and specialized agents in `~/.agents/agents/`.

## Prerequisites

```bash
r2 -v                     # verify installed (v6.1.4+)
pip install r2pipe        # Python scripting
r2pm -i r2ghidra          # Ghidra decompiler plugin (pdg command)
r2pm -i r2dec             # Alternative decompiler
r2pm -i r2frida           # Frida integration for live introspection
```

## When to Delegate to Subagents

| Task | Agent | Why |
|---|---|---|
| "Analyze this binary, find functions, strings, entrypoint" | `r2-investigator` | Static analysis specialist |
| "Patch this JNZ to JMP / NOP out this check / change this byte" | `r2-patch-builder` | Patching specialist |
| Complex multi-step RE with both analysis + patching | Main thread with this skill | Need full orchestration |
| Script r2 from Python / automate analysis | Main thread | r2pipe scripting |

## Quickstart — Opening Files

```bash
r2 /bin/ls                  # read-only open + auto-analyze
r2 -w binary                # write mode (patching)
r2 -d binary                # debug mode
r2 -A binary                # open + auto-analyze (aa)
r2 -c "aaa; afl; pdf @ main" binary  # one-liner batch
r2 -q -c "afl~main" binary  # quiet mode, filtered output
```

## Essential Workflows

### Standard Static Analysis
```
1. r2 binary
2. aa              # quick analysis (or aaa for deeper)
3. iI              # binary info (arch, OS, type)
4. iz              # strings in data sections
5. ii              # imports (what external APIs used)
6. iS              # section map
7. afl             # list all functions
8. pdf @ sym.main  # disassemble main
9. axt @ addr      # find XREFs TO address
10. VV @ sym.func  # graph mode for complex function
```

### Crackme / Keygen Analysis
```
1. r2 -d crackme   # debug mode
2. aaa             # deep analysis
3. iz~serial       # find relevant strings
4. axt @ str.bad   # XREFs to "bad boy" string
5. VV @ fcn.xxxx   # graph validation function
6. db addr         # set breakpoint at key compare
7. dc              # run to breakpoint
8. dr              # examine registers (compare values)
```

### Binary Patching
```
1. r2 -w binary    # write mode
2. aaa             # analyze
3. s 0x0804849a    # seek to JNZ/JGE/etc
4. wao nop         # NOP the instruction
5. wa "jmp 0x..."  # assemble new instruction
6. wx 9090 @ addr  # write raw hex bytes
7. wc              # commit write cache
```

### Malware / Suspicious Binary
```
1. r2 -d malware
2. aaa
3. e dbg.funcarg=true    # show function args
4. dc                    # run
5. dbt                   # backtrace on crash
6. dm                    # memory maps
7. /x 00 00 00 00        # search for patterns
8. e io.va=false         # disable VA for flat binary
```

## Command Reference

### Analysis Commands

| Command | Description |
|---|---|
| `aa` | Auto-analyze (symbols + entrypoints) |
| `aaa` | Deeper analysis (more passes, function detection) |
| `aaaa` | Even deeper (with emulation, takes longer) |
| `aab` | Analyze basic blocks |
| `aac` | Analyze calls |
| `aar` | Analyze code references (find xrefs across binary) |
| `aae` | Analyze with ESIL emulation (value propagation) |
| `aap` | Find function preludes |
| `aan` | Auto-name functions after string references |
| `afl` | List all functions |
| `aflj` | List functions as JSON |
| `aflm` | List functions as makefile rules |
| `afl=` | ASCII bar graph of function address ranges |
| `afi @ funcname` | Function details (args, locals, stack frame) |
| `afn name @ addr` | Rename function at address |
| `afv` | List function variables/locals |
| `afvr` | List register variables |
| `afvb` | List BP-relative variables |
| `afc` | Calculate function cyclomatic complexity |
| `axt @ addr` | Find XREFs TO address (what references this) |
| `axf @ addr` | Find XREFs FROM address (what this references) |
| `ax` | List ALL cross-references |

### Navigation / Seeking

| Command | Description |
|---|---|
| `s addr` | Seek to address |
| `s sym.main` | Seek to symbol/function name |
| `s-1` / `s+1` | Step backward/forward 1 byte |
| `s--` / `s++` | Seek backward/forward by block size |
| `sr pc` | Seek to program counter (debug mode) |
| `so N` | Seek to Nth instruction from current |
| `u` / `U` | Undo / redo seek |
| `ss` | Seek to stack pointer (debug) |

### Disassembly & Print

| Command | Description |
|---|---|
| `pdf @ func` | Print disassembly of function |
| `pd N` | Print N instructions from current offset |
| `pD N` | Print N bytes disassembled |
| `px N` | Hexdump N bytes |
| `pxw N` | Hexdump as words (4-byte) |
| `pxq N` | Hexdump as quadwords (8-byte) |
| `psz` | Print zero-terminated string |
| `psb` | Print strings in current block |
| `pf s` | Print formatted struct/size |
| `p8 N` | Print N raw bytes (no hex formatting) |
| `pc` | Print bytes as C code array |
| `pdc @ func` | Pseudo-C decompiler output |
| `pdg @ func` | Ghidra decompiler output (requires r2ghidra) |
| `p-d @ func` | Diff of function with fcn at current seek |

### Information Commands

| Command | Description |
|---|---|
| `iI` | Binary info summary (arch, OS, format) |
| `ii` | List imports |
| `iE` | List exports |
| `iS` | List sections |
| `ir` | List relocations |
| `iz` | List strings in .rodata section |
| `izz` | List ALL strings in entire binary |
| `izj` | Strings as JSON |
| `iSz` | List sections mapped by name |
| `ie` | Show entrypoint |
| `iC` | Show checksum/hash |
| `iL` | List linked libraries |
| `ic` | List classes (Java, Swift, ObjC) |
| `it` | List file type info |
| `iT` | List compilation time info |

### Flags (Bookmarks)

| Command | Description |
|---|---|
| `f` | List all flags |
| `f flag @ addr` | Create flag at address |
| `fr old new` | Rename flag |
| `fd` | Describe current offset (show nearest flag) |
| `fj` | Flags as JSON |
| `fC name "comment"` | Add comment to flag |
| `fl` | Show flag length |
| `fs` | List flagspaces |
| `fs symbols` | Filter to flagspace "symbols" |
| `fs *` | Show all flagspaces |
| `fs.foo` | Create flagspace "foo" |
| `f-` | Delete all flags in current flagspace |

### Searching

| Command | Description |
|---|---|
| `/ string` | Search for ASCII string |
| `/x 90 90` | Search for hex bytes |
| `/v value` | Search for 32-bit value |
| `/w wide` | Search for wide char string |
| `/r sym.func` | Search for ROP gadgets referencing symbol |
| `/a "jmp eax"` | Search for assembly instruction |
| `/c "jmp eax"` | Search for assembly bytes (alias for /a) |
| `/f flag` | Search for flag by name |
| `/!` | Search for non-printable chars |
| `e search.from=0x0` | Set search start |
| `e search.to=0x10000` | Set search end |

### Writing / Patching

| Command | Description |
|---|---|
| `wa "nop;nop"` | Write assembly instructions |
| `wao nop` | NOP current instruction |
| `wao "jmp 0x8048000"` | Replace with jmp |
| `wx 90 90 90` | Write hex bytes at current offset |
| `wx @ addr!len` | Write with length limit |
| `waf file.asm` | Write assembly from file |
| `wao?` | List wao subcommands (nop, jmp, call, etc.) |
| `wc` | Write commit (save pending write cache) |
| `wci` | Write commit interrupt (abort pending writes) |
| `e io.cache=true` | Enable write cache (undoable, even without -w) |

### Debug Mode Commands

| Command | Description |
|---|---|
| `dc` | Continue execution |
| `dcu addr` | Continue until address |
| `dcs` | Continue until syscall |
| `db addr` | Set breakpoint |
| `dbc addr` | Clear breakpoint |
| `db-` | Clear all breakpoints |
| `dbi addr` | Set instruction breakpoint |
| `dbw addr` | Set watchpoint (read/write) |
| `dr` | Show all registers |
| `dr eax` | Show specific register |
| `dr eax=0x42` | Set register value |
| `drr` | Show register references (points-to) |
| `dbt` | Show backtrace |
| `dm` | Show memory maps |
| `dmp` | List mapped files/regions |
| `dk` | List signals |
| `do` | Open file in child process |
| `ds` | Step one instruction |
| `dso` | Step over |
| `dsi` | Step into |
| `de` | Detach debugger |

### ESIL Emulation

| Command | Description |
|---|---|
| `aei` | Initialize ESIL VM |
| `aeim` | Initialize ESIL VM memory |
| `aes` | Step ESIL one instruction |
| `aec` | Continue ESIL |
| `aeso` | Step over |
| `aesi` | Step into |
| `aesu addr` | Emulate until address |
| `aecu addr` | Continue emulation until address |
| `aesb` | Step backwards |
| `aets` | Show ESIL stack |
| `aetr` | Show ESIL registers |
| `aef addr` | Emulate function at address |
| `aesue addr insn` | Emulate until address, skip insn count |
| `e asm.emu=true` | Show live register state in disasm |

### Internal Grep (`~`) — Critical Skill

Pipe any output through filters:

| Expression | Effect |
|---|---|
| `afl~main` | Show only lines containing "main" |
| `afl~main:0` | Invert match (lines NOT containing main) |
| `afl~main[0]` | First match only |
| `afl~main[1]` | Second match only |
| `afl~main$` | Lines ending with "main" |
| `afl~{main}` | Show only matching column |
| `iz~password` | Find strings containing "password" |
| `pd 20~jmp` | Show only jump instructions |
| `axt~str.` | Find XREFs to strings |
| `ii~libc` | Find imports related to libc |
| `afl~+str` | Show functions containing string "str" in name |
| `afl~.sym` | Regex match |
| `afl~?` | Count matches |

### Iterators (`@@`)

Run commands across multiple targets:

| Expression | Effect |
|---|---|
| `afl @@ sym.*` | Run `afl` on each symbol match |
| `afl @@=` | Iterate over current flags |
| `axt @@ sym.*` | XREFs for all symbols |
| `pd 5 @@ sym.*` | Disassemble 5 lines at each symbol |
| `s @@ sym.*` | Seek to each symbol sequentially |
| `@@@` | Iterator variant over all flags matching glob |

### Config Toggles (`e`)

| Command | Effect |
|---|---|
| `e asm.emu=true` | Live register annotation in disasm |
| `e asm.var=true` | Show variable names |
| `e asm.comments=false` | Hide comments |
| `e asm.bytes=false` | Hide opcode bytes |
| `e asm.lines=true` | Show jump lines in disasm |
| `e io.cache=true` | Write cache (safe patching) |
| `e scr.color=1` | Color ON |
| `e scr.utf8=true` | Unicode in visual mode |
| `e dbg.funcarg=true` | Show function arg names in debug |
| `e search.from=0x0` | Search range start |
| `e search.to=0x10000` | Search range end |
| `e asm.syntax=intel` | Intel syntax (default) |
| `e asm.syntax=att` | AT&T syntax |
| `e io.va=false` | Disable virtual addressing |

### Visual Mode (`V`)

Start with `V`, cycle views with `p`:

| Key | Action |
|---|---|
| `p` | Cycle: disasm → hex → debug → summary |
| `space` | Toggle graph mode vs linear |
| `c` | Cursor mode (select bytes) |
| `hjkl` / arrows | Navigate |
| `[0-9]` | Follow jump/call hint |
| `g` | Seek to address/flag |
| `;` | Add comment at current instruction |
| `:` | Run r2 command (r2 prompt overlay) |
| `A` | Visual assembler (live preview + patch) |
| `x` | Show XREFs TO |
| `X` | Show XREFs FROM |
| `/` | Search string / highlight |
| `_` | Flags HUD (filterable overlay) |
| `?` | Show keybindings help |
| `??` | Interactive cheat sheet HUD |
| `q` | Quit visual mode |
| `Q` | Quit r2 entirely |
| `tab` / `shift+tab` | Next/prev function in graph |
| `t` / `f` | Follow true/false branch in graph |

### Graph Mode (`VV`)

| Command | Action |
|---|---|
| `VV @ func` | Enter graph mode at function |
| `VVV` | Web-based graph rendering (opens browser) |
| `t` | Follow true branch |
| `f` | Follow false branch |
| `T` | Show function callgraph |
| `tab` | Next basic block |
| `shift+tab` | Previous basic block |
| `j` / `k` | Scroll down/up |
| `o` | Open in new graph |
| `p` | Cycle graph layouts |

## Advanced Tips

- **Projects save everything:** `Ps projectname` — saves flags, comments, analysis, breakpoints. Restore with `Po projectname`. Essential for multi-session work.
- **SDB queries:** r2 metadata is stored in SDB (key-value). Query with `k anal/meta/*` or `k bin/arch`.
- **Custom aliases:** `$mycmd=pdf @ sym.main` then run `$mycmd`.
- **R2JS scripts:** Run JavaScript within r2 via `#!js` or `#!pipe node script.js`.
- **Write cache:** Always enable `e io.cache=true` before patching. Write with `wc` to commit, don't write or simply quit to discard. Safe experimentation.
- **R2pipe for automation:** Python/Node/Go/Rust APIs to script r2. `r2pipe.open("/bin/ls")` returns a pipe, use `.cmd("afl")`, `.cmdj("ij")` for JSON.
- **R2 -0 for r2pipe:** `r2 -0 binary` uses \0 as command delimiter instead of newline, cleaner for pipe protocols.
- **Internal grep can filter JSON too:** `aflj~main` filters JSON lines containing "main".
- **Multi-arch support:** r2 supports ~200 architectures. Set with `e asm.arch=arm` and `e asm.bits=32` (or 16/64).
- **Firmware / raw binary:** `r2 -b 32 -a arm rom.bin` to set arch and bits for flat binary.
- **Load JNI types automatically:** r2 auto-loads JNI types when Java class is detected.
- **Swift demangling:** r2 demangles Swift symbols automatically.

## Plugin Ecosystem

| Plugin | Install | Purpose |
|---|---|---|
| r2ghidra | `r2pm -i r2ghidra` | Ghidra decompiler (`pdg` command) |
| r2dec | `r2pm -i r2dec` | Alternative decompiler |
| r2frida | `r2pm -i r2frida` | Frida integration for live iOS/Android RE |
| r2ai | `r2pm -i r2ai` | AI/LLM assistant plugin |
| r2yara | `r2pm -i r2yara` | YARA scanner within r2 |
| r2pipe | `pip install r2pipe` | Multi-language scripting API |

## Integration With Other Tools

| Tool | How |
|---|---|
| **Ghidra** | r2ghidra plugin → `pdg` decompile; export GDL graphs |
| **Frida** | `r2 frida://usb//com.app` → live iOS/Android introspection |
| **GDB** | `r2 -d gdb://host:port` — use r2 as GDB frontend |
| **QEMU** | `r2 -d qemu://` for cross-arch user-mode debugging |
| **WinDbg** | `r2 -d windbg://host:port` for Windows kernel debugging |
| **Unicorn** | Under the hood for ESIL emulation engine |

## Resources

- [Official radare2 book](https://book.rada.re/) — full documentation
- [Cheatsheet](cheatsheet.md) — quick one-page reference in this skill directory
- [radare2 GitHub](https://github.com/radareorg/radare2)
- [r2pipe docs](https://github.com/radareorg/radare2-r2pipe)
