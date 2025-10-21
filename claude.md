# Project: Blueprint System

## Purpose
Machine-readable project scaffolds. Agents fetch blueprints, write files, seed memory.

## Structure
```
blueprints/  → template definitions (JSON)
config/      → agent configs
prompts/     → agent instructions
snippets/    → reusable content templates
```

## Core Principles
- **TDD**: Write tests first. No exceptions.
- **YAGNI**: Build only what's needed now. No speculation.
- **Concision**: Sacrifice grammar. Optimize for information density.

## Documentation Strategy
Each subfolder has `claude.md`:
- **Root** (here): birds-eye view, structure, principles
- **Subfolders**: detailed context, file purposes, schemas
- **Deeper levels**: specific implementations, edge cases

**CRITICAL**: Update relevant `claude.md` when changing code. Documentation drift = failure.

## Workflows
1. Agent reads blueprint JSON
2. Resolves `contentFrom` paths, replaces `{{PLACEHOLDERS}}`
3. Writes files via Filesystem API
4. Seeds AIM knowledge graph
5. Outputs checklist

## Security Model
- No secrets in blueprints
- `.envrc` for tokens (gitignored)
- Read-only DB creds only

## Extension Points
- Add blueprints: new JSON in `blueprints/`
- Modify templates: edit `snippets/`
- Change agent behavior: update `prompts/`

## Quick Start
```bash
# Agent fetches via GitMCP
# Applies blueprint: writes files, seeds AIM
# User: fill .envrc, direnv allow
```

See subfolder `claude.md` for details.
