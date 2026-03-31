---
name: nextpay
description: "Use when interacting with the NextPay platform via CLI — managing organizations, workspaces, API keys, directory records, webhooks, or any NextPay Business operations"
---

**Note:** Production is not yet available. All examples use `--env dev`. Omit this flag once production launches.

## 0. Setup

Follow these steps in order. Skip any step that's already done.

1. **Install this skill** (for future sessions):
   ```bash
   npx skills add nextpay-ai/agent-skills-dev --skill nextpay -y
   ```

2. **Check if the CLI is installed:**
   ```bash
   command -v nextpay
   ```

3. **Install the CLI** (if missing):
   ```bash
   curl -fsSL https://nextpay-v3-dev.nextfinancial.io/cli/install.sh | sh
   # Detects OS/arch (Linux x86_64, macOS ARM64/x86_64) and places the binary in your PATH
   ```

4. **Authenticate:**
   ```bash
   nextpay --env dev auth login
   ```
   Prompts for email, sends a 6-digit code, polls until verified.

5. **Select an organization:**
   ```bash
   nextpay --env dev organization list
   nextpay --env dev organization use <org_id>
   ```

6. **Select a workspace:**
   ```bash
   nextpay --env dev workspace list
   nextpay --env dev workspace use <workspace_id>
   ```

7. **Verify:**
   ```bash
   nextpay --env dev auth status
   ```

## 1. Overview

NextPay CLI (`nextpay`) is the command-line interface for the NextPay Business platform. It manages organizations, workspaces, team members, directory records, custom schemas, API keys, webhooks, and audit logs. The CLI is agent-first: default output is JSON on stdout, errors on stderr. It auto-detects TTY and switches to human-readable format in interactive terminals.

## 2. Authentication

The CLI currently supports one auth method: magic link login.

```bash
nextpay auth login
```

1. CLI prompts for your email
2. You receive a 6-digit code via email
3. Enter the code in the terminal (or click the magic link -- the CLI detects it via polling)
4. Session stored locally

**Checking auth state:**
```bash
nextpay auth status   # shows current user, org, workspace
nextpay auth logout   # clears stored session
```

**Token lifecycle:** The CLI refreshes tokens transparently. Exit code 2 means your session is invalid -- re-run `nextpay auth login`.

**Environment:** Use `--env <dev|prod>` (env var: `NEXTPAY_ENV`, default: `prod`). Credentials are stored at `~/.nextpay/credentials.json` (single file -- switching environments requires re-authenticating).

**API key auth** for CI/automation is planned but not yet implemented. For now, use `nextpay auth login`.

**Agent decision tree:**

1. Run `nextpay auth status` -- if logged in, proceed
2. If not authenticated, run `nextpay auth login` (interactive)

## 3. Mental Model

NextPay is organized hierarchically: **Organization > Workspace**.

- An **organization** is a business entity (company, team)
- A **workspace** is a subdivision within an org (branch, department, project)
- Most commands require an active org and workspace context

```bash
nextpay organization list          # list your orgs
nextpay organization use <id>      # set active org
nextpay workspace list             # list workspaces in active org
nextpay workspace use <id>         # set active workspace
nextpay auth status                # confirm current org + workspace
```

Always set org first, then workspace. If a command returns "no organization selected" or "no workspace selected", run the commands above.

You can also override context per-command with global flags:
```bash
nextpay --org <id> --workspace <id> directory list
```

Or via environment variables: `NEXTPAY_ORG_ID`, `NEXTPAY_WORKSPACE_ID`.

## 4. Output and Error Conventions

All commands return a consistent JSON envelope when piped or with `--format json`:

**Success:**
```json
{"ok": true, "data": {...}}
```

**List:**
```json
{"ok": true, "data": [...], "has_more": false}
```
When paginated: `"has_more": true, "cursor": "..."` -- pass `--cursor` to get the next page.

**Error:**
```json
{"ok": false, "error": {"code": "NOT_FOUND", "message": "..."}}
```

**Exit codes:**
- `0` -- success
- `1` -- application error (bad input, not found, permission denied)
- `2` -- auth error (not logged in, token expired, 401/403)
- `3` -- network error (API unreachable)

When exit code is 2, re-authenticate before retrying. Always use `--format json` when parsing output programmatically.

## 5. Command Discovery

The CLI documents itself. Don't memorize commands:

```bash
nextpay --help                # list all command groups
nextpay <command> --help      # usage, flags, and examples for a command
nextpay capabilities          # machine-readable JSON of all commands
```

The `capabilities` output returns JSON with top-level keys: `version`, `output`, `auth`, `environments`, `commands`, `workflow`. Run the command to see the current schema.

## 6. Common Workflows

**Create an API key:**
```bash
nextpay api-keys create --name "ci-deploy" --format json
```

**Add a person to the directory:**
```bash
nextpay directory create --type people --fields '{"firstName":"Jane","lastName":"Doe","email":"jane@example.com"}' --format json
```

**Bulk-create records:**
```bash
nextpay directory bulk --type people --data '[{"firstName":"A"},{"firstName":"B"}]' --format json
```

**Set up a webhook:**
```bash
nextpay webhooks create --url "https://example.com/hook" --events "kyc.approved,member.added" --format json
```

**View audit logs:**
```bash
nextpay audit list --limit 10 --format json
```

**Self-update:**
```bash
nextpay update check
nextpay update install
```
