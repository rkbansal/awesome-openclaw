# OpenClaw + Claude Code Agent Swarm: Zero-Waste Setup Guide

> **Every command in this guide was tested on a live Ubuntu VPS (March 19, 2026).** This is the distilled, mistake-free version after 8+ hours of debugging. Follow it exactly and you'll have Telegram → autonomous coding → GitHub PRs in under 1 hour.

---

## Architecture

```
You (Telegram) → OpenClaw (orchestrator) → spawn-agent.sh → Claude Code (in tmux/worktree) → commit → push → PR on GitHub
```

**Two tiers:**
- **OpenClaw:** Your AI assistant on Telegram. Holds business context. Spawns agents.
- **Claude Code agents:** Each gets an isolated git branch + tmux session. Writes code, tests, commits, pushes, opens PRs.

---

## ⚠️ Critical Mistakes to Avoid

Read this BEFORE starting. Each one cost us 30–60 minutes.

### Mistake #1: Mixing up the two auth systems

| Tool | Auth Method | How to Get |
|------|------------|------------|
| **OpenClaw** | Anthropic **API Key** | console.anthropic.com → API Keys (`sk-ant-api03-...`) |
| **Claude Code CLI** | Claude Pro **OAuth** | `claude /login` → browser auth (NO API key needed) |

**Rule:** Never set `ANTHROPIC_API_KEY` in your shell environment. OpenClaw reads its key from `~/.openclaw/openclaw.json`. Claude Code uses OAuth from `~/.claude/.credentials.json`. If both see the API key, Claude Code gets confused and fails.

### Mistake #2: Config keys in the wrong place

```
❌ WRONG: openclaw config set session.groupPolicy '"disabled"' --json
❌ WRONG: openclaw config set tools.exec.approval true --json

✅ RIGHT: openclaw config set channels.telegram.groupPolicy '"disabled"' --json
✅ RIGHT: tools.exec.security in openclaw.json (not via CLI)
```

`dmPolicy` and `groupPolicy` live under `channels.telegram`, NOT under `session`.
There is no `tools.exec.approval` key. Use `tools.exec.security`.

### Mistake #3: Running Claude Code as root

`--dangerously-skip-permissions` is blocked when running as root. You MUST create a non-root `agent` user. This is non-negotiable for autonomous agents.

### Mistake #4: Forgetting worktree git metadata permissions

Git worktrees store metadata in the PARENT repo's `.git/worktrees/` directory. Even if you `chown` the worktree folder, the agent user can't commit because `.git/worktrees/<name>/` is still owned by root.

**Must chown BOTH:**
```bash
chown -R agent:agent "$WORKTREE_DIR"
chown -R agent:agent "$REPO_ROOT/.git/worktrees/"
```

### Mistake #5: Stale ANTHROPIC_API_KEY in tmux

If you ever set `ANTHROPIC_API_KEY` in a shell, the tmux server caches it. Every new tmux session inherits it. Claude Code then tries to use the API key instead of OAuth and fails with "Invalid API key."

**Fix:** Kill the entire tmux server and restart, or `unset ANTHROPIC_API_KEY` inside every tmux command.

### Mistake #6: Using `claude -p` and expecting file edits

`-p` (print mode) is TEXT-ONLY output. Claude answers your question but does NOT edit files, run commands, or use any tools.

**What you need:**
- Root user: `claude --permission-mode acceptEdits -p "..."` (edits files, no bash)
- Non-root user: `claude --dangerously-skip-permissions -p "..."` (full autonomy ✅)

### Mistake #7: OAuth tokens expire

Claude Pro OAuth tokens expire after ~24 hours. If agents stop working the next day, re-authenticate:
```bash
su - agent -c 'claude /login'
```

### Mistake #8: `/root` not traversable by agent user

Default `/root` permissions are `700` (owner only). The `agent` user can't `cd` into `/root/...` paths.

```bash
chmod 755 /root
```

---

## Phase 1: System Setup (5 minutes)

