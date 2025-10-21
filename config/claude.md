# Config

## Purpose
Agent configuration files. Non-code settings.

## Current Files
### desktop_config.json
Claude Desktop MCP config. Maps to `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS).

**Structure**:
```json
{
  "mcpServers": {
    "server-name": {
      "command": "executable",
      "args": ["--flag", "value"],
      "env": { "VAR": "value" }
    }
  }
}
```

## Testing (TDD)
1. Validate JSON schema
2. Test with mock MCP servers
3. Assert: Claude Desktop reads correctly
4. Test env var interpolation
5. Handle missing executables gracefully

## Modification Protocol
1. Edit config file
2. Validate JSON (no parse errors)
3. Update this `claude.md` with changes
4. Test in actual Claude Desktop
5. Document any breaking changes
6. Commit config + docs together

## Security Notes
- No secrets in config files (use env vars)
- Paths should be relative or use `$HOME`
- Executables must be trusted (MCP server security model)

## YAGNI
Only add configs when actively needed. Don't pre-configure unused servers.
