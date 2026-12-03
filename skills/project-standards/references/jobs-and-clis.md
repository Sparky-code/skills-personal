# CLIs, scheduled jobs and bots

## Which language

- **Python** for scraping, data processing, ML/NLP, and macOS automation (PyObjC). Template: `python-cli`.
- **TypeScript** when the tool shares code with a TS web app or library. Template: `ts-cli`.

It's a guide: pick the language whose ecosystem does the hard part.

## Command-line parsing

- Python: **Typer**.
- TypeScript: **commander**; `node:util` `parseArgs` is fine for a one-command script.

## Job rules (firm)

Every scheduled job:

1. **Is safe to re-run.** Running twice, or after a crash, must not double-post
   or double-send. Diff against stored state; use idempotency keys with APIs
   that support them.
2. **Keeps its state in SQLite** (`data/<project>.db`, git-ignored), with
   numbered migrations.
3. **Holds a run lock** (a lock file with the pid; a lock left by a dead
   process is taken over), so overlapping runs can't happen.
4. **Has `--dry-run`** (show what would happen, change nothing) and a
   **per-run cap** (`--max N`) on anything that posts, sends or deletes. The
   first run against existing data **seeds silently**: record what's there,
   act on nothing.
5. **Exits non-zero on failure**, so schedulers and wrappers see it.
6. **Records each run** (start, end, ok, detail, dry run) in the database;
   a `status` command prints recent runs.
7. **Alerts on failure** with an ntfy push (`NTFY_URL`; a one-line HTTP POST,
   self-hostable). No URL configured means no alert, not an error.
8. **Alerts when runs stop** with a dead man's switch, kept with the scheduler
   rather than in the job: after every run, failed or not, `ops/heartbeat.sh
   <name>` schedules an ntfy alert, "<name> missed its schedule",
   `NTFY_DEADMAN_AFTER` ahead (`26h` for a daily job, at most 3 days on
   ntfy.sh) under a fixed sequence id, replacing the previous run's. A failure
   alert can't catch a run that never starts (a lost schedule registration, a
   Mac asleep); this does. The Actions workflow runs it as its last step, the
   launchd plist after the job; a dry run only logs what it would schedule.
   Needs ntfy server 2.16 or later; off unless `NTFY_URL` and
   `NTFY_DEADMAN_AFTER` are set.