```bash
# Update + install essentials
sudo apt update && sudo apt upgrade -y
sudo apt install -y tmux git curl wget jq

# Install GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh -y

# Auth GitHub CLI (follow prompts — choose SSH + web browser)
gh auth login

# Global git config
git config --global --add safe.directory '*'
git config --global user.name "Agent Swarm"
git config --global user.email "agent@swarm.local"

# Make /root traversable for agent user later
chmod 755 /root

# Add GitHub to known hosts (prevents SSH verification prompts)
ssh-keyscan github.com >> ~/.ssh/known_hosts 2>/dev/null
```

---

## Phase 2: Install OpenClaw (10 minutes)

### 2.1 Install + Onboard

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard
```

Onboarding choices:
1. **AI Provider** → **Anthropic** → paste your `sk-ant-...` API key
2. **Chat Platform** → **Telegram**
3. **UI** → **TUI**

### 2.2 Create Telegram Bot

1. Telegram → @BotFather → `/newbot` → copy API token
2. Configure:

```bash
openclaw config set channels.telegram.botToken '"YOUR_BOT_TOKEN"' --json
openclaw config set channels.telegram.enabled true --json
```

### 2.3 Security (correct key paths!)

```bash
# Gateway — localhost only
openclaw config set gateway.bind '"loopback"' --json

# Telegram — pairing required, no groups
openclaw config set channels.telegram.dmPolicy '"pairing"' --json
openclaw config set channels.telegram.groupPolicy '"disabled"' --json
```

### 2.4 Tools config

Edit `~/.openclaw/openclaw.json` directly and add/merge:

```json5
{
  tools: {
    profile: "full",
    exec: {
      security: "full",
      backgroundMs: 10000,
      timeoutSec: 1800
    },
    elevated: {
      enabled: true,
      allowFrom: {
        telegram: ["YOUR_TELEGRAM_USER_ID"]
      }
    }
  }
}
```

### 2.5 Install ACP Plugin

```bash
openclaw plugins install @openclaw/acpx
openclaw config set plugins.entries.acpx.enabled true --json
openclaw config set plugins.allow '["acpx"]' --json
openclaw config set plugins.entries.acpx.config.permissionMode '"approve-all"' --json
```

Add ACP config to `~/.openclaw/openclaw.json`:

```json5
{
  acp: {
    enabled: true,
    dispatch: { enabled: true },
    backend: "acpx",
    defaultAgent: "claude",
    allowedAgents: ["claude", "codex"],
    maxConcurrentSessions: 5,
    runtime: { ttlMinutes: 120 }
  }
}
```

### 2.6 Start Gateway + Pair Telegram

```bash
openclaw gateway install
openclaw gateway start
openclaw gateway status
# Should show: Runtime: running, RPC probe: ok
```

Message your bot on Telegram. Approve pairing:
```bash
openclaw pairing approve telegram <CODE>
```

Test from Telegram:
```
/acp doctor
```
Should return `healthy: yes`.

---

## Phase 3: Install Claude Code CLI (5 minutes)

### 3.1 Install

```bash
npm install -g @anthropic-ai/claude-code
```

### 3.2 Authenticate via OAuth (NOT API key)

> ⚠️ **CRITICAL: Do NOT set ANTHROPIC_API_KEY anywhere in your environment.**

```bash
# Make sure no API key is set
unset ANTHROPIC_API_KEY
sed -i '/ANTHROPIC_API_KEY/d' ~/.bashrc
sed -i '/ANTHROPIC_API_KEY/d' ~/.profile

# Login with OAuth
claude /login
# Follow the URL, authenticate in browser

# Test
claude -p "Say hello"
# Should respond without errors
```

---

## Phase 4: Create Non-Root Agent User (5 minutes)

> This is REQUIRED. `--dangerously-skip-permissions` does not work as root.

```bash
# Create user
useradd -m -s /bin/bash agent

# Copy Claude OAuth credentials
cp -r /root/.claude /home/agent/.claude
chown -R agent:agent /home/agent/.claude

# Restore config if needed
su - agent -c 'ls ~/.claude/backups/' 
# If there's a backup file, copy it:
su - agent -c 'cp ~/.claude/backups/.claude.json.backup.* ~/.claude.json 2>/dev/null'

# Git config for agent
su - agent -c 'git config --global user.name "Agent Swarm"'
su - agent -c 'git config --global user.email "agent@swarm.local"'
su - agent -c 'git config --global --add safe.directory "*"'

