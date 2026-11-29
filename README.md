# Personal Helper Bot

A command-line application for managing contacts and independent text notes.

## Team

**Team name:** PyGirls

| Team member | Role | Contributions |
|-------------|------|---------------|
| Galyna Kovbasenko | Team Leader | Project architecture, unit test setup, command development, and testing |
| Olena Gokun | Scrum Master | Stand-up calls, GitHub Actions setup, command development, and testing |
| Mariia Milevska | Developer | Command development, unit test coverage, and manual testing |

## Features

- Store and manage contacts
- Add phone numbers and change existing ones
- Add email addresses and physical addresses, and search contacts by any contact field
- Track birthdays and get reminders
- Add, update, delete, and search notes
- Interactive help system
- Automatic data persistence

## Instructions

### Setup

```bash
# Enter the project directory
cd python-final-project

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install the application
python -m pip install .
```

### Run the Application

```bash
# Activate virtual environment (if not already active)
source .venv/bin/activate

# Run the application
personal-helper-bot
```

The `personal-helper-bot` command is now available after installation.

**Run from the source tree without installing the application:**
```bash
# From the project root
python src
```

### Run Tests

For development, install the project with its test and lint dependencies:

```bash
python -m pip install -e ".[dev]"
```

```bash
# Run all tests
python -m pytest
```

Check Python code with Ruff:

```bash
python -m ruff check .
```

For coverage, install the separate `coverage` package and run:

```bash
python -m pip install coverage

# Run tests with branch coverage
python -m coverage run --branch --source=src -m pytest

# Show coverage summary and uncovered lines
python -m coverage report -m

# Optional: generate an HTML report in htmlcov/
python -m coverage html
```

### Available Commands

- `help` — Show all available commands
- `help --command <command>` — Show details for a specific command
- `hello` — Get a greeting from the bot
- `add-contact --name <name> [--phone <phone> ...] [--email <email>] [--address <address>] [--birthday <DD.MM.YYYY>]` — Add a contact or update its details
- `rename-contact --name <current name> --new-name <new name>` — Rename a contact
- `delete-contact --name <contact name>` — Delete a contact after confirmation
- `add-phone --name <name> --phone <phone> [--alias <alias>]` — Add a phone, or create the contact and add its first phone
- `change-phone --name <name> --old-phone <phone-or-alias> --new-phone <phone>` — Change a phone number
- `delete-phone --name <name> --phone <phone-or-alias>` — Remove a specific phone number
- `show-contact --name <name>` — Show all details for a contact
- `show-all-contacts` — Show all contacts in the address book
- `add-birthday --name <name> --birthday <DD.MM.YYYY>` — Add or update a birthday
- `delete-birthday --name <name>` — Remove a contact's birthday
- `show-birthday --name <name>` — Show birthday for a contact
- `show-birthdays [--days <days>]` — Show upcoming birthdays for 1 to 365 days ahead, including today. Defaults to 7 days.
- `add-email --name <name> --email <email>` — Add or update a contact's email
- `delete-email --name <name>` — Remove a contact's email
- `add-address --name <name> --address <address>` — Add or update a contact's address
- `delete-address --name <name>` — Remove a contact's address
- `search-contacts (--query <query> | [--name <name>] [--email <email>] [--phone <phone>] [--address <address>] [--birthday <DD.MM.YYYY>])` — Search contacts by a query or field filters
- `add-note --title <title> --text <text> [--tags <tag> ...]` — Add a note with optional tags
- `update-note --title <title> [--text <text>] [--tags <tag> ...]` — Update text or replace tags
- `delete-note --title <title>` — Delete a note
- `search-notes (--query <query> | [--title <title>] [--text <text>] [--tags <tag> ...])` — Search notes
- `show-all-notes` — Show all notes
- `sort-notes-by-tags --tags <tag> [<tag2> ...]` — Sort notes prioritizing matching tags
- `add-note-tags --title <title> --tags <tag> [tag ...]` — Add tags to a note
- `delete-note-tags --title <title> [--tags <tag> [tag ...]]` — Remove selected tags, or all tags if `--tags` is omitted
- `exit` — Quit the program

`add-phone` defaults to the `main` alias. An alias can be any single word and must
be unique within the contact, ignoring case. Use `show-contact --name <name>` to see
each saved alias next to its number.

When `add-contact`, `add-phone`, `change-phone`, or `add-email` receives an
invalid phone number or email address, the interactive CLI asks for a replacement
without requiring the full command again. Enter `cancel` or press Ctrl+D/Ctrl+C
to cancel the command; no contact changes are applied. Other validation errors,
such as duplicate phone numbers, are reported as usual.

