# Snippets

## Purpose
Reusable content templates. Referenced by blueprints via `contentFrom`.

## Current Files
- **CLAUDE.md**: Default project agent instructions (basic)
- **claude.project.json.template**: MCP server config template
- **envrc.example**: direnv template with secret placeholders
- **gitignore.common**: Standard ignores (.aim, .envrc, node_modules, etc.)

## Usage Pattern
Blueprint specifies:
```json
{ "path": "target", "contentFrom": "snippets/filename" }
```
Agent reads `snippets/filename`, replaces placeholders, writes to `target`.

## Placeholder Support
Snippets can contain `{{PLACEHOLDER}}` syntax. Resolved during application.

## Testing (TDD)
1. Create snippet with placeholders
2. Reference in test blueprint
3. Apply via agent
4. Assert: content correct, placeholders replaced
5. Verify: file permissions match spec

## File Guidelines
- **envrc.example**: Comment each var, mark which are required
- **gitignore.common**: Only universal ignores, no project-specific
- **claude.project.json.template**: Valid JSON, use placeholders sparingly
- **CLAUDE.md**: Generic agent setup, not project-specific

## Modification Protocol
1. Edit snippet file
2. Check all blueprints that reference it
3. Test each blueprint application
4. Update this `claude.md`
5. Commit snippet + doc + affected blueprints atomically

## Edge Cases
- Snippet contains literal `{{`: Escape with `\\{{` (if needed in future)
- Missing snippet: Agent fails before writing any files
- Binary files: Not supported, use inline base64 in blueprint if needed

## YAGNI
Only add snippets when 2+ blueprints need same content. Inline first.