# GitHub CLI auth for agent (choose SSH + web browser)
su - agent -c 'mkdir -p ~/.ssh && ssh-keyscan github.com >> ~/.ssh/known_hosts 2>/dev/null'
su - agent -c 'gh auth login'

# Test full autonomy
mkdir -p /tmp/agent-test && cd /tmp/agent-test && git init && echo "test" > readme.md && git add -A && git commit -m "init"
chown -R agent:agent /tmp/agent-test

su - agent -c 'cd /tmp/agent-test && claude --dangerously-skip-permissions -p "Create hello.txt with hello world, then git add and commit"'

# Verify — should show a new commit
git -C /tmp/agent-test log --oneline
# Clean up
rm -rf /tmp/agent-test
```

If you see the commit, agent user is working. ✅

---

## Phase 5: Create Test Repo on GitHub (5 minutes)

```bash
mkdir -p ~/test-swarm-repo && cd ~/test-swarm-repo
git init && git checkout -b main

cat > package.json << 'EOF'
{
  "name": "test-swarm",
  "version": "1.0.0",
  "scripts": { "test": "node src/test.js", "lint": "echo lint ok" }
}
EOF

mkdir -p src

cat > src/index.js << 'EOF'
const http = require('http');
const server = http.createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ status: 'ok', message: 'Agent Swarm Test Server' }));
});
const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log(`Server running on port ${PORT}`));
module.exports = server;
EOF

cat > src/test.js << 'EOF'
const assert = require('assert');
assert.strictEqual(1 + 1, 2);
console.log('✓ All tests passed');
EOF

cat > CLAUDE.md << 'EOF'
# Test Swarm Repo
Simple Node.js HTTP server for testing agent swarm.
## Rules
- Run `npm test` before committing
- Use conventional commits (feat:, fix:, chore:)
- Open PR via `gh pr create --fill --base main`
EOF

echo "node_modules/" > .gitignore
git add -A && git commit -m "chore: initial project setup"

# Push to GitHub
gh repo create test-swarm-repo --private --source=. --push

# Clone for agent user
su - agent -c 'gh repo clone YOUR_GITHUB_USERNAME/test-swarm-repo ~/test-swarm-repo'
```

> Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username.

---

## Phase 6: Install Swarm Scripts (10 minutes)

### 6.1 Create directories

```bash
mkdir -p ~/.clawdbot
echo "[]" > ~/.clawdbot/active-tasks.json
```

### 6.2 spawn-agent.sh

```bash
cat > ~/.clawdbot/spawn-agent.sh << 'SPAWN'
#!/bin/bash
# ============================================================================
# spawn-agent.sh — Spawn a coding agent in isolated worktree + tmux
# Usage: spawn-agent.sh <task-id> <branch> <agent> "<prompt>"
# Example: spawn-agent.sh feat-auth feat/auth claude "Add OAuth2 login"
# ============================================================================
set -e

TASK_ID="${1:?Usage: spawn-agent.sh <task-id> <branch> <agent> <prompt>}"
BRANCH="${2:?Missing branch name}"
AGENT="${3:-claude}"
PROMPT="${4:?Missing prompt}"

CLAWDBOT_DIR="$HOME/.clawdbot"
TASKS_FILE="$CLAWDBOT_DIR/active-tasks.json"
REPO_ROOT="${SWARM_REPO:-$HOME/test-swarm-repo}"
WORKTREE_BASE="${REPO_ROOT}-worktrees"
WORKTREE_DIR="${WORKTREE_BASE}/${TASK_ID}"
TMUX_SESSION="${AGENT}-${TASK_ID}"
AGENT_USER="agent"

echo "============================================"
echo "  Spawning Agent"
echo "  Task:      $TASK_ID"
echo "  Branch:    $BRANCH"
echo "  Agent:     $AGENT"
echo "  Worktree:  $WORKTREE_DIR"
echo "  tmux:      $TMUX_SESSION"
echo "============================================"

# Preflight
for cmd in tmux jq git; do
  command -v $cmd &>/dev/null || { echo "[ERROR] $cmd not installed"; exit 1; }
