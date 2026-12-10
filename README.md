# Mi-Track

A fast, single-file daily activity tracker with a printable monthly report.

- Log daily work with multiple tasks per day, calendar view and search
- Monthly report (A4) with profile header, MIMOS Academy logo, signature block, PDF export
- Leave application form (A4) with automatic working-day count, signature and PDF export
- Import/export backups in the `m-track-backup` v1 JSON format
- No build step: open `index.html` in a browser (data is kept in browser storage), or use the hosted Claude artifact version, which syncs to your Claude account

## Backup format

```json
{ "format": "m-track-backup", "version": 1, "exportedAt": "...",
  "entries": [ { "date": "YYYY-MM-DD", "department": "", "timing": "", "category": "", "tasks": ["..."], "description": "tasks joined by newlines" } ],
  "profile": { "name": "", "shortName": "", "employeeId": "", "company": "", "division": "", "department": "", "workingTime": "", "supervisor": "" } }
```
