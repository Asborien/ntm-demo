# Brief: Obsidian-backed Memory System for Claude Code

**Audience:** A Claude Code (or equivalent) CLI agent running on the user's
local machine with full filesystem access and access to the user's `dotfiles`
repo. Read this end-to-end before acting; many later sections constrain
earlier ones.

**Author context:** This brief was produced by a sandboxed Claude session
that could not see `~/dev`, `~/dnd`, or the user's real `~/.claude/`. Treat
all paths under `~/dev/...`, `~/dnd/...`, and the dotfiles repo as
authoritative targets you must discover and adapt to.

---

## 0. Discovery (do this first, do not skip)

Before writing anything, establish ground truth and **report it back to the
user** in a short pre-flight summary. Stop and ask if any item is missing or
ambiguous.

Run and record:

```bash
# 0.1 Filesystem layout
echo "$HOME"; uname -a
ls -la ~/dev 2>/dev/null || echo "MISSING: ~/dev"
ls -la ~/dnd 2>/dev/null || echo "MISSING: ~/dnd"
ls -la ~/.claude 2>/dev/null || echo "MISSING: ~/.claude"

# 0.2 Enumerate gm-vault projects (the six DnD repos)
for d in ~/dnd/*/; do
  [ -d "$d/.git" ] && {
    echo "=== $d ==="
    git -C "$d" remote -v | head -1
    git -C "$d" log -1 --format='%h %s (%cr)'
    [ -f "$d/README.md" ] && head -20 "$d/README.md"
    [ -f "$d/CLAUDE.md" ] && echo "[has CLAUDE.md]"
  }
done

# 0.3 Locate the dotfiles repo
ls -la ~/dotfiles ~/.dotfiles 2>/dev/null
# also check: git config --global include.path; chezmoi source-path; stow targets

# 0.4 Inventory existing Claude config
find ~/.claude -maxdepth 3 -type f \( -name '*.md' -o -name '*.json' -o -name '*.sh' \) | sort
cat ~/.claude/settings.json 2>/dev/null
ls ~/.claude/skills/ 2>/dev/null
ls ~/.claude/hooks/ 2>/dev/null

# 0.5 Confirm tools available
command -v rg fd jq python3 sqlite3 git node uv pipx
python3 -c "import sys; print(sys.version)"
```

Then report:

- Confirmed paths for: `VAULT_ROOT` (default: `~/dev/obsidian-vault`),
  `DOTFILES` (e.g. `~/dotfiles`), `DND_ROOT` (default: `~/dnd`).
- Whether the dotfiles repo manages `~/.claude/` already, and **how**
  (chezmoi / stow / bare-repo / plain symlinks). This determines how you
  install the artifacts in §6.
- The six gm-vault repo names and their git remotes. If there are not
  exactly six, surface that — the user explicitly said six.

**Do not proceed past §0 until the user confirms the discovered layout.**

---

## 1. Architecture overview

Two layers, kept separate on purpose:

1. **The vault** at `$VAULT_ROOT` — a plain Obsidian vault (a folder of
   markdown). This is the user's authentic notes plus a curated body of
   project knowledge. Git-tracked. Synced across machines via git.
2. **The Claude wiring** in `$DOTFILES/.claude/` — skills, hooks, settings
   fragments, an installer. This is what teaches Claude *how* and *when* to
   read the vault, capture from it, and update it.

Why separate: the vault is portable across tools (Obsidian, Logseq, plain
grep, future agents). The wiring is Claude-specific and may churn.

### How Claude discovers the vault (the answer to "how does Claude know to read it?")

Three discovery channels, in order of strength:

1. **`~/.claude/CLAUDE.md`** — global memory, loaded at every session start.
   Contains an `@import` line pointing at the vault's index, and a short
   policy describing when to consult / when to update the vault.
2. **A user-level skill** `obsidian-vault` — registered under
   `~/.claude/skills/obsidian-vault/SKILL.md`. Its description triggers
   Claude to invoke it whenever the user asks anything that smells like
   "remember", "what did we decide", "lessons", "related projects",
   "context for X". The skill teaches Claude the vault's MECE layout and
   the search/update commands.
3. **An MCP server** (`basic-memory`, see §5) — exposes the vault as a
   queryable knowledge graph. Claude calls `mcp__basic-memory__search_notes`
   etc. without re-reading every file.

The CLAUDE.md import is the load-bearing part: it's always in context, so
Claude *knows* the vault exists and where it is. Everything else is how it
queries efficiently.

---

## 2. Vault layout (`$VAULT_ROOT`)

