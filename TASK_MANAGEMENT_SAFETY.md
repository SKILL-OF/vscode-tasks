# VS Code Task Management Safety

**For agents managing background tasks via VS Code:**

1. **Task State Recording** — Before starting: record task ID, purpose, expected duration
2. **Clean Exit** — Always terminate task, record completion time, verify process ended
3. **Restart Detection** — On startup, check: is this task still running? If yes, resume. If no, clean up.
4. **Idempotent Operations** — Same task ID running twice = same result, never duplicate work
5. **Error Recording** — If task fails, record error with timestamp for audit trail

**Enables safe autonomous task management across restarts.**
