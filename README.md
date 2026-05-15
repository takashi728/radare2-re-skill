# 🔧 Radare2 Reverse Engineering Skill

A complete reverse engineering skill pack for AI coding agents using radare2 (`r2`). Includes:

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | Full r2 skill — open files, static analysis, patching, debugging, ESIL emulation, visual/graph mode, search, grep iterators, config toggles, plugin ecosystem, integration with Ghidra/Frida/GDB/QEMU |
| [`cheatsheet.md`](cheatsheet.md) | One-page quick reference for all core commands |
| [`r2-investigator.md`](r2-investigator.md) | Subagent spec — automated binary triage (functions, strings, xrefs, imports) with compressed output |
| [`r2-patch-builder.md`](r2-patch-builder.md) | Subagent spec — safe binary patching (NOP, JMP, raw bytes) with undo cache |

## What's inside

- **200+ commands** across analysis, navigation, disassembly, search, patching, debugging, ESIL emulation, visual mode, and graph mode
- **Compressed output protocol** — subagents produce ~60% smaller output to preserve main context in long sessions
- **Safety-first patching** — write cache, verify-then-modify, commit-on-confirm workflow
- **Plugin ecosystem** — r2ghidra, r2dec, r2frida, r2ai, r2yara, r2pipe
- **Integration** — Ghidra, Frida, GDB, QEMU, WinDbg, Unicorn

## Requirements

```bash
r2 -v                     # radare2 v6.1.4+
pip install r2pipe        # Python scripting
r2pm -i r2ghidra          # Ghidra decompiler (optional)
r2pm -i r2dec             # Alternative decompiler (optional)
r2pm -i r2frida           # Frida integration (optional)
```

## License

MIT
