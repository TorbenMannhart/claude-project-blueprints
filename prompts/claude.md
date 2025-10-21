# Prompts

## Purpose
Agent instruction files. Define behavior for project setup workflows.

## Current Prompts
### project_setup_agent.md
Entry point for blueprint application.

**Input**: Blueprint name + placeholder values
**Steps**:
1. Fetch blueprint JSON (GitMCP or local)
2. Load `contentFrom` files, replace `{{PLACEHOLDERS}}`
3. Write files via Filesystem API
4. Seed AIM knowledge graph
5. Output checklist

**Output**: Success + checklist OR error with rollback state

## Format Conventions
- Markdown with clear sections
- Imperative tone: "Fetch X", "Write Y"
- Numbered steps for sequences
- Stop conditions explicit
- Error handling: fail fast, no partial states

## Testing (TDD)
1. Mock agent with prompt
2. Provide test inputs
3. Assert: correct API calls made
4. Assert: proper error messages
5. Test edge cases (missing files, bad placeholders)

## Modification Protocol
1. Change prompt file
2. Update this `claude.md` with impact
3. Test agent behavior
4. Document new inputs/outputs
5. Commit with prompt + docs together

## Extension
New agent → new `.md` file. Document here immediately.

## YAGNI
Don't create prompts for hypothetical agents. Add when needed.