`show-contact` and `search-contacts` display contacts in an indented, detailed view.
`show-all-contacts` displays each contact on one compact line with icons.
Missing fields are shown as `—`. Names, field labels, and phone aliases are
colored when output goes to a terminal.
Likewise, `show-all-notes` and `sort-notes-by-tags` display compact lines, while `search-notes` shows
the title, text, and tags in an indented view. `sort-notes-by-tags` requires at least one `--tags`
value and places notes containing any of the specified tags first (preserving their existing order),
followed by the remaining notes. A note without tags shows `—` in the detailed view.
Error messages are red in a terminal; redirected output contains no color codes.
For unknown command names of at least three characters, the application may
suggest registered commands that contain the entered text or differ by a single
insertion, deletion, substitution, or swap of adjacent characters.

```text
add-phone --name Jane --phone 5550009999
add-phone --name Jane --phone 6660006666 --alias mobile
change-phone --name Jane --old-phone mobile --new-phone 8889990001
delete-phone --name Jane --phone 8889990001
add-phone --name Mary Jane --phone 0501234567 --alias home
```
`add-contact --phone` and `change-phone --new-phone` accept numbers such as
`0501234567`, `+38(050)123-45-67`, `38050-123-45-67`, and `80501234567`.
Enter each number without spaces. The app normalizes, stores, and displays
`0501234567`. Use the stored 10 digits (or a phone alias) for `--old-phone`,
and a substring of the stored digits for phone searches.

In commands that use options, names, titles, text, and search queries can
contain spaces without quotes.
Options may appear in any order; each consumes words until the next option.
Words starting with `--` are reserved for option names and cannot be used as
values. Options cannot be repeated, and each requires a value. Command input
whitespace is normalized to single spaces. For example:

```text
add-contact --name Mary Jane --phone 0501234567 0501234568 --email mary@example.com --birthday 01.01.2000
add-address --name Mary Jane --address Privit st. 5
search-contacts --name Mary Jane --address Privit st.
search-contacts --query 0501234567
search-notes --title Grocery list --tags food home
search-notes --query shopping
show-all-contacts
show-all-notes
add-note --title Grocery list --text Buy milk --tags food home
add-note-tags --title Grocery list --tags shopping
```

Note titles must be unique, ignoring case. Search commands require either a
`--query` or at least one field filter; `--query` cannot be combined with
field-specific filters. Text searches are case-insensitive substring matches,
not exact matches. Contact `--query` searches names, emails, phone numbers,
addresses, and birthdays; individual contact field filters also match
substrings. Note `--query` searches titles, text, and tags by substring. For
note field filters,
`--title` and `--text` match substrings, while `--tags` matches tags exactly,
ignoring case. Multiple field filters for either contacts or notes are combined
with AND; any one supplied note tag may match. For example,
`search-notes --title shop --text buy milk --tags food home` finds notes whose
title contains `shop`, text contains `buy milk`, and tags include `food` or
`home`. Tags are single words, stored in case-folded form. Use
`show-all-notes` or `show-all-contacts` to list all records without filters.
`update-note` requires `--text`, `--tags`, or both. Its `--tags` option
replaces all existing tags; use `delete-note-tags` to remove individual tags
or omit `--tags` to clear them all. If `--tags` is present, it requires at
least one tag.

### Interactive Help

The application includes an interactive help system:

```text
Enter a command: help
Enter a command: help --command add-contact
Enter a command: help --command add-birthday
```

### Data storage

Contacts and notes are saved in a pickle file when you quit the application:

| OS      | Location                                                      |
|---------|---------------------------------------------------------------|
| Windows | `%APPDATA%\personal-helper-bot\addressbook.pkl` |
| macOS   | `~/Library/Application Support/personal-helper-bot/addressbook.pkl` |
| Linux   | `$XDG_DATA_HOME/personal-helper-bot/addressbook.pkl` (default `~/.local/share/personal-helper-bot/addressbook.pkl`) |

On exit, the application writes to a temporary file and atomically replaces the
existing file. If saving fails, it asks whether to exit without saving. A
loadable standalone `AddressBook` object is wrapped in `PersonalHelper` when
loaded; the application saves data in the current format on exit.

The file uses Python's pickle format. Only load files from trusted sources;
unpickling untrusted data can execute arbitrary code.

### Requirements

- Python 3.10+
- Runtime dependency: `colorama` (installed automatically with the application)
- Tests require `pytest`; coverage reports additionally require `coverage`

## Architecture & Design Patterns

This project uses a modular command-based architecture where each command is a separate class. Commands are automatically discovered and registered when the app starts.

See [`ARCHITECTURE.md`](ARCHITECTURE.md) for how the app works and [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to add new commands.
