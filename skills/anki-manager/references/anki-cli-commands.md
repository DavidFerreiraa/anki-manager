# anki-cli Command Reference

Full reference for the `anki` CLI tool. Requires Anki running with AnkiConnect add-on.

## Table of Contents

1. [Global Options](#global-options)
2. [Connection & Sync](#connection--sync)
3. [Deck Management](#deck-management)
4. [Card Management](#card-management)
5. [Browse & Search](#browse--search)
6. [Tags](#tags)
7. [Import / Export](#import--export)
8. [Statistics](#statistics)
9. [Models](#models)
10. [Search Query Syntax](#search-query-syntax)

---

## Global Options

```
--url <url>      AnkiConnect URL (default: http://localhost:8765, or env ANKI_CONNECT_URL)
--version        Show version
--help           Help for any command
```

## Connection & Sync

```bash
anki ping          # Check if AnkiConnect is reachable
anki sync          # Trigger AnkiWeb sync
```

## Deck Management

```bash
anki deck list                    # List all decks with IDs
anki deck create "Name"           # Create deck (supports :: for hierarchy)
anki deck delete "Name" [--yes]   # Delete deck and all its cards
anki deck stats [name]            # Show stats (new/learn/review) for one or all decks
```

### Hierarchical Decks

Use `::` to create nested decks:
```bash
anki deck create "Python::Basics"
anki deck create "Arquitetura::Clean Architecture::Use Cases"
```

## Card Management

### Add a Single Card

```bash
anki card add \
  --deck "DeckName" \
  --front "Question text" \
  --back "Answer text" \
  --model "Basic" \
  --tags "tag1 tag2 tag3" \
  --allow-duplicate
```

All flags are optional — if omitted, the CLI will prompt interactively.
Default model is "Basic" (fields: Front, Back).

### Quick Add (Shortcut)

```bash
anki quick "Front text" "Back text" --deck "DeckName"
```

### Batch Add (Interactive Loop)

```bash
anki card batch --deck "DeckName" --model "Basic" --tags "tag1 tag2"
```

Prompts for cards in a loop. Enter empty first field to stop.

### Delete Cards

```bash
anki card delete <note_id> [<note_id> ...] [--yes]
```

## Browse & Search

### Search Cards

```bash
anki browse search "query" [--limit 20] [--show-tags]
```

### Show Card Details

```bash
anki browse show <note_id>    # Show all fields + tags of a note
```

### List Cards in a Deck

```bash
anki browse deck "DeckName" [--limit 20]
```

### Open Anki Browser GUI

```bash
anki browse open ["optional query"]
```

## Tags

```bash
anki tag list                              # List all tags
anki tag add "tag1 tag2" "deck:German"     # Add tags to matching notes
anki tag remove "tag1 tag2" "deck:German"  # Remove tags from matching notes
anki tag clean                             # Remove unused tags
```

## Import / Export

### Import from File

```bash
anki io import <file> --deck "DeckName" [--model "Basic"] [--tags "t1 t2"] [--allow-duplicate]
```

Supported formats: CSV and JSON.

**CSV format:**
```csv
Front,Back
"What is X?","X is..."
```

**JSON format:**
```json
[
  {"Front": "What is X?", "Back": "X is..."},
  {"Front": "What is Y?", "Back": "Y is..."}
]
```

### Export to File

```bash
anki io export "query" output.json --format json
anki io export "deck:Python" cards.csv --format csv
```

Export includes: noteId, modelName, all fields, tags.

## Statistics

```bash
anki stats overview [deck_name]    # Due cards overview (all or one deck)
anki stats due                     # Decks with cards due today
anki stats count ["query"]         # Count matching cards (or total)
```

## Models

```bash
anki models    # List available note types and their fields
```

Common models:
- **Basic**: Front, Back
- **Basic (and reversed card)**: Front, Back (creates two cards)
- **Cloze**: Text, Extra (for cloze deletions)

## Search Query Syntax

Anki's search syntax works with `browse search`, `tag add/remove`, `io export`, and `stats count`:

| Query | Meaning |
|-------|---------|
| `deck:Python` | Cards in the Python deck |
| `deck:Python::Basics` | Cards in the nested deck |
| `tag:verb` | Cards with the "verb" tag |
| `front:*pattern*` | Front field contains "pattern" |
| `is:due` | Cards due for review |
| `is:new` | New cards not yet studied |
| `added:7` | Cards added in the last 7 days |
| `"exact phrase"` | Cards containing the exact phrase |

Queries can be combined: `deck:Python tag:basics is:due`
