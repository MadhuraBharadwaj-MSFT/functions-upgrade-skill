---
name: azure-upgrade
description: "Upgrade brownfield Azure Function Apps to latest supported language runtimes, Functions runtime versions, and Functions SKUs. USE FOR: upgrading Node.js/Python/.NET/Java/PowerShell versions, migrating Functions v3→v4, updating host.json runtime configuration, modernizing deprecated SKUs, ensuring EOL compliance before deployment. Invoke AFTER azure-prepare detects outdated versions and BEFORE azure-validate. DO NOT USE FOR: greenfield projects, already-current applications, or non-Functions workloads."
---

# Azure Upgrade

> **AUTHORITATIVE GUIDANCE — MANDATORY COMPLIANCE**
>
> This document is the **official, canonical source** for upgrading brownfield Azure Function Apps. You **MUST** follow these instructions exactly as written.
>
> **🎯 GOAL**: Bring customers to the **latest GA versions** for best performance, security, and feature availability.

## Flow

```
azure-prepare (Step 3: Scan) → detects outdated versions → azure-upgrade → return to azure-prepare (Step 4) → azure-validate → azure-deploy
```

> **⚠️ CRITICAL**: This skill is ONLY invoked FROM azure-prepare Step 3. Do NOT invoke azure-upgrade directly when a user asks to upgrade/deploy. Always start with azure-prepare.

---

## ⚠️ LEARNINGS — COMMON MISTAKES TO AVOID

| Mistake | Correct Behavior |
|---------|------------------|
| Invoking azure-upgrade directly when user asks to deploy | **ALWAYS start with azure-prepare** — it will invoke azure-upgrade if needed during Step 3 (Scan) |
| Presenting upgrade report in chat without creating the file | **MUST create `.azure/upgrade-report.md` FIRST** before presenting report to user |
| Presenting report without saving to disk | Save to `.azure/upgrade-report.md` THEN present — the file is the source of truth |
| Proceeding with upgrades without user acknowledgment | **MUST use `ask_user`** to get explicit confirmation on how to proceed |

---

## Triggers

Activate this skill when:
- Function app uses **deprecated or EOL language runtime versions**
- Function app is **not on the latest GA version** (even if current version is still supported)
- **Functions host runtime is outdated** (e.g., ~3 instead of ~4)
- **Programming model is outdated** (v3 Node.js, v1 Python, in-process .NET)
- **Extension bundle is outdated**
- Function app is on **Consumption plan** (should migrate to Flex Consumption)
- User explicitly asks to "upgrade", "modernize", or "update" a function app

## Rules

1. ⛔ **MUST generate Upgrade Report first** — Never apply changes without showing the full report
2. ⛔ **MUST get explicit user acknowledgment** — Use `ask_user` to confirm how to proceed
3. Always query official documentation for **latest GA versions** — do NOT use hardcoded versions
4. Update `.azure/preparation-manifest.md` after upgrades
5. Run azure-validate after upgrades complete

---

## Upgrade Scenarios

This skill handles **five upgrade scenarios**:

