# Solutions

A **Solution** project lets you export a Dataverse solution to source control, unpack it
into individual components, and pack/import it again — the foundation of a healthy
[Application Lifecycle Management (ALM)](https://learn.microsoft.com/power-platform/alm/)
workflow. Under the hood it uses the cross-platform
[Power Platform CLI (`pac`)](https://learn.microsoft.com/power-platform/developer/cli/reference/solution)
(`pac solution export/unpack/pack/import`), so it runs on **Windows, macOS, and Linux**.

![Solution menu](media/solution-menu.png)

**Steps:** [Prerequisites](#prerequisites) → [Configure](#step-1--configure-the-solution) →
[Extract](#step-2--extract-export--unpack) → [Edit & commit](#step-3--edit-and-commit) →
[Pack](#step-4--pack) → [Deploy](#step-5--deploy-import) → [CI/CD](#cicd).

---

## Prerequisites

- The [Power Platform CLI (`pac`)](https://learn.microsoft.com/power-platform/developer/cli/introduction) installed (see [Getting Started](./Requirements)).
- A [connected environment](./Authentication). The extension creates a single named
  `pac auth` profile (`dataverse-powertools`) from your connection for each operation.
- New to solutions? Read [Solution concepts](https://learn.microsoft.com/power-apps/maker/data-platform/solutions-overview) first.

---

## Step 1 — Configure the solution

Solution settings live in `spkl.json` in the project root. This is now **just a config
file** — no external tool is involved (the name is kept for backward compatibility):

```json
{
  "solutions": [
    {
      "solution_uniquename": "MySolution",
      "packagepath": "MySolution",
      "packagetype": "both_unmanaged_import"
    }
  ]
}
```

| Field | Meaning |
| --- | --- |
| `solution_uniquename` | The **unique name** of the solution in Dataverse (not the display name). |
| `packagepath` | The folder the solution is unpacked into / packed from. |
| `packagetype` | `Unmanaged`, `Managed`, or `Both`. |

> **Tip:** develop in **unmanaged**, ship **managed**. `Both` exports and unpacks the
> unmanaged and managed versions together, so you can source-control both. See
> [managed vs unmanaged solutions](https://learn.microsoft.com/power-apps/maker/data-platform/solutions-overview#managed-and-unmanaged-solutions).

---

## Step 2 — Extract (export + unpack)

Run **Dataverse PowerTools: Extract Solution**. This exports the solution from your
environment and unpacks it into `packagepath`, splitting it into per-component files —
ideal for source control and diffing.

**Verify:** `packagepath` fills with folders like `Entities/`, `WebResources/`,
`Other/`, and the output log shows the export completing.

---

## Step 3 — Edit and commit

Edit the unpacked component files (or make changes in the maker portal and re-extract),
then commit them to source control. Per-component files mean **meaningful diffs** and
reviewable pull requests, instead of an opaque `.zip`.

---

## Step 4 — Pack

Run **Dataverse PowerTools: Pack Solution** to pack the unpacked folder back into a
solution `.zip` under `bin/`. This is a **local** operation — no connection required —
so it's what a CI pipeline runs to produce a release artifact.

**Verify:** a `.zip` appears under `bin/`.

---

## Step 5 — Deploy (import)

Run **Dataverse PowerTools: Deploy Solution** to pack the folder and **import** it into
your connected environment, publishing customizations. Use this to push local changes to
a development environment.

**Verify:** the solution appears/updates in the target environment; the log shows the
import completing.

> For higher environments (test/prod), prefer importing a **managed** solution built by
> your pipeline rather than deploying unmanaged from a dev machine — see
> [Healthy ALM](https://learn.microsoft.com/power-platform/alm/).

---

## CI/CD

Because packing and importing are plain `pac` commands with no editor dependency, reuse
the same `packagepath` folder in any pipeline (GitHub Actions, Azure DevOps, etc.) with
the [Power Platform CLI](https://learn.microsoft.com/power-platform/developer/cli/introduction)
or the [Power Platform Build Tools](https://learn.microsoft.com/power-platform/alm/devops-build-tools):

```bash
pac solution pack   --zipfile out/MySolution.zip --folder MySolution --packagetype Managed
pac solution import --path    out/MySolution.zip --environment https://target.crm.dynamics.com
```

---

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `No spkl.json found` | Make sure you initialised a **Solution** project; `spkl.json` must be in the workspace root. |
| Export/import fails to authenticate | Re-connect — see [Refreshing a stale connection](./Authentication#refreshing-a-stale-connection). |
| Wrong solution exported | Check `solution_uniquename` is the **unique** name (maker portal → Solutions → the value under "Name", not "Display name"). |
| Import succeeds but changes aren't visible | Customizations are published on import; if a specific component looks stale, re-extract and confirm it's in `packagepath`. |

---

## Learn more

- [Solution concepts](https://learn.microsoft.com/power-apps/maker/data-platform/solutions-overview)
- [Healthy ALM on Power Platform](https://learn.microsoft.com/power-platform/alm/)
- [`pac solution` reference](https://learn.microsoft.com/power-platform/developer/cli/reference/solution)
- [Source control with solutions](https://learn.microsoft.com/power-platform/alm/use-source-control-solution-files)
