# salesforce-deck — Claude Code Skill

Generates a Salesforce-branded HTML presentation from a source PDF, then creates a Python automation script using `python-pptx` to compile it into a high-fidelity PowerPoint (`.pptx`).

> **Note:** This skill is an interim solution until Salesforce supports additional Google Workspace API credentials, enabling future integration with Google Slides via Claude Code.

*Date: 05/18/26*

## What it does

1. Reads a PDF you provide
2. Builds a single-file `presentation.html` with Salesforce branding (colors, fonts, layout)
3. Generates a `convert_presentation.py` script that converts the HTML into a `.pptx` file

## Install

```bash
git clone https://github.com/omarrmcdonald/OM-salesforce-deck-claude-skill ~/.claude/skills/salesforce-deck
```

Restart Claude Code (or open a new session), then use it by typing:

```
/salesforce-deck
```

## Usage

After invoking `/salesforce-deck`, Claude will prompt you for:

1. Path to your source PDF
2. Slide structure / descriptions (e.g., "Slide 1: Intro, Slide 2: Data Matrix")
3. Desired output filename (e.g., `my_deck.pptx`)

## Requirements

- [Claude Code](https://claude.ai/code)
- Python 3 with `python-pptx` installed (`pip install python-pptx`)
