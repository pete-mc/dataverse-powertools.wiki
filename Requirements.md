# Getting Started

This guide takes you from a clean machine to a connected Dataverse project.

**Steps:** [Install prerequisites](#step-1--install-the-prerequisites) →
[Check requirements](#step-2--check-the-system-requirements-panel) →
[Initialise a project](#step-3--initialise-a-project) →
[Connect](#step-4--connect-to-dataverse).

---

## Step 1 — Install the prerequisites

Dataverse PowerTools shells out to standard, cross-platform tooling. Install:

| Tool | Used for | Install |
| --- | --- | --- |
| **.NET SDK** | Building plugins (targets .NET Framework 4.6.2 via reference assemblies, on any OS) | [dotnet.microsoft.com](https://dotnet.microsoft.com/download) |
| **Node.js** | Web resource build / bundling | [nodejs.org](https://nodejs.org/en/download) |
| **Power Platform CLI (`pac`)** | Solution, portal and early-bound operations | [MS Learn install guide](https://learn.microsoft.com/power-platform/developer/cli/introduction#install-microsoft-power-platform-cli) |

**Web resource projects** also use a few globally-installed npm packages:

```bash
npm i -g jest webpack webpack-cli typescript
```

You don't have to install these by hand — the extension detects what's missing and
offers to install them (next step).

> **Cross-platform:** the extension runs on **Windows, macOS, and Linux**. Two features
> are Windows-only because they wrap Windows binaries: **web resource typings** (via
> `XrmDefinitelyTyped.exe`) and the deprecated pre-v3 (`spkl`) plugin path. Everything
> else — solutions, plugin build/deploy, web resource build/deploy — is cross-platform.

### Recommended VS Code extensions

* [C#](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp) — plugin editing/debugging
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) — web resource linting
* [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest) — web resource tests

---

## Step 2 — Check the System Requirements panel

Open the **Dataverse PowerTools** activity-bar view and expand **System Requirements**.
It scans for the .NET SDK, Node.js, `pac`, and the required npm globals and shows ✅/❌
for each.

- **Add Missing npm Globals** — installs any missing npm packages for you.
- **Recheck Requirements** — re-runs the scan after you install something.

**Verify:** every row shows ✅ before you build or deploy.

---

## Step 3 — Initialise a project

1. Open an **empty folder** in VS Code (`File → Open Folder`).
2. Run **Dataverse PowerTools: Initialise Project** from the Command Palette, or click
   **Initialise Project** in the activity-bar view.
3. Choose a project type:
   [Solution](./Solutions) · [Web Resource](./Webresources) · [Plugin](./Plugins) ·
   [Portal](./Portals).
4. Provide your connection details (next step).

Initialisation scaffolds the chosen template, restores dependencies (npm / NuGet /
`pac`), and writes a `dataverse-powertools.json` settings file to the workspace root.

**Verify:** the folder now contains project files and `dataverse-powertools.json`, and
the activity-bar view shows the actions for your project type.

---

## Step 4 — Connect to Dataverse

During initialisation you choose how to authenticate — **Interactive sign-in** (a
browser sign-in, no app registration needed) or **Service principal (client secret)**.

Then you pick an **environment** and a **solution** (the publisher prefix is inferred
from it). Secrets are stored in VS Code secret storage, never in the settings file.

**Verify:** the status bar shows a `$(database)` icon with your environment URL, and
**Show Log** reads `Connected to Dataverse`.

➡ Full details — including switching environments and fixing a stale connection — are in
**[Connecting & Authentication](./Authentication)**.

---

## Next steps

- [Solutions](./Solutions) — export / pack / import with `pac`.
- [Web Resources](./Webresources) — TypeScript, typings, build & deploy.
- [Plugins](./Plugins) — classes, step registration, early-bound, build & deploy.
- [Portals / Power Pages](./Portals) — download and edit Power Pages content.
- [Troubleshooting](./Troubleshooting) — common issues.
