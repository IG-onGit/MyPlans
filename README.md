# MyPlans

**Plan your work in plain YAML, check it off in a VS Code sidebar.**

MyPlans turns the `.yml` / `.yaml` files in your workspace into a collapsible, Monokai-themed task panel. Add, edit and tick off tasks without leaving the editor, and push your progress to Git with one click.

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/phpshift.myplans?label=VS%20Code%20Marketplace&color=a6e22e)](https://marketplace.visualstudio.com/items?itemName=phpshift.myplans)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/phpshift.myplans?color=66d9ef)](https://marketplace.visualstudio.com/items?itemName=phpshift.myplans)
[![GitHub stars](https://img.shields.io/github/stars/IG-onGit/MyPlans?style=flat&color=e6db74)](https://github.com/IG-onGit/MyPlans/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-fd971f.svg)](LICENSE)

![MyPlans Extension Poster](media/poster.png)

<!--
  Demo GIF goes here. Record ~10 seconds of the sidebar in use
  (add a task, add two steps, tick one off, press Deploy), save it as
  media/demo.gif and replace this comment with:
  ![MyPlans in action](media/demo.gif)
-->

If MyPlans saves you a few context switches, please [⭐ star it on GitHub](https://github.com/IG-onGit/MyPlans). It helps other developers find it.

---

## Why MyPlans?

- **Your plans are just files.** Every task lives in a readable YAML file in your workspace. No account, no separate app, nothing to export.
- **It stays out of your way.** One sidebar panel, one shortcut (`Ctrl+Shift+M`), full keyboard navigation.
- **Your history comes free.** Plans sit next to your code, so Git versions them. The Deploy button commits and pushes for you.

---

## Quick start

1. Install **[MyPlans from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=phpshift.myplans)**, or search for **MyPlans** in the Extensions panel (`Ctrl+Shift+X`).
2. Open any folder and click the **MyPlans** icon in the Activity Bar.
3. Click **+ Category** (a folder), then **+ Topic** (a YAML file), **+ Task** and **+ Step**.
4. Tick steps off as you finish them.

---

## Features

| Feature | Description |
|---|---|
| **Hierarchical tree** | Categories → Topics → Tasks → Steps, all collapsible |
| **Check to complete** | Checking a step comments it out in the YAML file (marks it done) |
| **ASAP flags** | Mark any step as urgent; a red dot also shows on its task, topic and category |
| **Progress bars** | Global and per-category bars showing done / total steps |
| **Inline editing** | ✎ edit button on every category, topic, task and step |
| **Add and delete anywhere** | "+" buttons throughout the UI, ✕ delete with confirmation |
| **Go-to line** | Hover any row and click ↗ to jump to that line in the editor |
| **Keyboard navigation** | Arrow keys to move, expand and collapse, `Enter` to toggle |
| **Deploy** | One-click `git add → commit → push` |
| **Live refresh** | The panel updates whenever a YAML file or folder changes on disk |

---

## How your plans are stored

Each **category** is a folder at the root of your workspace, and each **topic** is a `.yml` / `.yaml` file inside it:

```yaml
# Work/sprint-12.yaml

Set up CI pipeline:
  - Install GitHub Actions runner
  - Write build.yml workflow
  - Add test step

Write API documentation:
  - Draft endpoint list
  - Add request/response examples
  - Review with team
```

**Completing a step** comments out that line in the file:

```yaml
Set up CI pipeline:
  # - Install GitHub Actions runner   ← checked (done)
  # - Write build.yml workflow         ← checked (done)
  - Add test step                      ← still to do
```

**Un-checking** removes the comment and restores the original line.

**Flagging a step as ASAP** adds an `[ASAP]` tag to it:

```yaml
Write API documentation:
  - [ASAP] Draft endpoint list
```

---

## Keyboard

| Key | What it does |
|---|---|
| `Ctrl+Shift+M` (`Cmd+Shift+M` on Mac) | Focus the MyPlans panel, or return to the editor if it already has focus |
| `↑` / `↓` | Move between rows |
| `→` | Expand a row, or move into it if already open |
| `←` | Collapse a row, or move to its parent |
| `Enter` | Toggle a step done, or expand / collapse a row |

You can change the shortcut under **File → Preferences → Keyboard Shortcuts** by searching for `MyPlans`.

Commands in the Command Palette:

- `MyPlans: Refresh`
- `MyPlans: Deploy`
- `MyPlans: Add Category`
- `MyPlans: Toggle Sidebar`

---

## UI controls

### Hover actions

| Button | Where | What it does |
|---|---|---|
| **✎** | Category / Topic / Task / Step | Opens an input box to rename or edit |
| **✕** | Category / Topic / Task / Step | Deletes with a confirmation dialog |
| **↗** | Topic / Task / Step | Opens the YAML file at that exact line |

### Header buttons

| Button | Where | What it does |
|---|---|---|
| **+ Category** | Top header | Creates a new category folder |
| **⟳** | Top header | Manually refreshes the panel |
| **+ Topic** | Category row | Creates a new `.yaml` file in that category |
| **+ Task** | Topic row | Appends a new task to that topic file |
| **+ Step** | Task row | Appends a new step to that task |

Click any category, topic or task header to collapse or expand it.

---

## Git Deploy

The **Deploy** button at the bottom of the panel runs, in your workspace root:

```bash
git add -A
git commit -m "MyPlans: update tasks [YYYY-MM-DD HH:MM:SS]"
git push
```

The button is enabled only when the workspace is a Git repository with uncommitted changes.

**Requirements:**
- The workspace must be a Git repository (`git init` or cloned).
- A remote must be configured (`git remote add origin …`).
- Your credentials or SSH key must allow push access.

> **Note:** `git add -A` stages **every** change in the workspace, not only your YAML files. Use a separate folder or repository for your plans if you don't want code changes committed with them.

---

## Requirements

- VS Code **1.85** or later
- Git in `PATH` (for the Deploy feature)
- Node.js **18+** (development only)

## Known limitations

- Only `.yml` and `.yaml` files inside a top-level folder are shown; files at the workspace root are skipped.
- YAML files must use the `Task Name:` / `  - step` format; arbitrary YAML schemas are not supported.
- Deploy commits **all** changes in the workspace (see above).

<details>
<summary>Color theme reference (Monokai)</summary>

| Token | Hex | Usage |
|---|---|---|
| `--bg` | `#272822` | Main background |
| `--green` | `#a6e22e` | Progress bar, done tasks, deploy button |
| `--orange` | `#fd971f` | Category names, folder icon |
| `--blue` | `#66d9ef` | Topic names, edit button hover |
| `--yellow` | `#e6db74` | Task names, metric values |
| `--red` | `#f92672` | Error states, delete button hover |
| `--muted` | `#75715e` | Comments, secondary text, inactive icons |

</details>

---

## Contributing

Bug reports, ideas and pull requests are welcome.

1. Fork and clone the repository.
2. Run `npm install`.
3. Open the folder in VS Code and press `F5` to launch an Extension Development Host with MyPlans loaded.
4. Run `npm run package` to build a `.vsix`.

Please [open an issue](https://github.com/IG-onGit/MyPlans/issues) before starting on a large change.

---

## Support the project

MyPlans is free and open source. If it helps you, the easiest way to say thanks is to **[⭐ star the repository](https://github.com/IG-onGit/MyPlans)** and leave a rating on the **[Marketplace](https://marketplace.visualstudio.com/items?itemName=phpshift.myplans)**.

Website: [ig-ongit.github.io/MyPlans](https://ig-ongit.github.io/MyPlans/)

## License

[MIT](LICENSE)
