# sw-cor24-isa

COR24 ISA definitions — opcodes, encoding tables, register names, branch constants.

Part of the [COR24 ecosystem](https://github.com/sw-embed/sw-cor24-project).

A small foundational crate consumed by the emulator, assembler, and the C
cross-transpiler. No runtime, no CLI; optional `serde` feature for serialization.

## Cargo dep

```toml
[dependencies]
cor24-isa = { path = "../sw-cor24-isa" }
# or with serde:
cor24-isa = { path = "../sw-cor24-isa", features = ["serde"] }
```

## Modules

- `opcode` — instruction format, opcodes, decoded instructions
- `register` — register names and lookup helpers
- `branch` — branch offset constants and `can_short_branch` helper
- `encode` — encoding tables

## Links

- Blog: [Software Wrighter Lab](https://software-wrighter-lab.github.io/)
- Discord: [Join the community](https://discord.com/invite/Ctzk5uHggZ)
- YouTube: [Software Wrighter](https://www.youtube.com/@SoftwareWrighter)

## License

Copyright (c) 2026 Michael A Wright. MIT-licensed; see [LICENSE](LICENSE).
