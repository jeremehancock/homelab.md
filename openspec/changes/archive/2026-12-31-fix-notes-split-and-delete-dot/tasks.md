# Tasks

Use made-up entries or `homelab-demo.md` in a separate browser profile. Never use
the real inventory files in the repo folder.

## 1. Notes stay in one entry

- [x] 1.1 Add the entry-splitting helper from design.md to `index.html` and use it in `handleImport`. Verify that an entry with `# Backup steps` in its Notes, and another entry hosted on it, survive save and import with the same count, IDs, Notes and host link
- [x] 1.2 Verify older input still imports: a file saved by the version before this change with `# ` in Notes, a storage table without a Private column, a one-line Storage field, hand-written entries without footers, Windows line endings, and all 16 entries of `homelab-demo.md`
- [x] 1.3 Cut Notes off before reading fields in `markdownToDevice`. Verify that Notes containing a `## Services` list, a `## Storage` table, and `- **Host:** nas` come back unchanged and add no services, storage or host
- [x] 1.4 Update the README's round-trip text to mention headings in Notes, and verify it matches the spec

## 2. Deletes count as unsaved

- [x] 2.1 Record the saved entry IDs in `markExported`, passing in the entries that were written or imported, and compare them in `hasUnsavedChanges`. Verify the dot after deleting one entry, deleting the last entry, and reloading after each
- [x] 2.2 Fill in the ID list on startup when only `homelab_last_export` exists. Verify by removing the new key, reloading, and deleting an entry: the dot turns on
- [x] 2.3 Verify undo: delete then undo (dot off), two deletes with one undo (dot on), and delete, save, undo (dot on)
- [x] 2.4 Verify adding and editing still turn the dot on, saving turns it off, cancelling the file picker leaves it on, and JSON, CSV and public exports leave it alone
- [x] 2.5 Update the README's unsaved-changes text to mention deletes, and verify it matches the spec

## 3. Final checks

- [x] 3.1 Save `homelab.md` and `homelab.json` from the same test inventory, import each, and verify the entries match the original
- [x] 3.2 Check import, delete, undo and the dot at desktop and phone widths, and verify an exported `homelab.html` still opens and shows its entries with no console errors
- [x] 3.3 Remove both known problems from `openspec/config.yaml`, and verify `openspec validate fix-notes-split-and-delete-dot --strict` passes

## Workflow follow-up

- Archive the change after review, which updates the main `inventory-files` spec.
