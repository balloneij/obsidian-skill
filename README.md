# Obsidian Skill for Claude Code

A Claude Code skill that enables interaction with Obsidian vaults. Read, create, search, and manage your markdown notes directly from Claude conversations.

## Features

- **Read notes** - Retrieve content from your vault
- **Create notes** - Save research, meeting notes, summaries
- **Search notes** - Find information across your knowledge base
- **Move/rename notes** - Organize vault structure (auto-updates wikilinks)
- **Delete notes** - Clean up your vault
- **Multi-vault support** - Work with multiple Obsidian vaults

## Prerequisites

1. Install [obsidian-cli](https://github.com/Yakitrak/obsidian-cli)
2. Set your default vault: `obsidian-cli set-default "your-vault-name"`

## Installation

### Option A: Personal Installation

Install for yourself across all projects:

```bash
# Clone directly to Claude's skill directory
git clone https://github.com/YOUR_USERNAME/obsidian-skill ~/.claude/skills/obsidian

# Or symlink for development
ln -s /path/to/obsidian-skill/skills/obsidian ~/.claude/skills/obsidian
```

### Option B: Project Installation

Install for a specific project (shared via version control):

```bash
# Copy skill into project
mkdir -p .claude/skills
cp -r /path/to/obsidian-skill/skills/obsidian .claude/skills/

# Commit to share with team
git add .claude/skills/obsidian
git commit -m "Add Obsidian skill for Claude"
```

### Restart Claude Code

After installation, restart Claude Code for the skill to be discovered:

```bash
exit
claude
```

## Usage

Once installed, Claude will automatically use the skill when you mention your vault or notes:

```
"Search my vault for notes about authentication"
"Save these meeting notes to my Obsidian vault"
"What did I write about project X?"
"Move my recipe notes into a Recipes folder"
```

### Verify Installation

Ask Claude:
```
What skills are available?
```

## Capabilities

| Operation | How It Works |
|-----------|--------------|
| Read notes | `obsidian-cli print "note-name"` |
| Create notes | Direct file write to vault path |
| Search content | `grep` on vault directory |
| Move/rename | `obsidian-cli move` (updates wikilinks) |
| Delete | `obsidian-cli delete` |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Skill not appearing | Check path: `~/.claude/skills/obsidian/SKILL.md` exists. Restart Claude. |
| `obsidian-cli: command not found` | Install obsidian-cli and ensure it's on PATH |
| `Cannot find vault config` | Run `obsidian-cli set-default "vault-name"` |
| `Vault not found in Obsidian config` | Verify vault exists in Obsidian app |
| `Cannot find note in vault` | Check note name/path spelling |

## Technical Details

This skill works by:

1. Using `obsidian-cli` for operations that work without Obsidian running (read, move, delete)
2. Using direct filesystem operations for creating/appending notes
3. Using `grep` for non-interactive content search

## File Structure

```
obsidian-skill/
├── skills/
│   └── obsidian/
│       ├── SKILL.md        # Main skill definition
│       └── examples.md     # Usage examples
├── CLAUDE.md               # Claude instructions
└── README.md               # This file
```

## License

MIT
