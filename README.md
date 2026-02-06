# Azure-Upgrade Skill for GitHub Copilot

> **AI-powered automated migration of outdated Azure Functions to latest GA versions**

This repository contains the **azure-upgrade** skill—a GitHub Copilot skill that automatically upgrades brownfield Azure Function Apps to the latest supported runtime, language versions, and programming models.

---

## 🎯 What This Skill Does

The **azure-upgrade** skill handles five upgrade scenarios for Azure Functions:

| Scenario | Example |
|----------|---------|
| **Functions Host Runtime** | `~3` → `~4` |
| **Language Version** | Node.js 16 → Node.js 22, Python 3.8 → 3.11, .NET 6 → .NET 8 |
| **Programming Model** | Node.js v3 → v4, Python v1 → v2, .NET in-process → isolated |
| **Extension Bundle** | `[2.*, 3.0.0)` → `[4.*, 5.0.0)` |
| **SKU Migration** | Consumption → Flex Consumption |

---

## 🔄 How It Fits in the Deployment Flow

The azure-upgrade skill integrates with the existing Azure deployment skills:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           USER REQUEST                                       │
│                    "Deploy my app to Azure"                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AZURE-PREPARE                                        │
│                                                                              │
│   Step 3: Scan Codebase ──────────────────────────────────────────────────┐ │
│           Detects outdated versions                                        │ │
└────────────────────────────────────────────────────────────────────────────┼─┘
                                                                             │
                                    ┌────────────────────────────────────────┘
                                    │
                                    ▼
    ┌───────────────────────────────────────────────────────────────────────┐
    │                     ⭐ AZURE-UPGRADE (THIS REPO)                       │
    │  ┌─────────────────────────────────────────────────────────────────┐  │
    │  │ Step 1: Detect current versions                                 │  │
    │  │ Step 2: Query latest GA from official Microsoft docs            │  │
    │  │ Step 3: Generate Upgrade Report (.azure/upgrade-report.md)      │  │
    │  │ Step 4: Get user acknowledgment                                 │  │
    │  │ Step 5: Apply upgrades to code and configuration                │  │
    │  │ Step 6: Test locally (Azurite + func start)                     │  │
    │  │ Step 7: Update report with test results                         │  │
    │  └─────────────────────────────────────────────────────────────────┘  │
    └───────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ (returns to azure-prepare)
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AZURE-VALIDATE                                       │
│                         Preflight checks                                     │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         AZURE-DEPLOY                                         │
│                         Deploy to Azure                                      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
                        ✅ APPLICATION DEPLOYED
```

> **Note:** The azure-prepare, azure-validate, and azure-deploy skills already exist. This repo focuses on the **azure-upgrade** skill that fills the gap for brownfield modernization.

---

## 📦 What's Included

```
.github/
└── skills/
    └── azure-upgrade/
        ├── SKILL.md                      # Main skill instructions
        └── references/
            └── services/
                └── functions.md          # Azure Functions upgrade guide
                    ├── Host Runtime Upgrade
                    ├── Language Version Upgrades
                    ├── Programming Model Upgrades (Node.js v4, Python v2, .NET isolated)
                    ├── Extension Bundle Upgrade
                    ├── Consumption → Flex Consumption Migration
                    └── Local Testing Requirements
```

---

## 🚀 How to Use

### Prerequisites

1. **VS Code** with GitHub Copilot extension
2. **Azure Functions Core Tools** (`func`)
3. **Azurite** for local storage emulation
4. **Node.js**, **Python**, or **.NET** (depending on your function app)

### Add to Your Repository

1. Copy the `.github/skills/azure-upgrade/` folder to your repository
2. Open your outdated Azure Functions project in VS Code
3. Ask Copilot: *"Deploy my function app to Azure"* or *"Upgrade my function app"*
4. Copilot will detect outdated versions and invoke azure-upgrade

### What Happens

1. **Detection** — Scans `host.json`, `package.json`, `local.settings.json`, etc.
2. **Report** — Creates `.azure/upgrade-report.md` with recommended upgrades
3. **Confirmation** — Asks for your approval before making changes
4. **Upgrade** — Updates code, configuration, and dependencies
5. **Test** — Runs locally to verify everything works
6. **Continue** — Returns to deployment flow

---

## 📋 Example Upgrade Report

When Copilot detects outdated versions, it generates a report like this:

```markdown
# Upgrade Report

## Current State
| Component | Current | Latest GA | Status |
|-----------|---------|-----------|--------|
| Functions Runtime | ~3 | ~4 | 🔴 EOL |
| Node.js | 16 | 22 | 🔴 EOL |
| Programming Model | v3 | v4 | 🟡 Outdated |
| Extension Bundle | [2.*, 3.0.0) | [4.*, 5.0.0) | 🟡 Outdated |

## Recommended Upgrades
1. ✅ Upgrade Functions Runtime to ~4
2. ✅ Upgrade Node.js to 22
3. ✅ Migrate to v4 Programming Model
4. ✅ Update Extension Bundle to [4.*, 5.0.0)

## How would you like to proceed?
- Apply all upgrades
- Select specific upgrades
- Skip upgrades and continue
```

---

## ⚠️ Critical: Local Testing Requirements

When testing Azure Functions locally, you **MUST** follow this sequence:

```powershell
# 1. ALWAYS start Azurite FIRST (required for Timer, Queue, Blob triggers)
azurite --silent --location .azurite --debug .azurite/debug.log

# 2. ALWAYS cd into the project directory (where host.json is)
cd "path/to/YourFunctionApp"

# 3. Install dependencies
npm install        # Node.js
pip install -r requirements.txt  # Python
dotnet restore     # .NET

# 4. THEN run func start
func start
```

> ⛔ **Never skip steps 1-2.** Timer, Queue, and Blob triggers will fail without Azurite.

---

## 🔧 Customization

### Adding New Upgrade Scenarios

Edit `.github/skills/azure-upgrade/references/services/functions.md`:

1. Add a new section with detection criteria
2. Document the code changes required
3. Include breaking changes and migration steps
4. Update the scenarios table in `SKILL.md`

### Modifying Upgrade Behavior

Edit `.github/skills/azure-upgrade/SKILL.md`:

- **Triggers** — When the skill activates
- **Rules** — Constraints and requirements
- **Steps** — The upgrade workflow

---

## 📚 References

- [Azure Functions Supported Languages](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages)
- [Migrate to Functions v4](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4)
- [Node.js v4 Programming Model](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?pivots=nodejs-model-v4)
- [Python v2 Programming Model](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python?pivots=python-mode-decorators)
- [.NET Isolated Worker Model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model)
- [Flex Consumption Plan](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan)

---

## 📝 License

MIT