| Scenario | Reference |
|----------|-----------|
| **1. Functions Host Runtime Upgrade** | [services/functions.md#host-runtime](references/services/functions.md#functions-host-runtime-upgrade) |
| **2. Language Version Upgrade** | [services/functions.md#language-upgrades](references/services/functions.md#language-version-upgrades) |
| **3. Programming Model Upgrade** | [services/functions.md#programming-model](references/services/functions.md#programming-model-upgrades) |
| **4. Extension Bundle Upgrade** | [services/functions.md#extension-bundle](references/services/functions.md#extension-bundle-upgrade) |
| **5. Consumption → Flex Consumption SKU** | [services/functions.md#flex-consumption](references/services/functions.md#consumption-to-flex-consumption-migration) |

---

## Steps

| # | Action |
|---|--------|
| 1 | **Detect** — Scan codebase for current versions (language, runtime, extension bundle, SKU) |
| 2 | **Query Latest GA** — Fetch current supported versions from official docs |
| 3 | **Generate Upgrade Report** — Create `.azure/upgrade-report.md` (see template below) |
| 4 | **Present Report & Get Acknowledgment** — Show report and ask user how to proceed |
| 5 | **Apply Upgrades** — Update code and configuration files based on user selection |
| 6 | **Test Locally** — ⛔ **MANDATORY SEQUENCE** — See [Global Rules](../_shared/global-rules.md) and [Local Testing](references/services/functions.md#local-testing-after-upgrades) |
| 7 | **Update Report** — Mark applied upgrades as complete with test results |
| 8 | **Validate** — Invoke **azure-validate** to verify upgrades before deployment |

> ⛔ **CRITICAL: Step 6 Local Testing Requirements**
>
> **NEVER skip these steps. NEVER run `func start` without completing steps 1-3 first.**
>
> 1. **Start Azurite FIRST** (as background process): `azurite --silent --location <project>/.azurite --debug <project>/.azurite/debug.log`
> 2. **cd into the Functions project directory** (directory with `host.json`): `cd "<path-to-function-app>"`
> 3. **Install dependencies**: `npm install` / `pip install -r requirements.txt` / `dotnet restore`
> 4. **Then run**: `func start`
>
> See: [Global Rules](../_shared/global-rules.md) | [Local Testing Details](references/services/functions.md#local-testing-after-upgrades)

---

## Step 3: Upgrade Report Template

> **⛔ MANDATORY — FILE CREATION REQUIRED**
> 
> You **MUST** perform these actions IN THIS ORDER:
> 1. **CREATE** the file `.azure/upgrade-report.md` using `create_file` tool
> 2. **THEN** present the report contents to the user
> 
> Do NOT present the report in chat without first saving it to disk. The file is the source of truth.
> If the `.azure/` directory doesn't exist, create it first.
>
> **🎯 ALWAYS RECOMMEND LATEST GA**: Even if the customer's current version is still supported, 
> recommend upgrading to the latest GA version. Use the status codes below to differentiate urgency.

### Status Codes

| Status | Meaning |
|--------|---------|
| 🔴 **Required** | Version is EOL or unsupported — must upgrade to maintain support |
| 🟡 **Recommended** | Version is supported but a newer GA version is available |
| ✅ **Current** | Already on latest GA — no upgrade needed |

Present the following report to the user:

```markdown
# 🔄 Azure Functions Upgrade Report

## Summary

| Category | Current | Latest GA | Status |
|----------|---------|-----------|--------|
| Functions Host Runtime | [current] | [latest GA] | 🔴 Required / 🟡 Recommended / ✅ Current |
| Language Version | [current] | [latest GA] | 🔴 Required / 🟡 Recommended / ✅ Current |
| Programming Model | [current] | [latest GA] | 🔴 Required / 🟡 Recommended / ✅ Current |
| Extension Bundle | [current] | [latest GA] | 🔴 Required / 🟡 Recommended / ✅ Current |
| Hosting SKU | [current] | [recommended] | 🔴 Required / 🟡 Recommended / ✅ Current |

**Legend:**
- 🔴 **Required** — Current version is EOL/unsupported. Must upgrade.
- 🟡 **Recommended** — Current version is supported but not latest. Should upgrade for best performance/security.
- ✅ **Current** — Already on latest GA. No action needed.

## Detailed Changes

### [Upgrade 1 Name]

**Before:**
```
[exact current configuration/code]
```

**After:**
```
[exact new configuration/code]
```

**Files Affected:**
- `[file path]` — [description of change]

**Risk Level:** 🟢 Low / 🟡 Medium / 🔴 High

**Breaking Changes:**
- [List any breaking changes]
- [Or "None expected" if low risk]

---

[Repeat for each upgrade...]

---

## Risk Assessment

| Upgrade | Risk | Reason |
|---------|------|--------|
| [upgrade 1] | 🟢/🟡/🔴 | [explanation] |

## Next Steps After Upgrade

> ⛔ **CRITICAL: Follow these steps IN ORDER. Do NOT skip any step.**

1. **Start Azurite FIRST** (as background process):
   ```powershell
   azurite --silent --location <project-folder>/.azurite --debug <project-folder>/.azurite/debug.log
   ```

2. **cd into the Functions project directory** (the folder containing `host.json`):
   ```powershell
   cd "<path-to-function-app>"
   ```

3. **Install dependencies**:
   ```powershell
   npm install        # Node.js
   pip install -r requirements.txt  # Python
   dotnet restore     # .NET
   ```

4. **Test locally**:
   ```powershell
   func start
   ```

5. Run azure-validate
6. Deploy to Azure
```

---

## Step 7: Update Report After Testing

After successful local testing, update `.azure/upgrade-report.md` to record the results:

```markdown
---

## Upgrade Results

| Upgrade | Status | Applied | Tested |
|---------|--------|---------|--------|
| [upgrade 1] | ✅ Complete | [timestamp] | ✅ Passed |
| [upgrade 2] | ✅ Complete | [timestamp] | ✅ Passed |
| [upgrade 3] | ⏭️ Skipped | — | — |

## Local Testing

- **Date:** [timestamp]
- **Command:** `func start`
- **Result:** ✅ All functions loaded successfully

### Functions Verified

| Function | Type | Status |
|----------|------|--------|
| [function1] | HTTP | ✅ Loaded |
| [function2] | Timer | ✅ Loaded |

## Ready for Deployment

✅ All upgrades applied and tested successfully. Proceed to **azure-validate**.
```

---

## Step 4: Get User Acknowledgment

> **⛔ MANDATORY**: You MUST ask the user how to proceed using `ask_user`.

After presenting the report, ask:

```
How would you like to proceed with the upgrades?

1. "Apply all upgrades" — Apply all upgrades (🔴 Required + 🟡 Recommended) to get to latest GA
2. "Let me choose" — I'll ask about each upgrade individually  
3. "Apply required only" — Only apply 🔴 Required upgrades (EOL/unsupported versions)
4. "Cancel" — Don't apply any upgrades, I need to review first
```

### Option Details

| Option | Applies 🔴 Required | Applies 🟡 Recommended |
|--------|---------------------|------------------------|
| Apply all upgrades | ✅ Yes | ✅ Yes |
| Let me choose | Ask each | Ask each |
| Apply required only | ✅ Yes | ❌ No |
| Cancel | ❌ No | ❌ No |

### If user selects "Let me choose"

For each upgrade, ask:

```
[Upgrade Name]
Current: [value] → Latest GA: [value]
Status: 🔴 Required / 🟡 Recommended
Risk: [level]
Breaking changes: [list or "None"]

Apply this upgrade? (Yes / No)
```

---

## MCP Tools

| Tool | Purpose |
|------|---------|
| `mcp_azure_mcp_documentation` | Query latest GA versions from official docs |
| `mcp_azure_mcp_functionapp` | Query/update Function App configuration |
| `mcp_azure_mcp_get_bestpractices` | Get Azure Functions upgrade best practices |

---

## Outputs

| Artifact | Location |
|----------|----------|
| Upgrade Report | `.azure/upgrade-report.md` |

---

## Next

**→ Invoke azure-validate to verify upgrades before deployment**
