# Security review log

A record of the reviews done on this fork before running it. Each entry names
the exact commit reviewed. **After pulling upstream changes, review the diff
from the last reviewed commit** (`git diff <commit>..HEAD`) before running
`server.py` again, and add a new entry below.

---

## Review 1: 2026-12-11

| | |
|---|---|
| Date | 2026-12-11 |
| Reviewer | Claude Code (Anthropic AI coding assistant), at the request of the repo owner |
| Commit reviewed | `2737128455d5df56b32a89e61844574ae0184dc5` ("Remind to switch off Full Disk Access after a run") |
| Scope | All 44 tracked files at that commit (4 commits of history) |
| Method | Static review only (reading code and pattern searches). The code was **not run**. |
| Verdict | **No malware or suspicious code found.** The code does what the README describes. |

### What was checked

**`server.py`**
- It binds only `127.0.0.1`. There is no `--host` option.
- Every request, including static files, needs the random token minted at start.
  - The token is compared in constant time.
  - It moves into an `HttpOnly; SameSite=Lax` cookie.
- The `Host` header must be `127.0.0.1:<port>` or `localhost:<port>`, which blocks DNS rebinding.
- Its Content-Security-Policy is `default-src 'self'; connect-src 'self'; script-src 'self'`, so the page cannot load from or send to other origins.
- The redirect after token entry cannot be turned into an off-site redirect (`//host`).
- Static file serving is confined to `public/`, which blocks path traversal.
- It makes no outbound network calls and never runs `subprocess`, `os.system`, `eval`, `exec`, `pickle`, `marshal` or `ctypes`.
- `socket` is imported but unused.
- Routes are auto-loaded from `api/*.py`. **This means any new file in `api/` runs on start**, so check new files there when pulling updates.

**`api/` (data access)**
- Every SQLite connection, including attached databases, is opened with `file:...?mode=ro` (read-only).
- No code writes files, deletes, renames, changes permissions, or runs SQL that writes (`INSERT`/`UPDATE`/`DELETE`/`DROP`).
- Only these files are opened directly:
  - the ontology JSON files;
  - a system dictionary word list, used by redaction;
  - Photos preview JPEGs. The asset id must match a strict UUID regex, so this route cannot read arbitrary paths.
- `getpass`/`pwd` are used only to find the local username so the redaction switch can hide it.
- `base64`/`sha256` are used to demonstrate how Apple derives identifiers. They are not obfuscation.
- Environment variables read: `KG_GRAPH`, `KG_ONTOLOGY`, `KG_SOURCES`, `KG_BIOME` (store paths only).

**`public/` (browser code)**
- `fetch` is used only for same-origin `/api/...` URLs.
- Images (`new Image`) load only from local `/api/faces/thumb`.
- The only external URLs are plain clickable links to `github.com/8rank/iKnow/issues` and `8rank.ai` (`noopener noreferrer`). Nothing is requested automatically.
- DOM text is set with `textContent`, not `innerHTML`, so values from the stores cannot inject script.
- `localStorage` holds only the redaction on/off flag.
- `index.html` loads only local CSS/JS.
- `logo.svg` contains no script, event handlers or links.
- `docs/landing.png` is a plain PNG.

**`MANUAL_FOR_YOUR_AGENT.md`**
- It contains no prompt injection and no download, upload or privilege commands (`curl`, `sudo`, `launchctl`, `tccutil`, etc.).
- Its only URL is the local API.
- It tells AI agents to get the owner's explicit consent before reading any data.

**Repository-wide checks**
- No invisible or bidirectional Unicode characters (format/private-use code points) in any text file.
- No suspiciously long or minified lines. The longest line is 405 characters, in prose.
- No git hooks.
- No dependency manifests. The app uses only the Python standard library, so there is no supply chain to audit.

### What was not checked

- **No dynamic testing.** The server was not run, and its behaviour on a real Mac with real stores was not observed.
- **Not a line-by-line read of every file.**
  - `server.py` and the security-relevant parts of `api/db.py`, `api/faces.py`, `api/redact.py` and `public/js/app.js` were read in full.
  - The remaining `api/*.py` and `public/js/**` files (mostly SQL queries and chart rendering) were checked with targeted searches for network, execution, write and obfuscation patterns, not read end to end.
- **Not checked for correctness or privacy guarantees of the redaction feature.** It was not verified that `redact=1` hides everything it claims to.
- **Python and the macOS system libraries were not audited.** They are trusted as installed.
- **The upstream repository (`8rank/iKnow`) was not compared.** Only this fork's history was reviewed.
- **Commit authors were not verified.** Commits are by "Dario Pasquini" / `pasquini-dario` using iCloud private-relay addresses and are not signed.

### Risks to be aware of (not malware, but worth knowing)

- **The app reads highly sensitive data:** Messages (`chat.db`), Contacts, Calendar, Photos with face data, and macOS's personal knowledge graph.
- **Running it live requires Full Disk Access** for the terminal app it is started from. That grant covers *everything* run from that terminal, so turn it off after use.
- **Using `MANUAL_FOR_YOUR_AGENT.md` with a cloud AI model sends that data to the model provider.** The browser UI alone sends nothing off the machine.

### How to re-review after pulling updates

```sh
git fetch upstream
git diff 2737128455d5df56b32a89e61844574ae0184dc5..upstream/main --stat
git diff 2737128455d5df56b32a89e61844574ae0184dc5..upstream/main
```

Pay particular attention to:
- new or changed files in `api/`, which are auto-imported on start;
- any new imports of `socket`, `urllib`, `http.client` or `subprocess`;
- changes to the CSP or the `127.0.0.1` bind in `server.py`;
- `mode=ro` being removed;
- external URLs in `public/`;
- any new dependency files (`requirements.txt`, `package.json`).
