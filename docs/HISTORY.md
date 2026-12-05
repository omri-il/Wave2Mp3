# History

## Moved from CLAUDE.md (2026-12-05)

Removed the same day: the "✅ Upload to NotebookLM" / "❌ Skip" buttons under the old
"Session processed" message. Nothing ever answered them (`start_polling()` was never called), and
a `getUpdates` reader on the shared bot would have stolen other services' taps. The
`notebooklm/client.py` module is still here, unused.
