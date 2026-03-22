# anki-manager

A Claude Code plugin that manages Anki flashcard decks and creates study cards using the [anki-cli](https://github.com/davidferreiraa/anki-cli) tool. Send a study summary and get well-organized, tagged flashcards added directly to your Anki collection.

## Prerequisites

1. **Anki Desktop** installed and running on macOS
2. **AnkiConnect add-on** installed in Anki (add-on code: `2055492159`)
3. **anki-cli** installed:
   ```bash
   pip install git+https://github.com/davidferreiraa/anki-cli.git
   ```

## Installation

```bash
# 1. Add the marketplace
/plugin marketplace add davidferreiraa/anki-manager

# 2. Install the plugin
/plugin install anki-manager@anki-manager
```

## What it does

- Converts study summaries/resumes into organized Anki flashcards
- Creates hierarchical deck structures (e.g., `DevOps::Docker`, `Java::Streams`)
- Auto-generates relevant tags for each card
- Manages decks: list, create, delete, view stats
- Searches and browses existing cards
- Imports/exports cards (JSON and CSV)
- Shows study statistics and due cards

## Usage examples

Just talk to Claude naturally:

- *"Aqui meu resumo sobre Docker. Cria as cartas pra mim."*
- *"Quero ver quais decks eu tenho e quantas cartas estao pendentes."*
- *"Adiciona esse conceito no meu Anki: polimorfismo e quando usar interfaces vs classes abstratas."*

## License

MIT
