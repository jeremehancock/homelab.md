# Design

## Context

See proposal.md for the motivation. The relevant code in `index.html`:

- `handleImport` splits the file with `/(?=^# [^#])/m`, then passes each piece to
  `markdownToDevice`, which already copes with `---` rules in Notes.
- `deviceToMarkdown` always writes Notes last, then `---` and a
  `*Created: ... | Updated: ... | ID: ...*` footer. The name is always followed by
  a blank line and `- **Type:**`.
- `hasUnsavedChanges` compares each remaining entry's `updatedAt` with
  `homelab_last_export`. A delete leaves nothing behind to compare.

## Goals / Non-Goals

**Goals:**

- Repair how existing files are read, not only files saved from now on.
- Base the dot on what the last save contained, so undo needs no special case.

**Non-Goals:**

- Saving an empty inventory. Save still says "No entries to save", because an
  empty file could not be imported again.

## Decisions

### Find entry boundaries by context, without changing the file format

A small helper replaces the split. It walks the lines and tracks whether it is
past the current entry's `## Notes` line. Outside Notes, `# ` starts an entry as
it does today. Inside Notes, it does so only if the previous non-blank line is an
entry footer, or the next non-blank line is a known field bullet. The second rule
keeps hand-written files without footers working. The helper accepts Windows line
endings.

Alternative: write `\# ` in the saved file and undo it on import. That is exact
for new files, but does not help existing ones, makes the file less pleasant to
read, and could alter old Notes that really contain `\# `.

### Take Notes off before reading fields

`markdownToDevice` cuts the text at the `## Notes` line first, and looks for fields
and tables only in the part before it. Every earlier version wrote Notes last, so
saved files read the same.

### Remember which entry IDs the last save contained

A new localStorage key, `homelab_last_export_ids`, holds the IDs written by the
last save or import. Changes are unsaved when the current IDs differ from that
list, or when an entry's `updatedAt` is newer than `homelab_last_export`. Undo
restores the same ID, so the dot settles correctly, including after a save made
between delete and undo.

`markExported` takes the IDs that were actually written and the time they were
read, so a change made while the file picker is open still counts as unsaved.

With no last save recorded, an empty inventory shows no dot, as today.

Alternative: a "something was deleted" flag. It is simpler, but gets two deletes
with one undo, and save between delete and undo, wrong.

### Fill in the ID list for existing users

On startup, if `homelab_last_export` exists but the ID list does not, store the
IDs of entries whose `createdAt` is not later than the last save. Without this,
the first delete after updating would go unnoticed.

## Risks / Trade-offs

- [Notes with a `# ` heading directly followed by an entry field bullet, or a
  pasted copy of a whole entry, still split] → Rare, and it cannot be told apart
  from a hand-written entry. The spec states the rule, and the JSON backup is
  unaffected.
- [A hand-written entry with no field bullets, placed after footerless Notes, is
  now read as part of those Notes] → Anything after an app-saved entry still
  splits, because that entry has a footer.
- [A hand-edited file with sections such as `## Services` placed after `## Notes`
  no longer has them read as services] → They stay in the Notes text, so nothing
  is lost. The app itself has always written Notes last.
- [After deleting the last entry, the dot cannot be cleared by saving] → It is
  accurate, since the file still has the entry. Undo, import, or adding an entry
  and saving clears it.
- [Deletes made before updating the app are not detected] → There is no record of
  them. The next save corrects it.
