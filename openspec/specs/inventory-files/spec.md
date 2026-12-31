# Inventory Files

## Purpose

People keep their homelab records in files they save from the app and load back
later. Saving and importing must not lose or change those records, and importing
the wrong file must not wipe them.

## Requirements

### Requirement: Saved Markdown keeps every entry
The app SHALL write every entry, including Private ones, to `homelab.md`, and
importing that file SHALL restore each entry's fields, tags, services, storage,
Private flags, ID, host and power links, and created and updated times. Line
breaks inside service and storage cells are the exception: they become spaces.

Notes containing a line that starts with `# ` are not covered by this
requirement. See the known problems in `openspec/config.yaml`.

#### Scenario: Notes contain a horizontal rule
- **WHEN** an entry's Notes contain a line with only `---` and the inventory is
  saved and imported
- **THEN** the full Notes come back, including the text after the rule

#### Scenario: A service note contains a pipe
- **WHEN** a service note contains `a|b` and the inventory is saved and imported
- **THEN** the note is still `a|b` and the service's other columns are unchanged

### Requirement: Older saved files still import
The app SHALL import `homelab.md` files whose storage tables have no Private
column, or whose storage is a single `Storage` line. It SHALL treat storage with
no Private value as not private.

#### Scenario: Storage table without a Private column
- **WHEN** a file has a storage table with only type, size and notes columns
- **THEN** each drive is imported and none is marked Private

#### Scenario: One-line storage
- **WHEN** an entry has `- **Storage:** 2TB SSD` and no storage table
- **THEN** the entry is imported with one drive named `2TB SSD`

### Requirement: JSON backup restores every entry
The app SHALL export every entry, including Private ones, to `homelab.json`, and
importing that file SHALL restore them, including IDs, links and times.

#### Scenario: Notes contain a Markdown heading
- **WHEN** an entry's Notes contain the line `# Backup steps` and the inventory is
  exported to JSON and imported
- **THEN** there is still one entry and its Notes are unchanged

### Requirement: Importing cannot wipe the inventory by accident
Importing SHALL replace the whole inventory only after the user confirms, when
entries already exist. The app SHALL reject an import with no entries in it and
leave existing data alone.

#### Scenario: Import over existing entries
- **WHEN** the user has 5 entries and picks a file with 3
- **THEN** the app says that 5 entries will be replaced with 3, and changes
  nothing unless the user confirms

#### Scenario: Wrong file chosen
- **WHEN** the user imports a file with no entries in it
- **THEN** the app says nothing was imported and the inventory is unchanged

### Requirement: Save writes to the chosen file
Where the browser can write to files directly, the first save SHALL ask where to
put the file and later saves SHALL write to that same file, including after a
reload. Other browsers SHALL download `homelab.md` instead. A failed or cancelled
save MUST NOT be recorded as saved.

#### Scenario: Saving again
- **WHEN** the user has already saved to a file and presses Ctrl+S
- **THEN** that file is updated without asking for a location, though the browser
  may ask for permission again

#### Scenario: Save is cancelled
- **WHEN** the user closes the file picker without choosing a file
- **THEN** nothing is written and any unsaved-changes dot stays on
