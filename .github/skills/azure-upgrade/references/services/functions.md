# Azure Functions Upgrades

> **🎯 GOAL: LATEST GA VERSION**
>
> Bring customers to the **latest Generally Available (GA) version** for best performance, security, and feature availability.

## Version Reference

> **⚠️ ALWAYS QUERY OFFICIAL DOCUMENTATION**
>
> Do NOT use hardcoded versions. Query for latest GA versions:
>
> **Primary Source:** [Azure Functions Supported Languages](https://learn.microsoft.com/en-us/azure/azure-functions/supported-languages)

```
mcp_azure_mcp_documentation
  query: "Azure Functions supported languages runtime versions latest GA"
```

---

## 1. Functions Host Runtime Upgrade

Upgrade the Functions host runtime (e.g., ~3 → ~4). This is the core runtime that hosts your function app.

**Migration Guide:** [Migrate to version 4.x](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-version-3-version-4)

### Detection

| File | What to Check |
|------|---------------|
| `local.settings.json` | `FUNCTIONS_EXTENSION_VERSION` |
| Azure Portal / CLI | App Settings → `FUNCTIONS_EXTENSION_VERSION` |

### Code Changes

**local.settings.json:**
```json
{
  "Values": {
    "FUNCTIONS_EXTENSION_VERSION": "~4"
  }
}
```

### Function App Configuration

Update the Function App in Azure:

```bash
az functionapp config appsettings set \
  --name <app-name> \
  --resource-group <rg> \
  --settings FUNCTIONS_EXTENSION_VERSION=~4
```

Or via MCP:
```
mcp_azure_mcp_functionapp
  command: "update"
  parameters:
    name: <function-app-name>
    resource-group: <resource-group-name>
    settings: "FUNCTIONS_EXTENSION_VERSION=~4"
```

### Breaking Changes (v3 → v4)

| Change | Impact |
|--------|--------|
| Extension bundle v4 required | Update host.json |
| Node.js 14 dropped | Upgrade to Node.js 18+ |
| Python 3.7 dropped | Upgrade to Python 3.8+ |
| .NET Core 3.1 dropped | Upgrade to .NET 6+ |

---

## 2. Language Version Upgrades

Upgrade language runtime to latest GA version — includes both **code changes** and **Function App configuration**.

### Detection

| File | What to Check |
|------|---------------|
| `local.settings.json` | `FUNCTIONS_WORKER_RUNTIME`, `FUNCTIONS_EXTENSION_VERSION` |
| `package.json` | `engines.node` (Node.js) |
| `*.csproj` | `<TargetFramework>` (.NET) |
| `requirements.txt` / `.python-version` | Python version |
| `pom.xml` / `build.gradle` | Java version |

### Code Changes

#### Node.js

**package.json:**
```json
{
  "engines": { "node": ">=<LATEST_GA_VERSION>" }
}
```

#### Python

**.python-version:**
```
<LATEST_GA_VERSION>
```

#### .NET

**\*.csproj:**
```xml
<TargetFramework>net<LATEST_GA_VERSION></TargetFramework>
```

#### Java

**pom.xml:**
```xml
<java.version><LATEST_GA_VERSION></java.version>
```

### Function App Configuration

After updating code, update the Function App in Azure:

```
mcp_azure_mcp_functionapp
  command: "update"
  parameters:
    name: <function-app-name>
    resource-group: <resource-group-name>
    runtime-version: <LATEST_GA_VERSION>
```

Or via Azure CLI:
```bash
az functionapp config set --name <app-name> --resource-group <rg> --linux-fx-version "NODE|<VERSION>"
az functionapp config set --name <app-name> --resource-group <rg> --linux-fx-version "PYTHON|<VERSION>"
az functionapp config set --name <app-name> --resource-group <rg> --linux-fx-version "DOTNET-ISOLATED|<VERSION>"
```

---

## 3. Programming Model Upgrades

Upgrade to latest programming model for better developer experience.

### Node.js: v3 → v4 Programming Model

**Migration Guide:** [Node.js v4 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?pivots=nodejs-model-v4)

**Key Changes:**
- `function.json` → Code-based registration with `app.http()`, `app.timer()`, etc.
- `context.res` → Return value from handler
- `context.log()` → Same (still available)

**Before (v3):**
```
project/
├── HttpTrigger/
│   ├── function.json
│   └── index.js
```

```javascript
// HttpTrigger/index.js
module.exports = async function (context, req) {
    context.res = { body: "Hello" };
};
```

**After (v4):**
```
project/
└── src/functions/
    └── httpTrigger.js
```

```javascript
// src/functions/httpTrigger.js
const { app } = require('@azure/functions');

app.http('httpTrigger', {
    methods: ['GET', 'POST'],
    authLevel: 'anonymous',
    handler: async (request, context) => {
        return { body: 'Hello' };
    }
});
```

**package.json:**
```json
{
  "dependencies": {
    "@azure/functions": "^4.0.0"
  }
}
```

### Python: v1 → v2 Programming Model

**Migration Guide:** [Python v2 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-python?pivots=python-mode-decorators)

**Key Changes:**
- `function.json` → Decorators (`@app.route()`, `@app.timer_trigger()`, etc.)
- Single `function_app.py` entry point

**Before (v1):**
```
project/
├── HttpTrigger/
│   ├── function.json
│   └── __init__.py
```

**After (v2):**
```
project/
└── function_app.py
```

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(route="hello", auth_level=func.AuthLevel.ANONYMOUS)
def http_trigger(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse("Hello")
```

### .NET: In-Process → Isolated Worker

**Migration Guide:** [Migrate to isolated worker model](https://learn.microsoft.com/en-us/azure/azure-functions/migrate-dotnet-to-isolated-model)

**Key Changes:**
- `Microsoft.NET.Sdk.Functions` → `Microsoft.Azure.Functions.Worker`
- `FunctionsStartup` → `Program.cs` with `HostBuilder`
- Runs in separate process (better isolation, faster updates)

**\*.csproj (Isolated):**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <AzureFunctionsVersion>v4</AzureFunctionsVersion>
    <OutputType>Exe</OutputType>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.Azure.Functions.Worker" Version="1.21.0" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Sdk" Version="1.16.4" />
    <PackageReference Include="Microsoft.Azure.Functions.Worker.Extensions.Http" Version="3.1.0" />
  </ItemGroup>
</Project>
```

---

## 4. Extension Bundle Upgrade

Update extension bundle to latest version for newest bindings and bug fixes.

**host.json:**
```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle",
    "version": "[4.*, 5.0.0)"
  }
}
```

Query for latest bundle version:
```
mcp_azure_mcp_documentation
  query: "Azure Functions extension bundle latest version"
```

Also update `FUNCTIONS_EXTENSION_VERSION` in **local.settings.json** and Azure:
```json
{
  "Values": {
    "FUNCTIONS_EXTENSION_VERSION": "~4"
  }
}
```

---

## 5. Consumption to Flex Consumption Migration

Migrate from Consumption plan to Flex Consumption for better performance, VNet support, and cost optimization.

**Migration Guide:** [Migrate from Consumption to Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/migration/migrate-plan-consumption-to-flex)

### Benefits of Flex Consumption

| Feature | Consumption | Flex Consumption |
|---------|-------------|------------------|
| VNet Integration | ❌ | ✅ |
| Always Ready Instances | ❌ | ✅ |
| Larger instance sizes | ❌ | ✅ |
| Longer execution timeout | 10 min | 30 min |
| Private endpoints | ❌ | ✅ |

### Migration Steps

1. **Check Compatibility**
   - Review [Flex Consumption considerations](https://learn.microsoft.com/en-us/azure/azure-functions/flex-consumption-plan#considerations)
   - Verify region availability

2. **Create Flex Consumption Function App**
   ```bash
   az functionapp create \
     --name <new-app-name> \
     --resource-group <rg> \
     --storage-account <storage> \
     --runtime <node|python|dotnet-isolated|java> \
     --runtime-version <version> \
     --functions-version 4 \
     --flexconsumption-location <region>
   ```

3. **Configure Instance Settings**
   ```bash
   az functionapp scale config set \
     --name <app-name> \
     --resource-group <rg> \
     --maximum-instance-count 100 \
     --instance-memory 2048
   ```

4. **Migrate Application Settings**
   - Copy app settings from old app
   - Update connection strings if needed

5. **Deploy Code**
   - Deploy same code to new Flex Consumption app

6. **Configure VNet (if needed)**
   ```bash
   az functionapp vnet-integration add \
     --name <app-name> \
     --resource-group <rg> \
     --vnet <vnet-name> \
     --subnet <subnet-name>
   ```

7. **Update Traffic**
   - Update DNS/routing to point to new app
   - Delete old Consumption app after verification

### Bicep Template

```bicep
resource flexFunctionApp 'Microsoft.Web/sites@2023-01-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  properties: {
    serverFarmId: flexConsumptionPlan.id
    siteConfig: {
      linuxFxVersion: 'NODE|20'
      appSettings: [
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'node'
        }
      ]
    }
  }
}

resource flexConsumptionPlan 'Microsoft.Web/serverfarms@2023-01-01' = {
  name: planName
  location: location
  sku: {
    tier: 'FlexConsumption'
    name: 'FC1'
  }
  properties: {
    reserved: true
  }
}
```

---

## Local Testing After Upgrades

> ⛔ **CRITICAL: Follow these steps EXACTLY in order. Do NOT skip any step.**
>
> See also: [Global Rules](../../_shared/global-rules.md)

### ⚠️ MANDATORY Step 1: Start Azurite FIRST

**NEVER run `func start` without Azurite running.**

Many Functions triggers (Timer, Queue, Blob, etc.) require Azure Storage. When testing locally with `AzureWebJobsStorage": "UseDevelopmentStorage=true"`, you **MUST** start Azurite first.

**Option 1: Command Line (Recommended for Agents)**
```powershell
# Start Azurite as background process BEFORE func start
azurite --silent --location <project-folder>/.azurite --debug <project-folder>/.azurite/debug.log
```

**Option 2: VS Code Extension**
1. Install the "Azurite" extension in VS Code
2. Press `F1` → "Azurite: Start" or click "Azurite Blob Service" in the status bar

**Option 3: Docker**
```bash
docker run -p 10000:10000 -p 10001:10001 -p 10002:10002 mcr.microsoft.com/azure-storage/azurite
```

### ⚠️ MANDATORY Step 2: cd Into the Functions Project Directory

**NEVER run `func start` from a parent directory or workspace root.**

You MUST `cd` into the directory containing `host.json` before running `func start`.

```powershell
# CORRECT - cd into project directory first
cd "c:\path\to\YourFunctionApp"
func start

# WRONG - this will fail or run the wrong project
func start
```

### Step 3: Install Dependencies

```bash
npm install        # Node.js
pip install -r requirements.txt  # Python
dotnet restore     # .NET
```

### Step 4: Run func start

```powershell
# Only after completing steps 1-3
func start
```

### Complete Local Testing Sequence

```powershell
# 1. Start Azurite (background)
azurite --silent --location <project>/.azurite --debug <project>/.azurite/debug.log

# 2. cd into the Functions project
cd "<path-to-function-app>"

# 3. Install dependencies
npm install

# 4. Start Functions
func start
```

### Triggers That Require Storage

| Trigger | Requires Storage | Why |
|---------|------------------|-----|
| Timer | ✅ Yes | Stores schedule state and lease |
| Queue | ✅ Yes | Reads from queue storage |
| Blob | ✅ Yes | Monitors blob storage |
| HTTP | ❌ No | Stateless |
| Service Bus | ❌ No | Uses Service Bus connection |

### Troubleshooting

**Error:** `No connection could be made because the target machine actively refused it. (127.0.0.1:10000)`

**Cause:** Azurite is not running. Port 10000 = Blob, 10001 = Queue, 10002 = Table.

**Fix:** Start Azurite using one of the options above.

---

## MCP Tools

| Tool | Purpose |
|------|---------|
| `mcp_azure_mcp_documentation` | Query latest GA versions |
| `mcp_azure_mcp_functionapp` | Get/update Function App configuration |
| `mcp_azure_mcp_get_bestpractices` | Get upgrade best practices |
