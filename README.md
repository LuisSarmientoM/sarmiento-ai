# sarmiento-ai

A TypeScript CLI that scaffolds OpenCode installations with the Gentle-AI persona, skills, and Engram MCP integration.

## Purpose

`sarmiento-ai` provides a command-line interface for bootstrapping and managing OpenCode agent configurations. It installs the Gentle-AI persona, synchronizes skill registries, and runs diagnostics to ensure a healthy development environment.

## Commands

| Command | Description |
|---------|-------------|
| `pnpm run build` | Compile TypeScript sources to `dist/` |
| `pnpm run dev` | Run the CLI in development mode via `tsx` |
| `pnpm run install:cli` | Link the CLI binary globally (not yet implemented) |
| `pnpm run sync` | Synchronize skills and assets (not yet implemented) |
| `pnpm run doctor` | Run environment diagnostics (not yet implemented) |

## Requirements

- Node.js >= 20
- pnpm 8.8.0 (enforced via `packageManager` field)

## Installation

```bash
pnpm install
pnpm run build
```

## License

MIT
