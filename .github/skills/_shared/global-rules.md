# Global Rules for Azure Skills

> **AUTHORITATIVE GUIDANCE** — These rules apply to ALL Azure skills. Follow them exactly.

---

## ⚠️ CRITICAL: Local Testing Requirements for Azure Functions

### Rule 1: ALWAYS Start Azurite Before Local Testing

**NEVER run `func start` without first starting Azurite.**

Azure Functions with Timer, Queue, Blob, or other storage-dependent triggers will FAIL without Azurite running.

```powershell
# Start Azurite FIRST (run as background process)
azurite --silent --location <project-folder>/.azurite --debug <project-folder>/.azurite/debug.log
```

### Rule 2: ALWAYS cd Into the Functions Project Directory

**NEVER run `func start` from the workspace root or any parent directory.**

You MUST `cd` into the directory containing `host.json` before running `func start`.

```powershell
# Correct - cd into project first
cd "c:\path\to\FunctionApp"
func start

# WRONG - running from parent directory
func start  # Will fail or run wrong project
```

---

## Local Testing Checklist

Before running `func start`, verify:

| # | Check | Command |
|---|-------|---------|
| 1 | Azurite is running | `azurite --silent --location .azurite --debug .azurite/debug.log` (background) |
| 2 | You are in the correct directory | `cd <path-to-function-app>` (directory with host.json) |
| 3 | Dependencies are installed | `npm install` / `pip install -r requirements.txt` / `dotnet restore` |
| 4 | Run the function | `func start` |

---

## Destructive Action Rules

⛔ **Destructive actions require explicit user confirmation** before execution:

- Deleting files, folders, or resources
- Overwriting existing configurations
- Deploying to production environments
- Making breaking changes to APIs

Use `ask_user` or similar confirmation mechanisms before proceeding.

---

## Error Handling

When a command fails:

1. Read the error message carefully
2. Check the relevant troubleshooting guide
3. Fix the root cause before retrying
4. Do not blindly retry the same command

---

## MCP Tools Priority

When available, prefer MCP tools over manual commands:

| Task | Preferred Tool |
|------|----------------|
| Azure documentation | `mcp_azure_mcp_documentation` |
| Function App management | `mcp_azure_mcp_functionapp` |
| Best practices | `mcp_azure_mcp_get_bestpractices` |
| Resource queries | `azure_resources-query_azure_resource_graph` |