done
[ -d "$REPO_ROOT/.git" ] || { echo "[ERROR] $REPO_ROOT is not a git repo"; exit 1; }
jq -e --arg id "$TASK_ID" '.[] | select(.id == $id)' "$TASKS_FILE" > /dev/null 2>&1 && \
  { echo "[ERROR] Task $TASK_ID already exists"; exit 1; }
tmux has-session -t "$TMUX_SESSION" 2>/dev/null && \
  { echo "[ERROR] tmux session $TMUX_SESSION exists"; exit 1; }

# Ensure tmux server is running
tmux list-sessions &>/dev/null || tmux new-session -d -s background "sleep 99999"

# Step 1: Create isolated worktree
echo "[1/4] Creating worktree..."
mkdir -p "$WORKTREE_BASE"
cd "$REPO_ROOT"
git worktree add "$WORKTREE_DIR" -b "$BRANCH" main 2>/dev/null || \
git worktree add "$WORKTREE_DIR" "$BRANCH" 2>/dev/null || \
  { echo "[ERROR] Failed to create worktree. Try: git branch -D $BRANCH"; exit 1; }
echo "  [✓] Worktree created"

# Step 2: Install dependencies
echo "[2/4] Installing dependencies..."
cd "$WORKTREE_DIR"
if [ -f "pnpm-lock.yaml" ]; then
  pnpm install --frozen-lockfile --silent 2>/dev/null && echo "  [✓] pnpm install" || echo "  [!] pnpm failed"
elif [ -f "package-lock.json" ]; then
  npm ci --silent 2>/dev/null && echo "  [✓] npm ci" || echo "  [!] npm ci failed"
elif [ -f "package.json" ]; then
  npm install --silent 2>/dev/null && echo "  [✓] npm install" || echo "  [!] npm install failed"
else
  echo "  [!] No package.json, skipping"
fi

# Step 3: Fix ownership (BOTH worktree AND git metadata!)
echo "  Fixing ownership..."
chown -R ${AGENT_USER}:${AGENT_USER} "$WORKTREE_DIR"
chown -R ${AGENT_USER}:${AGENT_USER} "$REPO_ROOT/.git/worktrees/" 2>/dev/null
chmod -R 755 "$WORKTREE_DIR"
chmod -R 755 "$REPO_ROOT/.git/worktrees/" 2>/dev/null

# Step 4: Spawn agent in tmux
echo "[3/4] Spawning $AGENT in tmux session '$TMUX_SESSION'..."

FULL_PROMPT="$PROMPT. After completing: 1) Run tests if available 2) git add all changes 3) Commit with a conventional commit message 4) git push origin $BRANCH 5) gh pr create --fill --base main"

if [ "$AGENT" = "claude" ]; then
  tmux new-session -d -s "$TMUX_SESSION" -c "$WORKTREE_DIR" \
    "su - ${AGENT_USER} -c 'cd $WORKTREE_DIR && claude --dangerously-skip-permissions -p \"${FULL_PROMPT}\"'"
elif [ "$AGENT" = "codex" ]; then
  tmux new-session -d -s "$TMUX_SESSION" -c "$WORKTREE_DIR" \
    "su - ${AGENT_USER} -c 'cd $WORKTREE_DIR && codex --model gpt-5.3-codex -c model_reasoning_effort=high --dangerously-bypass-approvals-and-sandbox \"${FULL_PROMPT}\"'"
else
  echo "[ERROR] Unknown agent: $AGENT (use 'claude' or 'codex')"
  git worktree remove "$WORKTREE_DIR" --force 2>/dev/null
  exit 1
fi
echo "  [✓] Agent spawned"

# Step 5: Register task
echo "[4/4] Registering task..."
TIMESTAMP=$(date +%s)000
jq --arg id "$TASK_ID" \
   --arg tmux "$TMUX_SESSION" \
   --arg agent "$AGENT" \
   --arg desc "$(echo "$PROMPT" | head -c 200)" \
   --arg repo "$(basename "$REPO_ROOT")" \
   --arg wt "$TASK_ID" \
   --arg branch "$BRANCH" \
   --arg wtdir "$WORKTREE_DIR" \
   --argjson ts "$TIMESTAMP" \
   '. += [{
     id: $id, tmuxSession: $tmux, agent: $agent, description: $desc,
     repo: $repo, worktree: $wt, worktreeDir: $wtdir, branch: $branch,
     startedAt: $ts, status: "running", retries: 0, maxRetries: 3,
     notifyOnComplete: true
   }]' "$TASKS_FILE" > /tmp/tasks-update.json && mv /tmp/tasks-update.json "$TASKS_FILE"

