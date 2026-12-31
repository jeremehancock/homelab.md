# Spec Delta

## MODIFIED Requirements

### Requirement: Saved Markdown keeps every entry
The app SHALL write every entry, including Private ones, to `homelab.md`, and
importing that file SHALL restore each entry's fields, tags, services, storage,
Private flags, ID, host and power links, and created and updated times. Line
breaks inside service and storage cells are the exception: they become spaces.

#### Scenario: Notes contain a horizontal rule
- **WHEN** an entry's Notes contain a line with only `---` and the inventory is
  saved and imported
- **THEN** the full Notes come back, including the text after the rule

#### Scenario: A service note contains a pipe
- **WHEN** a service note contains `a|b` and the inventory is saved and imported
- **THEN** the note is still `a|b` and the service's other columns are unchanged

#### Scenario: Notes contain a heading
- **WHEN** an entry's Notes contain the line `# Backup steps` with text before
  and after it, and the inventory is saved and imported
- **THEN** there is still one entry, with the same ID and unchanged Notes

#### Scenario: A linked entry has a heading in its Notes
- **WHEN** another entry is hosted on an entry whose Notes contain
  `# Backup steps`, and the inventory is saved and imported
- **THEN** the host link still points to that entry

## ADDED Requirements

### Requirement: Headings in Notes do not start new entries
When importing Markdown, the app SHALL keep a line starting with `# ` inside an
entry's Notes, unless the line comes right after an entry's
`*Created: ... | ID: ...*` line or is directly followed by an entry field such as
`- **Type:** server`. Blank lines in between are ignored. Outside Notes, a line
starting with `# ` SHALL start a new entry.

#### Scenario: File saved by an older version
- **WHEN** the user imports a file saved by an older version, with
  `# Backup steps` inside an entry's Notes
- **THEN** that entry is imported whole, with its original ID

#### Scenario: Hand-written entries without a Created line
- **WHEN** a file has two hand-written entries with no `*Created: ...*` lines,
  the first has Notes, and the second starts with `# nas` and `- **Type:** server`
- **THEN** two entries are imported

### Requirement: Notes are never read as other fields
When importing Markdown, the app SHALL treat everything after an entry's
`## Notes` line, up to its `*Created: ...*` line, as Notes only. Notes MUST NOT
add or change the entry's services, storage, links or other fields.

#### Scenario: Notes contain a services list
- **WHEN** an entry with no services has Notes with a `## Services` heading and
  a list under it, and the inventory is saved and imported
- **THEN** the entry still has no services and its Notes are unchanged

#### Scenario: Notes contain a field line
- **WHEN** an entry with no host has the Notes line `- **Host:** nas`, another
  entry is named `nas`, and the inventory is saved and imported
- **THEN** the entry still has no host

### Requirement: Unsaved changes are shown
The app SHALL show the unsaved-changes dot when entries have been added, edited
or deleted since the last save to `homelab.md` or import, and SHALL keep showing
it after a reload. Exporting JSON, CSV or the public page MUST NOT turn it off.

#### Scenario: Deleting an entry
- **WHEN** everything is saved and the user deletes one of several entries
- **THEN** the dot turns on and is still on after a reload

#### Scenario: Deleting the last entry
- **WHEN** a saved inventory has one entry and the user deletes it
- **THEN** the dot turns on, because the saved file still has that entry

#### Scenario: Undoing a delete
- **WHEN** everything is saved, and the user deletes an entry and chooses Undo
- **THEN** the dot turns off again

#### Scenario: Undoing one of two deletes
- **WHEN** everything is saved, and the user deletes two entries and undoes only
  the second delete
- **THEN** the dot stays on

#### Scenario: Saving between delete and undo
- **WHEN** the user deletes an entry, saves, and then chooses Undo
- **THEN** the dot turns on, because the saved file lacks the restored entry

#### Scenario: First use after updating the app
- **WHEN** the user's last save was made with an older version, and they open the
  new version and delete an entry that was in that save
- **THEN** the dot turns on
