# Claude Instructions for Obsidian Skill

## Project Overview

This is a Claude Code skill that integrates with Obsidian vaults via `obsidian-cli`. The skill enables reading, creating, searching, and managing markdown notes.

## Key Files

- `skills/obsidian/SKILL.md` - Main skill definition (installed to `~/.claude/skills/obsidian/`)
- `skills/obsidian/examples.md` - Usage examples

## Working with Obsidian Notes

### Formatting Best Practices

When creating or appending to notes:

1. **Use proper markdown structure**
   - Start with a `# Heading` for the note title
   - Use `##` for major sections
   - Use `---` for horizontal rules between unrelated sections

2. **Include frontmatter for metadata**
   ```yaml
   ---
   created: 2024-01-15
   tags: [topic, category]
   status: draft
   ---
   ```

3. **Use Obsidian-compatible syntax**
   - Wikilinks: `[[note-name]]` or `[[note-name|display text]]`
   - Tags: `#tag` in body or `tags: [tag1, tag2]` in frontmatter
   - Tasks: `- [ ] incomplete` and `- [x] complete`

4. **Preserve existing content structure**
   - When appending, add blank lines before new sections
   - Don't modify existing frontmatter unless asked
   - Maintain consistent heading hierarchy

### Error Handling

When vault operations fail:

1. **"Cannot find vault config"** - Default vault not set
   - Guide user to run: `obsidian-cli set-default "vault-name"`

2. **"Cannot find note in vault"** - Note doesn't exist
   - Search for similar names before giving up
   - Offer to create the note if appropriate

3. **Permission errors** - File access issues
   - Check vault path is accessible
   - Verify file isn't open in another application

### Multi-Vault Scenarios

When user has multiple vaults:

1. Check current default: `obsidian-cli print-default`
2. Use `--vault` flag for one-off operations
3. Ask user which vault if ambiguous
4. Remember vault context within a conversation

## Development Notes

### Testing Changes

To test skill changes locally:

```bash
# Symlink to Claude's skill directory
ln -sf $(pwd)/skills/obsidian ~/.claude/skills/obsidian

# Restart Claude Code to reload skills
```

### CLI Limitations (v0.2.0)

See `CLI_BEHAVIOR.md` for full details. Key points:

- `create` command requires Obsidian running → use direct file writes
- `search`/`search-content` are interactive → use grep instead
- `frontmatter` command doesn't exist → parse/edit files directly
- `print`, `move`, `delete` work without Obsidian running
