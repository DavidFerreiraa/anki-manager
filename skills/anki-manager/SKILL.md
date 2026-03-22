---
name: anki-manager
description: >
  Manages Anki flashcard decks and creates study cards using the anki-cli tool.
  Use this skill whenever the user wants to: create Anki cards or decks, manage existing
  decks (list, delete, reorganize), send a study resume/summary to be turned into flashcards,
  review what's in their Anki collection, import/export cards, check study stats, or anything
  related to Anki and spaced repetition. Also trigger when the user mentions "flashcards",
  "cards", "Anki", "deck", "spaced repetition", "review cards", or shares a text/resume and
  says something like "turn this into cards", "I want to study this", "create cards from this".
  Even casual mentions like "add this to Anki" or "I need to memorize this" should trigger
  this skill.
compatibility: Requires macOS, Anki Desktop with AnkiConnect add-on (code 2055492159), and anki-cli Python package
metadata:
  author: davidferreiraa
  version: "1.0.0"
---

# Anki Manager

You have access to the `anki` CLI tool installed on the user's macOS. This tool communicates with Anki via AnkiConnect (Anki must be running with the AnkiConnect add-on installed).

## Prerequisites

First, verify that the `anki-cli` tool is installed:

```bash
anki --version
```

If the command is not found, tell the user to install it:

```bash
pip install git+https://github.com/davidferreiraa/anki-cli.git
```

Then verify that Anki is reachable:

```bash
anki ping
```

If the ping fails, tell the user to open Anki on their Mac and make sure the AnkiConnect add-on is installed and active (add-on code: `2055492159`). Don't try to proceed without a successful ping — nothing will work.

### Detect Model and Field Names (Required)

Anki's interface language affects model and field names. **Never assume "Basic", "Front", or "Back"** — always detect them first:

```bash
anki models
```

Look for the basic model (e.g., "Basic", "Básico", "Basico") and note its exact field names (e.g., "Front"/"Back" or "Frente"/"Verso"). Use these exact names in all commands and JSON files. Store them mentally as `$MODEL`, `$FIELD_FRONT`, and `$FIELD_BACK` for the session.

## Core Workflow: Resume to Flashcards

