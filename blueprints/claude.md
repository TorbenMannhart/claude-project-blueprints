# Blueprints

## Purpose
JSON templates defining project scaffolds. Agents parse these to generate consistent project structures.

## Schema
```json
{
  "name": "blueprint-id",
  "placeholders": { "KEY": "description or empty" },
  "files": [
    {
      "path": "target/path",           // Required
      "content": "inline content",     // OR
      "contentFrom": "snippets/file",  // path relative to repo root
      "mode": "0644",                  // Optional: file permissions
      "append": true                   // Optional: append vs overwrite
    }
  ],
  "postApply": [
    "AIM:create_entities(key=val)",    // Knowledge graph seeds
    "CHECKLIST:user instruction"       // Human action items
  ]
}
```

## Placeholders
- Syntax: `{{PLACEHOLDER_NAME}}`
- Replaced during blueprint application
- Common: `{{PROJECT_NAME}}`, `{{DB_URL_RO}}`
- Define in `placeholders` object even if empty

## Files Array
- **path**: Target file location in new project
- **content**: Inline string (use `\\n` for newlines)
- **contentFrom**: Path to template in this repo (`snippets/`, etc.)
- **mode**: Unix permissions (default: 0644)
- **append**: If true, append idempotently (e.g., `.gitignore`)

## Post-Apply Actions
- `AIM:*`: Knowledge graph operations (entities, relations, observations)
- `CHECKLIST:*`: User tasks (fill secrets, run commands)

## Current Blueprints
- **webapp.json**: Web app/monorepo starter
- **service.json**: Backend service + DB
- **lib.json**: Library/package starter

## Testing Strategy (TDD)
1. Write test blueprint with known structure
2. Agent applies it to temp dir
3. Assert: files exist, content matches, placeholders replaced
4. Assert: AIM entities created
5. Clean up temp dir

## Modification Protocol
1. Update JSON schema
2. Update this `claude.md`
3. Test with setup agent
4. Commit atomically
5. **Never** leave docs stale

## Edge Cases
- Placeholder in `contentFrom` file: resolved after loading
- Missing `contentFrom` file: fail fast with clear error
- Duplicate file paths: last wins (warn in logs)
- Invalid JSON: agent must validate before writing

## YAGNI Reminders
- Don't add blueprints until needed
- Don't add placeholders for future features
- Don't overcomplicate file resolution logic
