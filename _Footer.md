# Phonebook CLI
## Short Project Description
**Phonebook CLI** is a command-line application for managing contacts in a phonebook. It supports adding, searching, editing, deleting, and listing contacts. This CLI provides a convenient way to interact with contact data directly from the terminal, making it ideal for quick lookups or modifications.

## Usage
Phonebook CLI provides a clear set of commands for contact management:

plaintext
Копіювати код

``Usage: phonebook [-hV] [COMMAND]``

This command-line interface manages contacts in a phonebook:

*  **-h, --help**: Show this help message and exit.
*  **-V, --version**: Print version information and exit.

## Commands

* **add, -a**: Adds a new contact to the phonebook.
* **search, -s**: Searches for a contact by name.
* **edit, -e**: Edits an existing contact by name.
* **delete, -d**: Deletes a contact by name.
* **list, -ls**: Lists all contacts.

**Command Details**

1. **add**

    Adds a new contact to the phonebook.

`    Usage: phonebook add [-h] -n=<name> -e[=<emails> [<emails>]]... -p[=<phones> [<phones>]]...`

   * **-n, --name**: Contact name.
   * **-e, --email**: Email addresses (multiple addresses are supported).
   * **-p, --phone**: Phone numbers (multiple numbers are supported).
   * **Example**: phonebook add -n "John Snow" -p 123456789 22233333 -e 123@qq.ua 234@qq.ua

2. **search**

    Searches for a contact by name.

    `Usage: phonebook search [-h] [<name>]`

*  `[<name>]`: Name to search for.
*  **Example**: phonebook -s John

3. **edit**

Allows editing an existing contact by name.
Note: Consider if a separate command is required or if add could overwrite existing entries.

4. **delete**

Deletes a contact by name.

`Usage: phonebook delete [-h] -n=<name>`

* **-n, --name**: Name to delete.
* **Example**: phonebook -d "John Snow"

5. **list**

Displays all contacts.

`Usage: phonebook list [-h]`

1. **Example**: phonebook -ls

## Tech Stack
* **Programming Language**: [Language used, Java]
* **Frameworks**: [Any frameworks used, e.g., Spring Boot if Java]
* **Dependencies**: [Libraries or packages required for the CLI, e.g.]
* **Database**: [e.g., SQLite, if any]
* **Build Tools**: [e.g., Maven, etc.]

## Authors
* **Primary Author**: [Your Name or Team Name]
* **Contributors**: [List any contributors]