This is the primary use case. The user sends a study resume (a summary of what they're learning) and you turn it into high-quality Anki cards. Here's how:

### 1. Understand the Resume

Read the resume carefully. Identify the main subject (matéria) and specific topic (assunto). These determine the deck structure.

### 2. Research Key Topics

Based on the resume content — and only the resume content — identify the most important concepts that deserve flashcards. Think about what a student would actually need to recall later. Focus on:

- Core definitions and concepts
- Key distinctions (X vs Y)
- Important principles or rules
- Common pitfalls or misconceptions
- Practical applications

Don't invent content beyond what the resume covers. The resume is the source of truth. But you can deepen explanations and add clarity when writing the card backs — the goal is that someone reading just the card back would understand the concept well.

### 3. Create the Deck Structure

Use hierarchical decks with the `::` notation to organize by subject and topic:

```
Matéria::Assunto
```

Examples:
- `Arquitetura de Software::Clean Architecture`
- `Java::Streams e Lambdas`
- `Banco de Dados::Modelagem Relacional`
- `DevOps::Docker`

First check if the deck already exists:

```bash
anki deck list
```

If it doesn't exist, create it:

```bash
anki deck create "Matéria::Assunto"
```

### 4. Write the Cards

Create cards in Portuguese. Use a mixed format depending on the content:

**Question/Answer cards** — for facts, definitions, rules:
- Front: A clear, specific question
- Back: A concise, complete answer

**Concept/Explanation cards** — for deeper topics:
- Front: The concept name or a "What is X?" / "Explain X" prompt
- Back: A well-structured explanation (can be longer, but avoid walls of text)

Guidelines for writing good cards:
- One idea per card. If you're covering multiple things, make multiple cards.
- Make the front specific enough that there's one clear correct answer.
- Avoid yes/no questions — they're too easy to guess.
- Use concrete examples in the back when they help understanding.
- Keep language natural and clear, not overly academic.

### 5. Add Cards with Tags

Use the `anki card add` command for each card. Always include relevant tags for filtering and organization later.

Use `--model` with the exact model name detected in Prerequisites, and `--front`/`--back` maps to the detected field names automatically via the CLI flags:

```bash
anki card add \
  --deck "Matéria::Assunto" \
  --model "$MODEL" \
  --front "O que é o Princípio da Inversão de Dependência?" \
  --back "É um dos princípios SOLID que diz que módulos de alto nível não devem depender de módulos de baixo nível — ambos devem depender de abstrações. Na prática, isso significa programar para interfaces, não para implementações concretas." \
  --tags "solid dip arquitetura"
```

Generate tags automatically based on the content. Good tags are:
- Short and lowercase (use hyphens for multi-word: `clean-arch`)
- Topical (what the card is about: `polimorfismo`, `docker`, `sql`)
- Categorical when useful (like `principio`, `padrao-de-projeto`, `comando`)

### 6. Batch Import Alternative

For larger sets of cards (10+), it can be more efficient to create a JSON file and import it.

**Important:** use the exact field names detected in Prerequisites (e.g., `"Frente"`/`"Verso"` instead of `"Front"`/`"Back"` on Portuguese installs). Also ensure the deck exists before importing — create it explicitly if needed.

```bash
# 1. Create the deck if it doesn't exist yet
anki deck create "Matéria::Assunto"

# 2. Create a JSON file using the detected field names
cat > /tmp/anki_cards.json << 'JSONEOF'
[
  {"$FIELD_FRONT": "pergunta 1", "$FIELD_BACK": "resposta 1"},
  {"$FIELD_FRONT": "pergunta 2", "$FIELD_BACK": "resposta 2"}
]
JSONEOF

# 3. Import into the deck with the correct model
anki io import /tmp/anki_cards.json \
  --deck "Matéria::Assunto" \
  --model "$MODEL" \
  --tags "tag1 tag2"
```

Replace `$FIELD_FRONT`, `$FIELD_BACK`, and `$MODEL` with the actual names from `anki models` output.

Note: when using batch import, all cards get the same tags. If you need different tags per card, use individual `anki card add` commands or split into multiple imports grouped by tag.

### 7. Confirm to the User

After adding cards, show a summary:
- How many cards were created
- Which deck they went into
- The tags that were applied
- A quick preview of a few example cards (front only) so the user can sanity-check

## Deck Management Commands

Beyond creating cards from resumes, you can help the user manage their Anki collection:

Read `references/anki-cli-commands.md` for the full command reference. Here's a quick overview:

| Task | Command |
|------|---------|
| List all decks | `anki deck list` |
| Create a deck | `anki deck create "Name"` |
| Delete a deck | `anki deck delete "Name" --yes` |
| Deck stats | `anki deck stats` |
| Search cards | `anki browse search "query"` |
| Show a card | `anki browse show <note_id>` |
| List cards in deck | `anki browse deck "Name"` |
| Add tags to cards | `anki tag add "tags" "query"` |
| Remove tags | `anki tag remove "tags" "query"` |
| Export cards | `anki io export "query" output.json --format json` |
| Import cards | `anki io import file.json --deck "Name"` |
| Study stats | `anki stats overview` |
| Due cards | `anki stats due` |
| Sync | `anki sync` |

## Important Notes

- **Anki must be running** on the user's Mac for any command to work. Always ping first.
- **Never assume model/field names.** Always run `anki models` at the start of every session. On Portuguese installs the basic model is "Básico" with fields "Frente"/"Verso"; on English installs it's "Basic" with "Front"/"Back". Using the wrong names causes silent or fatal import errors.
- **Always create the deck before batch import.** The `anki io import` command does not auto-create decks — it will fail for every card if the deck doesn't exist. Run `anki deck create` first.
- **Don't create duplicate cards.** Before adding cards to an existing deck, check what's already there with `anki browse deck "DeckName"` to avoid redundancy.
- **Respect the resume boundary.** When creating cards from a resume, stick to what the resume covers. You can enrich explanations, but don't introduce entirely new topics the user didn't mention.
- **Card quality > quantity.** Better to create 10 excellent cards than 30 mediocre ones. Each card should teach something worth remembering.
