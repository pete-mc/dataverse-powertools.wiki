# Dataverse PowerTools

Dataverse PowerTools is a Visual Studio Code extension that streamlines
**Dataverse / Dynamics 365 / Power Platform** development. It scaffolds projects,
manages your Dataverse connection, and runs the whole build/deploy loop — solutions,
web resources, plugins, and portals — without leaving the editor.

Everything runs on the cross-platform [Power Platform CLI (`pac`)](https://learn.microsoft.com/power-platform/developer/cli/introduction)
and the .NET SDK, so it works on **Windows, macOS, and Linux**.

## What it does

| Project type | Highlights |
| --- | --- |
| [Solutions](./Solutions) | Export, unpack, pack and import Dataverse solutions with `pac`, ready for source control and CI/CD. |
| [Web Resources](./Webresources) | Write TypeScript, bundle with webpack, deploy straight to Dataverse, generate strongly-typed `Xrm` typings, and unit test with Jest + xrm-mock. |
| [Plugins](./Plugins) | Create plugin/workflow classes, register steps with CodeLens decorations, generate early-bound types, build with `dotnet`, deploy as a plugin package, and unit test with DataverseUnitTest. |
| [PCF Controls](./PCF-Controls) | Scaffold field or dataset controls, build and push with `pac`, run the test harness with hot reload, or debug the deployed control on a live form. |
| [Portals / Power Pages](./Portals) | Download and edit Power Pages site content with `pac pages`. |

Some features work across project types:

| Feature | Highlights |
| --- | --- |
| [FetchXML Generator](./FetchXML-Generator) | Find the FetchXML already in your code, run it against your environment (answering for any placeholders), and edit it in a visual generator that writes back into the same literal. |
| [Custom APIs](./Custom-APIs) | Define a Custom API as a file in your repo, generate its C# handler and a typed TypeScript client, and deploy it. |
| [Debugging Plugins](./Debugging-Plugins) | Capture a real server-side execution and replay it under the debugger — see [Profiling a Plug-in Run](./Profiling-a-Plugin-Run) for the walkthrough. |
| [Copilot tools](./Copilot-Tools) | Ask Copilot Chat about your workspace's connection, components and requirements; opt in to let it deploy. |
| [Multi-component repos](./Multi-Component-Repos) | Several projects in one repository, sharing one connection. |

## Getting started

1. Install the [prerequisites](./Requirements) (.NET SDK, Node.js, Power Platform CLI) —
   the Actions panel shows a live ✓/✗ check of all three.
2. Open an empty folder in VS Code and click **Initialise Project** in the Actions panel
   (or run **Dataverse PowerTools: Initialise Project** from the Command Palette).
3. Pick a project type, then **sign in interactively or with a service principal** and
   choose your environment and solution.

New to the extension? The built-in **Getting Started walkthrough**
(`Help → Get Started`, or **Open Walkthrough** in the panel) guides you through all of
this with self-completing steps.

See **[Getting Started](./Requirements)** for the full guide, and
**[Connecting & Authentication](./Authentication)** for the sign-in options.

## Multi-component repos

One repo can hold **several components in subfolders** — a plugin project AND a
web-resources project AND a solution, each a folder with its own
`dataverse-powertools.json`. Subfolder components inherit the workspace
connection (their settings file carries no credentials), the panel shows one
card per component, and Explorer right-click commands target the component that
owns the clicked file. Use **＋ Add Component** in the panel to add one — a
repo becomes multi-component the first time you do.

## The Actions panel

Everything lives in the **Dataverse PowerTools** activity-bar panel (all commands are
also in the Command Palette). The panel shows *your project as cards, with live state*:

- **Environment card** — the connected org, auth type, a connection indicator, and an
  optional DEV/TEST/PROD badge (set `environmentLabel` in `dataverse-powertools.json`).
  Switch environment or update authentication from here.
- **Project card** — one primary action (e.g. *Deploy to \<org\>*), a short row of
  everyday actions, and the rest behind **⋯** (including *Restore dependencies*). A
  status line shows the last operation (running / succeeded / failed).
- **Form Registrations** (web resources) — every `RegisterEvent` decoration found in
  your source; click a row to jump to the file. Registrations are applied automatically
  on every deploy.
- **Recent** — the last few builds/deploys/typings runs with their outcome, so failures
  don't hide in the output channel.

| Plugins | Web Resources | Solutions | Empty workspace |
| --- | --- | --- | --- |
| ![Plugin menu](media/plugin-menu.png) | ![Web resource menu](media/webresource-menu.png) | ![Solution menu](media/solution-menu.png) | ![Empty project — add components](media/blank-menu.png) |

## Guides

- **[Getting Started](./Requirements)** — install, requirements, initialise a project.
- **[Connecting & Authentication](./Authentication)** — interactive vs service principal, secret storage, switching environments.
- **[Solutions](./Solutions)** · **[Web Resources](./Webresources)** · **[Plugins](./Plugins)** · **[PCF Controls](./PCF-Controls)** · **[Portals / Power Pages](./Portals)**
- **[FetchXML Generator](./FetchXML-Generator)** · **[Custom APIs](./Custom-APIs)** · **[Copilot tools](./Copilot-Tools)** · **[Multi-component repos](./Multi-Component-Repos)**
- **[Debugging Plugins](./Debugging-Plugins)** · **[Profiling a Plug-in Run](./Profiling-a-Plugin-Run)** — capture a real execution and step through it.
- **[Troubleshooting](./Troubleshooting)** — common issues and fixes.