echo "  [✓] Task registered"
echo ""
echo "  Watch:  tmux attach -t $TMUX_SESSION"
echo "  Status: ~/.clawdbot/task-status.sh"
SPAWN
chmod +x ~/.clawdbot/spawn-agent.sh
```

### 6.3 check-agents.sh (cron monitor)

```bash
cat > ~/.clawdbot/check-agents.sh << 'CHECK'
#!/bin/bash
# Runs every 10 minutes via cron. Checks agent health + notifies via Telegram.
CLAWDBOT_DIR="$HOME/.clawdbot"
TASKS_FILE="$CLAWDBOT_DIR/active-tasks.json"
LOG_FILE="$CLAWDBOT_DIR/monitor.log"

[ ! -f "$TASKS_FILE" ] || [ "$(cat "$TASKS_FILE")" = "[]" ] && exit 0

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"; }
notify() { log "NOTIFY: $1"; openclaw send "$1" 2>/dev/null; }

log "--- Monitor check ---"

jq -r '.[] | select(.status == "running") | @base64' "$TASKS_FILE" | while read -r row; do
  _jq() { echo "$row" | base64 --decode | jq -r "$1"; }
  TASK_ID=$(_jq '.id'); TMUX_SESSION=$(_jq '.tmuxSession')
  BRANCH=$(_jq '.branch'); AGENT=$(_jq '.agent'); RETRIES=$(_jq '.retries')

  if tmux has-session -t "$TMUX_SESSION" 2>/dev/null; then
    log "$TASK_ID: still working"; continue
  fi

  log "$TASK_ID: tmux dead"
  PR_URL=$(gh pr list --head "$BRANCH" --json url -q '.[0].url' 2>/dev/null)

  if [ -n "$PR_URL" ]; then
    CI_STATE=$(gh pr checks "$PR_URL" --json state --jq '.[].state' 2>/dev/null | sort -u)
    if echo "$CI_STATE" | grep -qi "SUCCESS"; then
      TIMESTAMP=$(date +%s)000
      jq --arg id "$TASK_ID" --argjson ts "$TIMESTAMP" --arg pr "$PR_URL" \
         '(.[] | select(.id == $id)) |= . + {status:"done", completedAt:$ts, pr:$pr}' \
         "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
      notify "✅ PR ready: $PR_URL (Task: $TASK_ID)"
    elif echo "$CI_STATE" | grep -qi "FAILURE"; then
      if [ "$RETRIES" -lt 3 ]; then
        jq --arg id "$TASK_ID" '(.[] | select(.id == $id)).retries += 1 | (.[] | select(.id == $id)).status = "retry-needed"' \
           "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
        notify "🔄 CI failed: $TASK_ID (retry $((RETRIES+1))/3)"
      else
        jq --arg id "$TASK_ID" '(.[] | select(.id == $id)).status = "failed"' \
           "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
        notify "❌ $TASK_ID failed after 3 retries. PR: $PR_URL"
      fi
    fi
  else
    WORKTREE_DIR=$(_jq '.worktreeDir')
    HAS_CHANGES=$(git -C "$WORKTREE_DIR" diff main --stat 2>/dev/null)
    if [ -n "$HAS_CHANGES" ]; then
      jq --arg id "$TASK_ID" '(.[] | select(.id == $id)).status = "code-written-no-pr"' \
         "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
      notify "⚠️ $TASK_ID: Code written but no PR. Check manually."
    else
      if [ "$RETRIES" -lt 3 ]; then
        jq --arg id "$TASK_ID" '(.[] | select(.id == $id)).retries += 1 | (.[] | select(.id == $id)).status = "retry-needed"' \
           "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
        notify "🔄 Agent died: $TASK_ID (retry $((RETRIES+1))/3)"
      else
        jq --arg id "$TASK_ID" '(.[] | select(.id == $id)).status = "failed"' \
           "$TASKS_FILE" > /tmp/t.json && mv /tmp/t.json "$TASKS_FILE"
        notify "❌ $TASK_ID failed — no code, no PR."
      fi
    fi
  fi
