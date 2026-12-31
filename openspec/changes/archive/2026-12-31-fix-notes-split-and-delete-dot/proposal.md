# Proposal

## Why

Saving to `homelab.md` and importing it again is meant to lose nothing, but a
Notes line such as `# Backup steps` splits the entry in two. The original loses
the rest of its Notes and gets a new ID, which can break links to it. Separately,
deleting an entry leaves the app looking fully saved, so the deleted entry can
come back at the next import. Also, Notes that contain a `## Services` list or a
line such as `- **Host:** nas` can add services or a host link the entry never
had. All three were reproduced in Chromium.

## What Changes

- Importing `homelab.md` no longer treats every line starting with `# ` as a new
  entry. Inside Notes, such a line stays in the Notes unless it clearly starts
  another entry.
- Files already saved by older versions are read correctly too, without having
  to be saved again.
- Text in Notes that looks like services, storage or a field stays text. It no
  longer fills in the entry's own data.
- Deleting an entry, including the last one, turns on the unsaved-changes dot.
- Undoing a delete returns the dot to what it was. If the inventory was saved
  between the delete and the undo, the dot turns on.

What this affects:

- **Saved file (`homelab.md`)**: the format does not change, only how it is read.
- **JSON backup**: not affected.
- **Public export**: not affected.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `inventory-files`: saved Markdown now covers Notes with `# ` lines, and new
  requirements cover reading entry boundaries, field-like text in Notes, and the unsaved-changes dot.

## Impact

- `index.html`: Markdown import, save/import bookkeeping and the unsaved check.
- One new browser storage key for the entry IDs in the last save or import.
  `homelab_devices` and `homelab_last_export` keep their names and shapes.
- `README.md`: the round-trip and unsaved-changes descriptions.
- `openspec/config.yaml`: both known problems are removed.
