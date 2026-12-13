# Gmail Mitra

A small local app that sorts your Gmail inbox and drafts replies for you to review. It never sends anything itself; every draft waits for you.

## Run it

```bash
python3 server.py
```

Then open http://localhost:3920. It uses Claude Code (`claude -p`) with your own Claude sign-in and Gmail connector, so no API key is needed. Your mail data is kept in `work/`, which is never uploaded.

## Author

Debashis Dutta