done
log "Summary: $(jq '[.[]|select(.status=="running")]|length' "$TASKS_FILE") running, $(jq '[.[]|select(.status=="done")]|length' "$TASKS_FILE") done"
CHECK
chmod +x ~/.clawdbot/check-agents.sh
```

### 6.4 cleanup.sh

```bash
cat > ~/.clawdbot/cleanup.sh << 'CLEANUP'
#!/bin/bash
# Daily cleanup of completed tasks and orphaned worktrees
TASKS_FILE="$HOME/.clawdbot/active-tasks.json"

jq -r '.[] | select(.status == "done" or .status == "failed") | .worktreeDir' "$TASKS_FILE" | while read -r wtdir; do
  [ -n "$wtdir" ] && [ -d "$wtdir" ] && { git -C "$wtdir" worktree remove "$wtdir" --force 2>/dev/null || rm -rf "$wtdir"; }
done

CUTOFF=$(( $(date +%s) - 86400 ))000
jq --argjson c "$CUTOFF" '[.[]|select((.status!="done" and .status!="failed") or ((.completedAt//.startedAt//0) > $c))]' \
  "$TASKS_FILE" > /tmp/c.json && mv /tmp/c.json "$TASKS_FILE"

REGISTERED=$(jq -r '.[].tmuxSession' "$TASKS_FILE" 2>/dev/null)
tmux list-sessions -F '#{session_name}' 2>/dev/null | while read -r s; do
  [[ "$s" == claude-* || "$s" == codex-* ]] && ! echo "$REGISTERED" | grep -q "^${s}$" && tmux kill-session -t "$s" 2>/dev/null
done
git worktree prune 2>/dev/null
CLEANUP
chmod +x ~/.clawdbot/cleanup.sh
```

### 6.5 reset-swarm.sh

```bash
cat > ~/.clawdbot/reset-swarm.sh << 'RESET'
#!/bin/bash
# Full reset: kill sessions, remove worktrees, clear registry
# Usage: reset-swarm.sh [--close-prs]
REPO_ROOT="${SWARM_REPO:-$HOME/test-swarm-repo}"
WORKTREE_BASE="${REPO_ROOT}-worktrees"
TASKS_FILE="$HOME/.clawdbot/active-tasks.json"
GITHUB_REPO="${SWARM_GITHUB_REPO:-rkbansal-cmd/test-swarm-repo}"

echo "Resetting swarm..."

# Kill agent tmux sessions
tmux list-sessions -F '#{session_name}' 2>/dev/null | grep -E '^(claude|codex)-' | while read -r s; do
  tmux kill-session -t "$s" 2>/dev/null
done

# Remove worktrees
[ -d "$WORKTREE_BASE" ] && rm -rf "$WORKTREE_BASE"/*
git -C "$REPO_ROOT" worktree prune 2>/dev/null

# Delete feature branches
git -C "$REPO_ROOT" branch | grep -v '^\* main$' | grep -v '^  main$' | while read -r b; do
  git -C "$REPO_ROOT" branch -D "$(echo "$b" | xargs)" 2>/dev/null
done

# Close PRs if requested
if [ "$1" = "--close-prs" ]; then
  gh pr list --repo "$GITHUB_REPO" --json number -q '.[].number' 2>/dev/null | while read -r pr; do
    gh pr close "$pr" --repo "$GITHUB_REPO" 2>/dev/null
  done
fi

# Clear registry
echo "[]" > "$TASKS_FILE"
echo "Reset complete!"
RESET
chmod +x ~/.clawdbot/reset-swarm.sh
```

### 6.6 task-status.sh

```bash
cat > ~/.clawdbot/task-status.sh << 'STATUS'
#!/bin/bash
TASKS_FILE="$HOME/.clawdbot/active-tasks.json"
echo ""
echo "  Agent Swarm — Status"
echo "  ====================="
[ ! -f "$TASKS_FILE" ] || [ "$(jq 'length' "$TASKS_FILE")" = "0" ] && { echo "  No tasks."; exit 0; }
R=$(jq '[.[]|select(.status=="running")]|length' "$TASKS_FILE")
D=$(jq '[.[]|select(.status=="done")]|length' "$TASKS_FILE")
F=$(jq '[.[]|select(.status=="failed")]|length' "$TASKS_FILE")
echo "  Running: $R | Done: $D | Failed: $F"
echo "  -------------------------------------------"
jq -r '.[] | "  [\(.status)] \(.id) (\(.agent)) — \(.description|.[0:60])..."' "$TASKS_FILE"
echo ""
tmux list-sessions -F '#{session_name}' 2>/dev/null | grep -E '^(claude|codex)-' | while read -r s; do echo "  tmux: $s"; done
STATUS
chmod +x ~/.clawdbot/task-status.sh
```

### 6.7 Set up cron

```bash
(crontab -l 2>/dev/null; echo ""; echo "# Agent Swarm Monitor"; echo "*/10 * * * * $HOME/.clawdbot/check-agents.sh >> $HOME/.clawdbot/cron.log 2>&1"; echo "0 3 * * * $HOME/.clawdbot/cleanup.sh >> $HOME/.clawdbot/cron.log 2>&1") | crontab -
```

---

## Phase 7: Test End-to-End (5 minutes)

```bash
# Ensure tmux server exists
tmux new-session -d -s background "sleep 99999" 2>/dev/null

