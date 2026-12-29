# docdiff

Compare two Word files in ONLYOFFICE. The old one opens on the left. The new one opens on the right with every difference marked, and stays fully editable.

```
docdiff plan-v15.docx plan-v16.docx
```

- Your edits are marked as you type.
- Each save also writes a clean `plan-v17.docx`, without marks.
- The two originals are never changed.
- Everything stays on your computer. The editor runs without network access.

Needs Linux, Python 3 with `lxml`, and ONLYOFFICE Desktop Editors. `zenity` adds a file picker when no files are given.

Only text differences are marked, not changes to formatting, pictures, headers, or footers.
