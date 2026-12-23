# Submission inbox

Approved contributors: put each PR submission in its own directory named after your **approved GitHub username**:

```
submissions/<your-github-username>/<YYYY-MM-DD>-<slug>.json
```

- Use [`templates/submission.example.json`](../templates/submission.example.json) as the template.
- **Evidence is required:** every report needs 1–20 evidence items; files with missing evidence are rejected atomically.
- 1–25 submissions per file, ≤ 256 KiB; file name `[a-z0-9][a-z0-9._-]{0,80}.json`.
- Merging only allows import. Imported reports start pending (`unreviewed`) and are **not public or exported until a moderator verifies the evidence and confirms them**.
- Only files exactly two levels below `submissions/` are imported. This README and other files are ignored.
- Files are immutable after merge; open a new PR/new file for more submissions.
- Only approved contributor GitHub usernames are accepted; the administrator reviews and merges PRs.
- No source code, no secrets, no removal requests here. Appeals: https://spamlist.my/appeal · Contact: master@freedns.my

Full rules: [CONTRIBUTING.md](../CONTRIBUTING.md) and [README.md](../README.md).