MECE folders. Each top-level area is mutually exclusive; together they're
collectively exhaustive of what we want Claude to remember.

```
$VAULT_ROOT/
├── .obsidian/                       # Obsidian app config (git-tracked, see §2.4)
├── .gitignore
├── .gitattributes
├── README.md                        # Human onboarding
├── CLAUDE.md                        # Vault-local instructions (read by Claude when CWD is here)
├── INDEX.md                         # Top-level map; the entry point Claude reads first
├── 00-meta/                         # How the vault works; conventions; templates
│   ├── conventions.md
│   ├── tagging.md
│   └── templates/
│       ├── decision.md
│       ├── pattern.md
│       ├── mistake.md
│       ├── session.md
│       └── project.md
├── 10-areas/                        # Top-level partitions of life/work
│   ├── work/
│   │   ├── INDEX.md
│   │   ├── CLAUDE.md                # Subtree-scoped policy
│   │   └── ...
│   ├── personal/
│   │   ├── INDEX.md
│   │   └── CLAUDE.md
│   └── interests/
│       ├── INDEX.md
│       └── CLAUDE.md
├── 20-projects/                     # One folder per project (work or personal)
│   └── gm-vault/                    # The demo ecosystem (§7)
│       ├── INDEX.md
│       ├── ECOSYSTEM.md             # The shared cross-project map
│       ├── glossary.md
│       ├── decisions/
│       ├── patterns/
│       ├── interfaces/              # Shared APIs/contracts between the six repos
│       └── projects/
│           ├── <repo-1>.md          # one note per repo, populated in §7
│           └── ...
├── 30-patterns/                     # Cross-cutting patterns (language, infra, UX)
├── 40-decisions/                    # ADR-style records, cross-project
├── 50-mistakes/                     # Postmortems / "do not repeat"
├── 60-context/                      # Long-lived domain knowledge, glossaries
├── 70-sessions/                     # Auto-captured session digests (hook output)
│   └── YYYY/MM/                     # Sharded by month
├── 80-people/                       # Stakeholders, with notes (private)
├── 90-inbox/                        # Triage zone for raw/unfiled notes
└── _index/                          # Generated artifacts (see §5)
    ├── manifest.json                # File → tags, headings, mtime
    ├── graph.json                   # Backlinks/forward-links graph
    ├── embeddings.sqlite            # sqlite-vec embeddings (gitignored)
    └── INDEX.md.lock                # Lock for concurrent hook writes
```

### 2.1 Naming and tags

- Filenames: kebab-case, prefixed with date for time-bound notes
  (`2026-05-03-decision-foo.md`), no date for evergreen.
- Tags: lowercase, slash-namespaced. Required tag classes:
  - `area/{work,personal,interests}` — every note has exactly one.
  - `project/{slug}` — zero or more.
  - `kind/{decision,pattern,mistake,context,session,person,inbox}` — exactly one.
  - `status/{draft,active,archived}` — exactly one.
- Frontmatter on every note (template-enforced):

```yaml
---
id: 20260503-1430-decision-vault-layout
created: 2026-05-03T14:30:00Z
updated: 2026-05-03T14:30:00Z
area: work          # or personal / interests
project: [gm-vault] # list, may be empty
kind: decision      # decision|pattern|mistake|context|session|person|inbox
status: active
tags: [obsidian, memory]
related: ["[[20-projects/gm-vault/INDEX]]"]
---
```

### 2.2 The LLM-wiki rule (anti-rot)

When Claude captures from a session, it **does not append to a log**. It
**updates 10–15 related pages** so knowledge compounds. The session note in
`70-sessions/` is a digest with backlinks, not the primary store. This rule
must be repeated verbatim in §3 CLAUDE.md and §4 skill.

### 2.3 Subtree CLAUDE.md scoping

Each `10-areas/<area>/CLAUDE.md` says, in essence: "When the user is working
in `area/<this>`, prefer notes tagged `area/<this>`. Do not surface notes
from other areas unless explicitly asked." This is the work/personal
firewall the user requested.

### 2.4 Obsidian app config

Commit `.obsidian/app.json`, `core-plugins.json`, `community-plugins.json`,
`hotkeys.json`, `graph.json`. Gitignore `workspace*.json`, `cache/`,
`plugins/*/data.json` (per-machine state).

---

## 3. Vault files to create (literal contents)

Create these now under `$VAULT_ROOT/`. Use heredocs or your file-write tool.

### 3.1 `.gitignore`