The `ts-cli` and `python-cli` templates implement all of this in `job.ts` / `job.py`
and `ops/` (the dead man's switch from v0.2.1); put the real work in the `run` command.

## Scheduling

| Where it runs | Scheduler |
|---|---|
| On the Mac | **launchd**. The plist lives in the repo at `ops/launchd/`; `ops/launchd/install.sh` installs it. launchd runs a missed job when the Mac wakes. |
| Always-on homelab services | Docker Compose (`restart: unless-stopped`) |
| Jobs that must run while the Mac is off, if stateless | GitHub Actions `schedule:` (nothing to persist) |
| Jobs that must run while the Mac is off, with small public state | GitHub Actions `schedule:` with the SQLite state on a `state` branch (template: `--data schedule=actions`) |
| Jobs that must run while the Mac is off, with private or large state | GitHub Actions `schedule:` with the SQLite state in Cloudflare R2 (template: `--data schedule=actions --data state_backend=r2`) |

Both state backends live in `ops/state.sh` with the same interface
(`restore <db>` before the run, `save <db>` after it). The workflow saves even
when the run fails, so work already done (posts sent) is never repeated, but
never after a failed restore.

State on a branch: each run restores the database from a SQL dump
(`state.sql`) on the `state` branch and commits the new dump after the run.
Use it only when the state is small (megabytes, not gigabytes) and may be
public: anyone who can read the repo can read the branch. Never put secrets
or personal data in it; settings go in Actions secrets and variables.

State in R2: the database is stored zstd-compressed in a private R2 bucket,
with the previous version kept as `backup/<key>` so one bad run can be rolled
back. Use it when the state is private, or too big for a branch (each branch
save adds a full dump to the repo history forever, and GitHub rejects files
over 100 MB).
- Setup: an R2 bucket and an R2 API token with Object Read & Write on it;
  secrets `R2_ENDPOINT` (`https://<account-id>.r2.cloudflarestorage.com`,
  *without* the bucket), `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, and the
  variable `R2_BUCKET`. The same values go in a git-ignored `.env` for local use.
- `save` refuses a database that fails `PRAGMA quick_check`. `restore` starts
  empty only when the object doesn't exist yet (the first run) and fails on
  any other error. Set `STATE_REQUIRE_EXISTING=1` once the state must never
  reset: an established job should fail loudly, not start over.
- Seeding from existing local data: stop the local job first, snapshot with
  `sqlite3 <db> ".backup <copy>"`, `ops/state.sh save <copy>`, then trigger
  one run by hand. From then on the bucket is the only copy that is written.
- R2's free tier (10 GB-month, 1M writes, 10M reads, free egress) covers
  typical job state many times over.
- When the state grows past a few hundred MB, partition it (for example one
  file per day plus a small file of cross-day tables) so a run moves only what
  it writes, and compact old partitions into compressed archives. Don't let
  every run download and upload all of history.

Otherwise use launchd, or hosted SQLite (Turso).

**One writer per piece of state.** Schedule a job in one place only: two
schedulers keep two states and act twice. A job may be split across places
(for example a cloud job plus a periodic local job that pushes its results)
only when each part writes its own separate files or objects, which the other
parts read but never write. A local copy pulled for inspection is read-only:
never save it back.

GitHub may start scheduled runs late, and it pauses schedules in public repos
after 60 days without activity (state commits on a branch count; R2 saves make
no commits, so a public repo with R2 state needs some other activity). Private
repos aren't paused, but their minutes count against the account's monthly
allowance (2,000 on the Free plan, shared by all private repos). Each job is
billed rounded up to the whole minute, and time spent waiting on a rate
limiter is billed like any other: to save minutes, run independent request
streams concurrently under their own limits rather than splitting work into
more jobs.

**A schedule is set up only when a run it started has appeared.** A manual
run proves the job works, not the schedule. GitHub doesn't list the schedules
it has registered, and a registration can be lost (seen after a GitHub Actions
incident) while manual runs keep working. After the first cron time,
`gh api "repos/<owner>/<repo>/actions/runs?event=schedule" --jq .total_count`
must print 1 or more; if it prints 0, `gh workflow disable` then
`gh workflow enable` the workflow, or push a change to its file. For launchd,
check the job's log or `status` after the first calendar time.

Never leave a scheduler definition only in `~/Library/LaunchAgents` or a
crontab: if it isn't in the repo, it isn't versioned.

## Configuration and logs

- Environment only. Node: `node --env-file-if-exists=.env`. Python:
  `uv run --env-file .env`. The launchd job runs the same command from the
  repo directory, so it reads the same `.env`. On Actions, the workflow's
  `env` maps secrets and variables to the same names.
- Log to stdout/stderr only. launchd routes them to
  `~/Library/Logs/<project>/`; compose to `docker logs`; Actions to the
  run log. Jobs never manage
  log files themselves.

## Calling Claude (firm)

All LLM access goes through the **Claude CLI** (`claude -p`), the
subscription CLI, never an API SDK or a direct API call. One small wrapper
module per project is the only place that calls it (`claude.py` /
`claude.ts`; templates: `--data uses_claude=true`). The wrapper:

- runs `claude -p <prompt> --model <model> --output-format text`, adding
  `--append-system-prompt <text>` for extra instructions;
- takes the binary from `CLAUDE_BIN` (default `claude` on PATH) and the model
  from `CLAUDE_MODEL`;
- has a timeout and raises a clear error on a non-zero exit or empty output;
- caches responses in the database by a hash of model + system prompt + prompt;
- is tested against a fake binary (a shell script that echoes its arguments
  and counts calls), so tests never call the real CLI and the flags are
  checked.

Check the flags against `claude --help` when changing the wrapper; a wrapper
using flags that don't exist fails only at run time, which is what the
fake-binary test is there to prevent.

Python sketch:

```python
def ask_claude(prompt, *, conn, model=None, system=None, timeout=120, binary=None, fresh=False):
    model = model or os.environ.get("CLAUDE_MODEL") or "sonnet"
    binary = binary or os.environ.get("CLAUDE_BIN") or "claude"
    key = hashlib.sha256(f"{model}\n{system or ''}\n{prompt}".encode()).hexdigest()
    if not fresh and (row := conn.execute("SELECT response FROM claude_cache WHERE key = ?", (key,)).fetchone()):
        return row[0]
    args = [binary, "-p", prompt, "--model", model, "--output-format", "text"]
    if system:
        args += ["--append-system-prompt", system]
    out = subprocess.run(args, capture_output=True, text=True, timeout=timeout, check=True).stdout.strip()
    ...  # store in claude_cache, return out
```

Deterministic code beats an LLM step when a rule can do the job: use the CLI
for judgement and language, not for parsing or arithmetic.