# Spawn agent
~/.clawdbot/spawn-agent.sh test-hello feat/hello claude \
  "Add a /hello endpoint to src/index.js that returns {greeting: hello world}. Add a test. Then git add all, commit, push origin feat/hello, and gh pr create --fill --base main."

# Wait for agent to finish
sleep 90

# Check results
gh pr list --repo YOUR_GITHUB_USERNAME/test-swarm-repo
```

If a PR appears — you're done. ✅

---

## Phase 8: Enable Telegram → Spawn (2 minutes)

From Telegram, set elevated mode:
```
/elevated full
```

Then spawn agents from Telegram:
```
Run: ~/.clawdbot/spawn-agent.sh test-status feat/status claude "Add a /status endpoint that returns {status: ok, uptime: process.uptime()}. Add a test. Then git add, commit, push, and create PR."
```

PR should appear on GitHub in ~90 seconds.

---

## Daily Usage

### From Telegram (phone):
```
Run: ~/.clawdbot/spawn-agent.sh <task-id> <branch> claude "<what you want built>"
```

### Check status:
```
Run: ~/.clawdbot/task-status.sh
```

### Check PRs:
```
Run: gh pr list --repo YOUR_USERNAME/YOUR_REPO
```

### Reset everything:
```
Run: ~/.clawdbot/reset-swarm.sh --close-prs
```

### If agents stop working (OAuth expired):
```bash
su - agent -c 'claude /login'
```

---

## Cheat Sheet

```bash
# Spawn
~/.clawdbot/spawn-agent.sh <task-id> <branch> claude "<prompt>"

# Monitor
~/.clawdbot/task-status.sh
tmux list-sessions
tmux attach -t claude-<task-id>          # Ctrl+B, D to detach

# Redirect agent mid-task
tmux send-keys -t claude-<task-id> "Stop. Do X instead." Enter

# Reset
~/.clawdbot/reset-swarm.sh --close-prs

# OpenClaw
openclaw gateway status
openclaw gateway restart
openclaw doctor

# From Telegram
/elevated full                           # Enable host commands
/acp doctor                              # ACP health
/acp spawn claude                        # Spawn via ACP
```

---

## Cost

| Item | Monthly |
|------|---------|
| Claude Pro (agent auth) | $20 |
| Anthropic API (OpenClaw) | $20–100 |
| VPS (32 GB) | $100–200 |
| **Starter total** | **~$140** |

---

## What's Next

1. **OpenClaw skill** — natural language spawning ("build a login page" → auto-generates task ID + branch + spawn)
2. **Real repo** — clone your project, add CLAUDE.md, set `SWARM_REPO`
3. **Parallel agents** — spawn 3–4 on different features at once
4. **Gemini Code Assist** — free auto-reviewer on every PR
5. **Obsidian vault** — sync business context for smarter prompts
6. **OAuth refresh cron** — auto re-auth before tokens expire

---

*Tested March 19, 2026 on Contabo VPS (Ubuntu). Based on Elvis Sun's (@elvissun) setup. Every command verified live.*