```
.obsidian/workspace*.json
.obsidian/cache/
.obsidian/plugins/*/data.json
_index/embeddings.sqlite
_index/embeddings.sqlite-*
_index/INDEX.md.lock
.trash/
.DS_Store
```

### 3.2 `.gitattributes`

```
*.md text eol=lf
*.json text eol=lf
_index/manifest.json merge=union
_index/graph.json    merge=union
```

### 3.3 `README.md`

Brief human-facing description: what the vault is, how to open it in
Obsidian, how it's wired to Claude (point to §0 of this brief, plus the
installer). Include a one-paragraph "how knowledge gets in" explaining the
LLM-wiki rule.

### 3.4 `CLAUDE.md` (vault-local)

```markdown
# Vault policy (read when CWD is the vault)

You are operating inside the user's Obsidian-backed memory vault.

## Reading
- Start with `INDEX.md`. Then narrow to the `area/` and `project/` subtrees
  implied by the user's question.
- Prefer the MCP `basic-memory` tools (search_notes, read_note,
  build_context) over reading raw files for queries spanning >3 notes.
- Never load `70-sessions/**` unless the user explicitly asks for session
  history; treat it as append-only ballast.

## Writing (LLM-wiki rule)
- Do NOT append session logs to evergreen notes.
- When new knowledge arrives, update 10–15 related pages with small,
  surgical edits; create new notes only when no existing page is a good
  home.
- Every note must satisfy `00-meta/conventions.md` (frontmatter, tags,
  filename).

## Boundaries
- `area: work` notes must not link out to `area: personal` notes unless
  the user explicitly bridges them.
- Treat `80-people/` as sensitive; never surface contents in outputs
  unless the user is asking about that person.

## Index discipline
- After any vault edit, run `bash $VAULT_ROOT/_index/reindex.sh --changed`.
  The SessionEnd hook will also run a full reindex; per-edit incremental
  is for in-session correctness.
```

### 3.5 `INDEX.md`

Top-level map. Required sections:

- **Areas** — links to each `10-areas/<area>/INDEX.md`.
- **Projects** — links to each `20-projects/<slug>/INDEX.md`, grouped by
  area.
- **Active focus** — `dataview`-style list (or static, regenerated by
  hook) of notes with `status: active` updated in last 14 days.
- **How to query me** — 5-line cheatsheet for Claude pointing at the
  basic-memory MCP tools.

### 3.6 Templates (`00-meta/templates/*.md`)

Use Obsidian Templater syntax. Each template enforces frontmatter and a
minimal section structure (Context / Decision / Consequences for
decisions; Symptom / Cause / Fix / Recurrence for mistakes; etc.).

---

## 4. The Claude skill

Create `$DOTFILES/.claude/skills/obsidian-vault/SKILL.md`:

```markdown
---
name: obsidian-vault
description: Use when the user asks about prior decisions, patterns, mistakes, project context, "what did we decide", "lessons", "related work", "remember", or refers to any project also documented in the vault. Also use proactively at the START of work on any project that has a corresponding `20-projects/<slug>/INDEX.md` to load that project's context.
---

# Obsidian vault skill

The user's memory vault lives at `~/dev/obsidian-vault` (override:
`$OBSIDIAN_VAULT`). Layout is documented in `00-meta/conventions.md` and
`INDEX.md` of the vault.

## Discovery flow
1. Resolve `VAULT="${OBSIDIAN_VAULT:-$HOME/dev/obsidian-vault}"`. If
   missing, tell the user and stop.
2. Use the `basic-memory` MCP server (`mcp__basic-memory__*`) for queries.
   Fall back to `rg`/`fd` against `$VAULT` only if MCP is unavailable.
3. For project context: read `$VAULT/20-projects/<slug>/INDEX.md` and any
   note frontmatter-tagged `project/<slug>`.

## Update flow (LLM-wiki)
- Identify 10–15 candidate pages via `mcp__basic-memory__search_notes` +
  backlink expansion (`build_context`).
- Make small, surgical edits. Each edit updates `updated:` frontmatter.
- New note? Use the appropriate template from `00-meta/templates/` and
  place it in the correct MECE folder. Tag completely.
- After edits, run `bash $VAULT/_index/reindex.sh --changed`.

## Boundaries
- Honor area firewall (work/personal/interests). If the active project's
  area differs from a candidate note's area, do not surface unless the
  user explicitly asks.
- Sensitive folders: `80-people/`, anything tagged `confidential`.

## Performance
- Never read more than 5 raw notes per query without first using MCP
  search to rank.
- For "load project context" calls, prefer the project's `INDEX.md` +
  `_index/manifest.json` slice; do not glob the whole project folder.
```

Also place a thin pointer skill in any subtree where you want Claude to
auto-load context (e.g. `$DOTFILES/.claude/skills/gm-vault/SKILL.md`)
that simply delegates to `obsidian-vault` with a project hint.

---

## 5. Indexing & retrieval (the OSS Graphify equivalent)

Goal: avoid re-reading the whole vault every turn. Three layers, all OSS.

### 5.1 `basic-memory` MCP server (primary)

- Repo: `basicmachines-co/basic-memory` (search GitHub; verify before
  install). Markdown-native, exposes `search_notes`, `read_note`,
  `build_context`, `write_note` over MCP.
- Install: `uv tool install basic-memory` (or `pipx install basic-memory`).
- Configure project: `basic-memory project add vault $VAULT_ROOT` and
  `basic-memory project default vault`.
- Register in Claude: add to `$DOTFILES/.claude/settings.json` under
  `mcpServers`:

```json
{
  "mcpServers": {
    "basic-memory": {
      "command": "basic-memory",
      "args": ["mcp"]
    }
  }
}
```

If `basic-memory` is unavailable or you object to it, the fallback is
`mcp-obsidian` (requires Obsidian Local REST API plugin) — same shape,
different transport. Pick one; do not install both.

### 5.2 Local manifest + graph (deterministic, zero-dep)

A small Python script `$VAULT_ROOT/_index/reindex.py` walks the vault and
emits:

- `_index/manifest.json` — `{path, title, frontmatter, headings[], tags[],
  links_out[], mtime, sha1}` per note.
- `_index/graph.json` — adjacency list of `[[wikilinks]]` and tag co-membership.

Used by Claude as a cheap "what notes mention X / link to Y" lookup
without invoking MCP. The skill in §4 teaches Claude to grep these JSONs
first when the question is structural.

```python
# $VAULT_ROOT/_index/reindex.py — sketch
import json, hashlib, re, sys, os, pathlib, time
ROOT = pathlib.Path(os.environ.get("OBSIDIAN_VAULT", pathlib.Path.home()/"dev/obsidian-vault"))
WIKILINK = re.compile(r"\[\[([^\]|#]+)")
TAG = re.compile(r"(?:^|\s)#([\w\-/]+)")
FM = re.compile(r"^---\n(.*?)\n---\n", re.S)

def parse(p):
    text = p.read_text(encoding="utf-8", errors="ignore")
    fm = {}
    m = FM.match(text)
    if m:
        try:
            import yaml
            fm = yaml.safe_load(m.group(1)) or {}
        except Exception:
            fm = {}
    return {
        "path": str(p.relative_to(ROOT)),
        "title": fm.get("id") or p.stem,
        "frontmatter": fm,
        "tags": sorted(set((fm.get("tags") or []) + TAG.findall(text))),
        "links_out": sorted(set(WIKILINK.findall(text))),
        "mtime": int(p.stat().st_mtime),
        "sha1": hashlib.sha1(text.encode()).hexdigest(),
    }

def main(changed_only=False):
    notes = []
    for p in ROOT.rglob("*.md"):
        if any(part.startswith(".") or part == "_index" for part in p.parts):
            continue
        notes.append(parse(p))
    (ROOT/"_index"/"manifest.json").write_text(json.dumps(notes, indent=2))
    graph = {}
    by_title = {n["title"]: n["path"] for n in notes}
    for n in notes:
        graph[n["path"]] = [by_title[t] for t in n["links_out"] if t in by_title]
    (ROOT/"_index"/"graph.json").write_text(json.dumps(graph, indent=2))

if __name__ == "__main__":
    main("--changed" in sys.argv)
```

Wrap in `_index/reindex.sh` for the hook to call (handles the lockfile,
runs in <1s on a small vault).

### 5.3 Embeddings (optional, semantic recall)

Only enable if the vault grows past ~500 notes. Stack:

- `sentence-transformers` (`all-MiniLM-L6-v2`, 22MB) for embeddings.
- `sqlite-vec` for vector storage (`_index/embeddings.sqlite`, gitignored).
- Updated incrementally by the same reindex script (only re-embed notes
  whose `sha1` changed).
- Exposed to Claude as a tiny CLI: `vault-search "query"` returning top-K
  paths + scores. The skill (§4) lists this as the semantic-fallback
  command.

Document it as wired but disabled by default; `OBSIDIAN_EMBED=1` opt-in.

---

## 6. Wiring into the dotfiles repo

Discovered in §0: `$DOTFILES`. Adapt the install step to the dotfiles
manager (chezmoi/stow/bare-repo). Below assumes plain symlinks; translate
as needed.

### 6.1 Layout to add to `$DOTFILES`

```
$DOTFILES/
├── .claude/
│   ├── CLAUDE.md                    # global memory (see §6.2)
│   ├── settings.json                # merge: add mcpServers + hooks (§6.3)
│   ├── skills/
│   │   ├── obsidian-vault/SKILL.md  # from §4
│   │   └── gm-vault/SKILL.md        # thin pointer (§7)
│   └── hooks/
│       ├── session-end-vault.sh     # §6.4
│       ├── user-prompt-vault-hint.sh# §6.5
│       └── pre-compact-vault.sh     # §6.6
└── install/
    └── obsidian-memory.sh           # idempotent installer (§6.7)
```

### 6.2 Global `~/.claude/CLAUDE.md` additions

Append (do not replace existing content):

```markdown
## Obsidian memory vault

The user maintains an Obsidian-backed memory vault at
`~/dev/obsidian-vault` (override: `$OBSIDIAN_VAULT`). Treat it as
authoritative for prior decisions, patterns, mistakes, and project context.

@import ~/dev/obsidian-vault/INDEX.md

Policy:
- Consult the `obsidian-vault` skill for any question that smells like
  recall, decisions, lessons, or "what did we do for X".
- Honor the area firewall (work/personal/interests).
- Capture is automatic via SessionEnd hook; do not manually log unless
  asked.

The user's environment is documented in
`~/dev/obsidian-vault/00-meta/setup.md` — read it when context about the
machine, dotfiles, or installed tools is relevant.
```

### 6.3 `settings.json` merge

Add `mcpServers.basic-memory` (§5.1) and the hooks block:

```json
{
  "hooks": {
    "SessionEnd":       [{ "type": "command", "command": "~/.claude/hooks/session-end-vault.sh" }],
    "UserPromptSubmit": [{ "type": "command", "command": "~/.claude/hooks/user-prompt-vault-hint.sh" }],
    "PreCompact":       [{ "type": "command", "command": "~/.claude/hooks/pre-compact-vault.sh" }]
  }
}
```

If the existing settings.json already defines hooks for these events, do
**not** clobber — append to the array. The installer (§6.7) must use `jq`
to merge, not overwrite.

### 6.4 `session-end-vault.sh`

Fires when a Claude session ends. Job: capture a digest, update
related-page candidates, run reindex.

```bash
#!/usr/bin/env bash
set -euo pipefail
VAULT="${OBSIDIAN_VAULT:-$HOME/dev/obsidian-vault}"
[ -d "$VAULT" ] || exit 0

# Read the JSON event from stdin (Claude Code passes session metadata)
EVENT="$(cat)"
SESSION_ID="$(echo "$EVENT" | jq -r '.session_id // empty')"
TRANSCRIPT="$(echo "$EVENT" | jq -r '.transcript_path // empty')"
CWD="$(echo "$EVENT" | jq -r '.cwd // empty')"
[ -n "$TRANSCRIPT" ] || exit 0

NOW="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
MONTH_DIR="$VAULT/70-sessions/$(date -u +%Y/%m)"
mkdir -p "$MONTH_DIR"
DIGEST="$MONTH_DIR/$(date -u +%Y-%m-%d-%H%M%S)-${SESSION_ID:0:8}.md"

# Spawn a one-shot Claude pass to distill the transcript.
# The distiller writes a digest AND proposes wiki-page edits as a patch.
claude -p --output-format stream-json \
  --append-system-prompt "$(cat <<'PROMPT'
You are the SessionEnd distiller for the user's Obsidian vault.
Input: a transcript path. Output: (1) a session digest in markdown with
required frontmatter (kind: session, area inferred from CWD), (2) a list
of suggested edits to existing notes (path + diff hunks) following the
LLM-wiki rule. Apply edits ONLY to notes that already exist; never
create new evergreen notes from a session — surface candidates instead.
PROMPT
)" <<EOF
Vault: $VAULT
Transcript: $TRANSCRIPT
CWD: $CWD
Digest target: $DIGEST
EOF

bash "$VAULT/_index/reindex.sh" --changed || true

# Stage but do not auto-commit; let the user review.
git -C "$VAULT" add -A 2>/dev/null || true
```

Notes: (a) Use `claude -p` headless mode; the user is not waiting. (b) The
distiller is constrained to *propose* wiki edits, not apply them
unilaterally — anti-rot guard. (c) No auto-commit; the user reviews on
next vault visit. (d) Add a 30s timeout on the `claude -p` call so a
stuck distiller can't block shell exit.

### 6.5 `user-prompt-vault-hint.sh`

On every prompt, inject a tiny hint into Claude's context **only if** the
prompt mentions a known project slug. Cheap, narrows the area firewall.

```bash
#!/usr/bin/env bash
set -euo pipefail
VAULT="${OBSIDIAN_VAULT:-$HOME/dev/obsidian-vault}"
[ -f "$VAULT/_index/manifest.json" ] || exit 0
EVENT="$(cat)"
PROMPT="$(echo "$EVENT" | jq -r '.prompt // empty')"
SLUGS="$(jq -r '.[].frontmatter.project[]?' "$VAULT/_index/manifest.json" 2>/dev/null | sort -u)"
HITS=""
for s in $SLUGS; do
  echo "$PROMPT" | grep -qiw "$s" && HITS="$HITS $s"
done
[ -z "$HITS" ] && exit 0
cat <<EOF
{"hookSpecificOutput":{"additionalContext":"Vault project context available for:$HITS. Consider the obsidian-vault skill before answering."}}
EOF
```

### 6.6 `pre-compact-vault.sh`

Right before context compaction, force-flush important state to the
vault so it survives compression.

```bash
#!/usr/bin/env bash
set -euo pipefail
VAULT="${OBSIDIAN_VAULT:-$HOME/dev/obsidian-vault}"
[ -d "$VAULT" ] || exit 0
echo '{"hookSpecificOutput":{"additionalContext":"PreCompact: if any decisions, patterns, or mistakes from this session are not yet in the vault, write them now via the obsidian-vault skill before compaction."}}'
```

### 6.7 Installer `install/obsidian-memory.sh`

Idempotent. Run on each machine after cloning the dotfiles.

```bash
#!/usr/bin/env bash
set -euo pipefail
DOTFILES="${DOTFILES:-$HOME/dotfiles}"
VAULT="${OBSIDIAN_VAULT:-$HOME/dev/obsidian-vault}"

# 1. Ensure vault exists (clone if remote known, else init)
if [ ! -d "$VAULT/.git" ]; then
  if [ -n "${OBSIDIAN_VAULT_REMOTE:-}" ]; then
    git clone "$OBSIDIAN_VAULT_REMOTE" "$VAULT"
  else
    echo "Vault not present and OBSIDIAN_VAULT_REMOTE unset; aborting." >&2
    exit 1
  fi
fi

# 2. Symlink skills and hooks
mkdir -p "$HOME/.claude/skills" "$HOME/.claude/hooks"
ln -snf "$DOTFILES/.claude/skills/obsidian-vault" "$HOME/.claude/skills/obsidian-vault"
ln -snf "$DOTFILES/.claude/skills/gm-vault"       "$HOME/.claude/skills/gm-vault"
for h in session-end-vault.sh user-prompt-vault-hint.sh pre-compact-vault.sh; do
  install -m 0755 "$DOTFILES/.claude/hooks/$h" "$HOME/.claude/hooks/$h"
done

# 3. Merge settings.json (do NOT overwrite)
SETTINGS="$HOME/.claude/settings.json"
[ -f "$SETTINGS" ] || echo '{}' > "$SETTINGS"
TMP="$(mktemp)"
jq -s '.[0] * .[1]' "$SETTINGS" "$DOTFILES/.claude/settings.fragment.json" > "$TMP"
mv "$TMP" "$SETTINGS"

# 4. Append CLAUDE.md block if not already present (idempotent marker)
GLOBAL="$HOME/.claude/CLAUDE.md"
touch "$GLOBAL"
grep -q "<!-- obsidian-memory:v1 -->" "$GLOBAL" || cat "$DOTFILES/.claude/claude.md.fragment" >> "$GLOBAL"

# 5. Install basic-memory MCP if missing
command -v basic-memory >/dev/null || uv tool install basic-memory || pipx install basic-memory
basic-memory project add vault "$VAULT" 2>/dev/null || true
basic-memory project default vault

# 6. Initial reindex
bash "$VAULT/_index/reindex.sh" || true

echo "Obsidian memory system installed. Open the vault: obsidian://open?vault=$(basename "$VAULT")"
```

Idempotency markers: HTML comment `<!-- obsidian-memory:v1 -->` in
appended files; `ln -snf` for symlinks; `jq -s '.[0] * .[1]'` for JSON
merge; `2>/dev/null || true` on commands that fail noisily on re-run.

---

## 7. The gm-vault example (the demonstration)

Goal: document the six DnD repos under `~/dnd/` so they can share
contextual understanding via the vault.

### 7.1 Enumerate (you already did this in §0.2)

For each of the six repos `~/dnd/<repo>/`, capture:

- Remote URL, default branch, last commit date.
- README first 30 lines.
- Existing `CLAUDE.md` if any.
- Top-level directory layout (`fd -d 2 . | head -40`).
- Languages/frameworks (look for `package.json`, `pyproject.toml`,
  `Cargo.toml`, `go.mod`, etc.).
- Cross-references: `rg -l '<other-repo-name>' .` against each sibling.

### 7.2 Create `20-projects/gm-vault/` notes

For each repo, create `20-projects/gm-vault/projects/<repo-slug>.md` from
the `project.md` template, populated with:

- Frontmatter: `area: personal` (or whichever the user assigns), `project:
  [gm-vault, <repo-slug>]`, `kind: context`, `status: active`.
- Sections: Purpose, Surface area (entry points), Key abstractions, Public
  contracts (for the ECOSYSTEM map), Open questions, Known mistakes
  (link to `50-mistakes/`), Related decisions (link to `40-decisions/`).
- Backlinks to `gm-vault/ECOSYSTEM.md`.

### 7.3 The shared map: `ECOSYSTEM.md`

This is the load-bearing file for cross-project context. It contains:

- A **dependency / data-flow diagram** in Mermaid showing how the six
  repos relate (which calls which, which shares schema with which).
- A **glossary table** of domain terms (in `glossary.md`, transcluded).
- A **shared-contracts** section listing every interface (REST routes,
  CLI surfaces, file formats, DB schemas) consumed by more than one repo,
  with links to the canonical definition.
- A **decision log pointer** listing the cross-cutting decisions in
  `40-decisions/` tagged `project/gm-vault`.

When Claude is invoked in any one of the six repos, the `gm-vault` skill
(§4 pointer) loads `ECOSYSTEM.md` + that repo's project note + glossary.
That is the "shared contextual understanding" the user wanted.

### 7.4 Per-repo `CLAUDE.md` in each `~/dnd/<repo>/`

Add (or merge into existing) a `CLAUDE.md` in each of the six repos:

```markdown
# Project memory pointer

This project is part of the gm-vault ecosystem. Before answering
substantive questions, load the shared context:

@import ~/dev/obsidian-vault/20-projects/gm-vault/ECOSYSTEM.md
@import ~/dev/obsidian-vault/20-projects/gm-vault/projects/<this-slug>.md

When a change touches a shared contract listed in ECOSYSTEM.md, propose
a corresponding update to the vault note before/with the code change.
```

This is how the six projects share understanding without duplicating
docs: each repo points at the same vault-side ecosystem map.

---

## 8. Document the user's setup back into the vault

Create `00-meta/setup.md` and populate from §0 discovery:

- `Machines` table (hostname, OS, role: work/personal, last-seen).
- `Dotfiles` — repo URL, manager (chezmoi/stow/bare), what it manages.
- `Claude config` — settings.json keys in use, installed skills list,
  installed hooks list, MCP servers configured.
- `Vault sync` — remote URL, branch, sync cadence (manual/cron/git-hook).
- `Tooling` — versions of git, python, node, uv, ripgrep, etc.

Frontmatter: `area: meta`, `kind: context`, `status: active`. The global
CLAUDE.md (§6.2) instructs Claude to read this when environment context
matters.

Update cadence: a `monthly-review` checklist in `00-meta/conventions.md`
prompts the user to refresh `setup.md` and prune `90-inbox/`.

---

## 9. Cross-machine sync

- Vault is its own git repo, remote of user's choosing (recommend a
  private repo). Branch `main`. Conventional commits.
- `git pull --rebase --autostash` on shell init (zsh hook) so the vault
  is current before any Claude session. Add to dotfiles' shell config:

```bash
# ~/.config/zsh/30-vault-sync.zsh
if [ -d "$HOME/dev/obsidian-vault/.git" ]; then
  ( cd "$HOME/dev/obsidian-vault" && git pull --rebase --autostash --quiet ) &!
fi
```

- Push policy: SessionEnd hook **stages** but does not push. A separate
  `vault-push` alias (or daily cron) pushes after a quick sanity check
  (`git diff --stat`, no merge conflicts, manifest builds clean).
- Conflicts: `_index/manifest.json` and `_index/graph.json` use
  `merge=union` (set in §3.2). For real conflicts in notes, the user
  resolves in Obsidian.
- Embeddings DB is gitignored; rebuilt on each machine on first reindex.

Edge case: same-second writes from two machines on the same note. The
LLM-wiki rule's "small surgical edits" minimizes this; when it happens,
the notes are short enough to merge by hand. Do not invest in CRDTs.

---

## 10. Performance & optimization checklist

Already taken in this design — verify each is in your output:

- [ ] Indexes (`manifest.json`, `graph.json`) so Claude grep-greps a
      JSON, not the whole vault.
- [ ] MCP `basic-memory` for semantic queries; never re-read on rank.
- [ ] Embeddings tier gated on vault size (~500 notes) and opt-in via
      env var; sqlite-vec, not a server.
- [ ] Skill description tuned to trigger on recall-shaped prompts only,
      so it doesn't fire on every turn.
- [ ] CLAUDE.md @import points at `INDEX.md` (small) not the whole
      vault; deeper navigation is on demand via skill.
- [ ] Subtree CLAUDE.md files in `10-areas/<area>/` enforce the area
      firewall before Claude widens its search.
- [ ] Session digests sharded by `YYYY/MM/`; never globbed wholesale.
- [ ] `_index/INDEX.md.lock` protects concurrent hook writes.
- [ ] `.gitattributes` `merge=union` on generated indexes to avoid
      cross-machine merge thrash.
- [ ] Embeddings rebuild is incremental (sha1-keyed), not full.
- [ ] SessionEnd distiller has a 30s timeout; never blocks shell exit.
- [ ] Installer is idempotent (markers, `ln -snf`, `jq` merge).
- [ ] `vault pull` runs detached at shell init so it never blocks the
      prompt.

---

## 11. Verification

After installation, this must all hold. Report each result.

```bash
# 11.1 Vault present and indexed
test -d "$HOME/dev/obsidian-vault/.git"
test -s "$HOME/dev/obsidian-vault/_index/manifest.json"
jq 'length' "$HOME/dev/obsidian-vault/_index/manifest.json"

# 11.2 Skill registered
test -f "$HOME/.claude/skills/obsidian-vault/SKILL.md"

# 11.3 Hooks installed and executable
ls -l ~/.claude/hooks/{session-end-vault,user-prompt-vault-hint,pre-compact-vault}.sh

# 11.4 MCP server resolves
basic-memory project list | grep -q vault

# 11.5 CLAUDE.md import resolves
grep -q "obsidian-memory:v1" ~/.claude/CLAUDE.md
test -f "$HOME/dev/obsidian-vault/INDEX.md"

# 11.6 gm-vault ecosystem populated
test -f "$HOME/dev/obsidian-vault/20-projects/gm-vault/ECOSYSTEM.md"
ls "$HOME/dev/obsidian-vault/20-projects/gm-vault/projects/" | wc -l   # expect 6

# 11.7 Live test: ask Claude
#   "What do we know about <gm-vault repo name>?"
#   Expected: skill fires, basic-memory search runs, project note loaded.
```

Then end-to-end: open Claude Code in one of `~/dnd/<repo>/`, ask
something cross-cutting (e.g. "which other gm-vault projects depend on
the encounter format?"). Verify Claude consults the vault rather than
re-grepping all six repos.

---

## 12. What I (the sandboxed author) could not decide for you

- The exact area assignments for each gm-vault repo (work vs personal
  vs interests). Default to `personal` unless the user says otherwise.
- Whether the vault repo should be a sibling under `~/dev/` or nested
  inside the dotfiles repo. Recommend sibling: the vault has a
  different sync cadence than dotfiles and should not be coupled.
- Whether to use `basic-memory` vs `mcp-obsidian`. Recommend
  `basic-memory` (no Obsidian-running dependency for headless
  SessionEnd hook).
- Whether the user's employer permits work notes in a personal git
  remote. Surface this question before committing any work content.

---

## 13. Order of operations (executive summary)

1. §0 Discovery → confirm with user.
2. §2–3 Create vault skeleton, commit initial.
3. §5.2 Drop in `_index/reindex.py` + `.sh`, run once.
4. §6 Add Claude wiring to dotfiles repo, run installer on this machine.
5. §5.1 Install basic-memory, register vault.
6. §7 Populate gm-vault ecosystem from `~/dnd/*`.
7. §8 Write `00-meta/setup.md` from discovery output.
8. §9 Configure shell-init pull; document push policy.
9. §11 Verification.
10. §10 Optimization checklist — confirm each box.
11. Live test in a real `~/dnd/<repo>/` session.
12. Push vault and dotfiles. Install on the user's other machines.
