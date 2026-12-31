<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/banner-light.png">
  <img src="assets/readme/banner-light.png" alt="AlbertCode SWE Agent: the coding agent that proves its work" width="100%">
</picture>

<br>

<p>
<a href="https://github.com/huynvic/albertcode-swe-agent/releases/latest"><img src="https://img.shields.io/github/v/release/huynvic/albertcode-swe-agent?label=release&color=FF7A4D&style=for-the-badge" alt="Latest release"></a>
<a href="docs/installation.md"><img src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS%20%C2%B7%20Linux-1F2328?style=for-the-badge" alt="Windows, macOS and Linux"></a>
<a href="#benchmarks"><img src="https://img.shields.io/badge/HARD--51-39%2F51%20self--reported-FF7A4D?style=for-the-badge" alt="SWE-bench Pro HARD-51: 39 of 51, self-reported"></a>
<a href="https://github.com/huynvic/albertcode-swe-agent/actions/workflows/checks.yml"><img src="https://img.shields.io/github/actions/workflow/status/huynvic/albertcode-swe-agent/checks.yml?branch=main&label=checks&style=for-the-badge" alt="Checks"></a>
</p>

<h3>
<a href="#install">Install</a>
<span>&nbsp;·&nbsp;</span>
<a href="#quick-start">Quick start</a>
<span>&nbsp;·&nbsp;</span>
<a href="#how-it-works">How it works</a>
<span>&nbsp;·&nbsp;</span>
<a href="#documentation">Docs</a>
<span>&nbsp;·&nbsp;</span>
<a href="https://github.com/huynvic/albertcode-swe-agent/releases">Releases</a>
<span>&nbsp;·&nbsp;</span>
<a href="https://github.com/huynvic/albertcode-swe-agent/discussions">Community</a>
</h3>

<p><b>AlbertCode SWE</b> is an independent personal AI research and software engineering project created by Huy Nguyen in Australia, exploring autonomous coding agents, governed autonomy, software verification and human-in-the-loop artificial intelligence.</p>

<br>

<img src="assets/readme/screen-welcome.png" alt="The AlbertCode browser workspace's welcome screen: sessions in five projects down the side (portfolio, habit-tracker, weather-api, bakery-site and shop), the message box with its modes and model, where to pick up, the two human gates, and where to start." width="100%">

<sub>The AlbertCode browser workspace, in the Ember theme, with work under way in five projects.</sub>

</div>

<br>

## Contents

<table>
<tr>
<td valign="top" width="33%">

**Get started**<br>
[Install](#install)<br>
[Update and uninstall](#update-and-uninstall)<br>
[Quick start](#quick-start)

</td>
<td valign="top" width="33%">

**Learn**<br>
[See it in action](#see-it-in-action)<br>
[Why AlbertCode](#why-albertcode)<br>
[How it works](#how-it-works)<br>
[Using AlbertCode](#using-albertcode)<br>
[Models](#models)

</td>
<td valign="top" width="33%">

**Reference**<br>
[Troubleshooting](#troubleshooting)<br>
[Privacy and security](#privacy-and-security)<br>
[Benchmarks](#benchmarks)<br>
[Documentation](#documentation) · [FAQ](#faq)<br>
[Project Independence](#project-independence)

</td>
</tr>
</table>

<br>

## Install

One command installs AlbertCode for your user. Pick your system:

#### macOS and Linux &nbsp;<sub>Terminal</sub>

```bash
curl -fsSL https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.sh | sh
```

#### Windows &nbsp;<sub>PowerShell</sub>

```powershell
irm https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.ps1 | iex
```

The installer picks the build for your machine and verifies its SHA-256 checksum. It then shows
what it will do and asks `Proceed? [Y/N]` before it changes anything. It installs everything
AlbertCode needs, including Python, for your user only. No pip, virtual environments or PATH
editing. It takes a minute or two.

AlbertCode SWE is currently available without a platform access fee. Users independently configure
their preferred AI model providers through the Bring Your Own Key (BYOK) approach. Third-party
provider charges may apply.

By installing or using it, you agree to its [End User Licence Agreement](EULA.md). AI output can be
wrong: review and test every change before you accept it.

> [!TIP]
> When it finishes, **open a new terminal**, then check it:
>
> ```bash
> albertcode --version     # AlbertCode SWE Agent 1.42.2
> albertcode doctor        # which build tools AlbertCode can find
> ```

### Requirements

| | |
|---|---|
| **Windows** | Windows 10 or 11, x64 (the x64 build also runs on ARM PCs). PowerShell 5.1 or 7 |
| **macOS** | A current macOS, on Apple silicon or Intel |
| **Linux** | x86-64 with glibc: Ubuntu 20.04+, Debian 10+, Fedora, RHEL 8+, openSUSE, Arch. Not Alpine or other musl systems, and not ARM yet |
| **Disk** | About 1 GB free |
| **Network** | pypi.org and github.com while installing; your model provider while working |
| **Git** | Recommended. The installer offers to install it if it's missing |

You don't need Python: the installer uses your Python 3.12 if you have it, and otherwise downloads
one for AlbertCode alone.

### Step by step

<details>
<summary><b>macOS</b> &nbsp;·&nbsp; Terminal, or the downloadable <code>.zip</code></summary>

<br>

1. Open **Terminal** (Applications → Utilities, or press ⌘ Space and type *Terminal*).
2. Paste the macOS command above and press Return.
3. Read the plan, then type `Y`.
4. Close Terminal and open a new window, then run `albertcode --version`.

**Prefer a download?** From the [latest release](https://github.com/huynvic/albertcode-swe-agent/releases/latest),
take the `.zip` for your Mac: `macos-arm64` for Apple silicon (M1 and later), `macos-x86_64` for
Intel. Not sure which you have? Open the Apple menu → *About This Mac*. Open the zip, then double-click
the installer inside it.

> [!NOTE]
> The installers aren't code-signed yet, so the first time macOS says it can't verify the installer.
> Choose *Done*, open **System Settings → Privacy & Security**, click **Open Anyway**, then open the
> installer again. The one-line command above avoids this.

</details>

<details>
<summary><b>Windows</b> &nbsp;·&nbsp; PowerShell, or the downloadable <code>.cmd</code></summary>

<br>

1. Open **PowerShell**: press the Windows key, type *PowerShell*, and press Enter. You don't
   need "Run as administrator".
2. Paste the Windows command above and press Enter.
3. Read the plan, then type `Y`.
4. Close PowerShell and open a new window, then run `albertcode --version`.

**Prefer a download?** From the [latest release](https://github.com/huynvic/albertcode-swe-agent/releases/latest),
take `Install-AlbertCode-<version>-windows-x64.cmd` and double-click it.

> [!NOTE]
> The installers aren't code-signed yet, so SmartScreen may say it protected your PC. Choose
> *More info* → *Run anyway*. If your organisation blocks PowerShell scripts, use the downloaded
> `.cmd` installer instead.

</details>

<details>
<summary><b>Linux</b> &nbsp;·&nbsp; any terminal, or the downloadable <code>.sh</code></summary>

<br>

1. Open a terminal. Make sure `curl` is installed (`sudo apt install curl` on Ubuntu and Debian).
2. Paste the Linux command above and press Enter. Run it as yourself, not with `sudo`.
3. Read the plan, then type `Y`. It asks for your password only if it needs to install Git.
4. Open a new terminal, then run `albertcode --version`.

**Prefer a download?** From the [latest release](https://github.com/huynvic/albertcode-swe-agent/releases/latest),
take `Install-AlbertCode-<version>-linux-x86_64.sh` and run `bash Install-AlbertCode-<version>-linux-x86_64.sh`.

</details>

<details>
<summary><b>VS Code extension</b> and installer options</summary>

<br>

**VS Code extension.** Install AlbertCode itself first: the extension uses it. Then search the Extensions view
for **AlbertCode SWE Agent**: in VS Code it comes from the
[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=huynvic.albertcode), and in
Cursor, Windsurf and VSCodium from [Open VSX](https://open-vsx.org/extension/huynvic/albertcode). Each release
also carries the extension as `albertcode-<version>.vsix`, for *Extensions → … → Install from VSIX*. For Zed,
JetBrains IDEs and other editors, see [Other editors](docs/editors.md).

**Installer options:** `--check` only shows the plan, `--yes` installs without asking (for scripts and
CI), and `--version X.Y.Z` installs a specific release. On Windows, put options in
`ALBERTCODE_INSTALL_ARGS`, as in the uninstall command below. Manual checksum checks, proxies and
more are in [Installation](docs/installation.md).

</details>

<br>

## Update and uninstall

### Update

Run the install command again. It shows what will change, then replaces the old version.

**macOS and Linux** &nbsp;<sub>Terminal</sub>

```bash
curl -fsSL https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.sh | sh
```

**Windows** &nbsp;<sub>PowerShell</sub>

```powershell
irm https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.ps1 | iex
```

> [!IMPORTANT]
> Saved model keys are cleared the first time a new version starts, so after updating, reconnect
> with `/connect`.

### Uninstall

On any system (macOS, Linux and Windows). It needs nothing from the internet:

```bash
albertcode uninstall
```

<details>
<summary>Or with the install script</summary>

<br>

**macOS and Linux** &nbsp;<sub>Terminal</sub>

```bash
curl -fsSL https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.sh | sh -s -- --uninstall
```

**Windows** &nbsp;<sub>PowerShell</sub>

```powershell
$env:ALBERTCODE_INSTALL_ARGS = '--uninstall'; irm https://raw.githubusercontent.com/huynvic/albertcode-swe-agent/main/installer/install.ps1 | iex
```

</details>

Uninstalling lists what it will remove and asks first. Your settings are kept: with
`albertcode uninstall`, `--all` also removes your settings, saved keys and task history, and
`--check` only shows the plan.

<br>

## Quick start

```bash
cd your-project
albertcode
```

The first time, AlbertCode asks you to connect a model: paste an API key, or point it at a model
running on your machine. Then describe what you want:

```text
› The login endpoint returns 500 when the password is empty. Fix it and add a test.
```

AlbertCode reads the repository and proposes a plan. You approve the plan. It makes the change
in an isolated copy, runs your tests, reviews the result, and shows you the diff. You accept it,
and only then does the change reach your files.

> [!TIP]
> [Getting started](docs/getting-started.md) walks through a first task in about five minutes.

<br>

## See it in action

One workspace, several projects, each at a different step: a plan waiting for you, a change being built, a
finished change with its evidence, and the same tasks in the terminal. Every screen is from AlbertCode itself;
the model's answers were scripted for these pictures.

**Watch it work, in the browser**

<img src="assets/demo/albertcode-browser.gif" alt="A recording of the browser workspace: a request to fix a discount bug is typed, AlbertCode reads the project and proposes a plan, the plan is approved, the agent builds and tests the change step by step in an isolated copy, the diff of cart.py and the new test is opened, and the change is accepted into the files." width="100%">

<sub>Request, plan, build and test in an isolated copy, read the diff, accept. A little faster than life.</sub>

**And in the terminal**

<img src="assets/demo/albertcode-terminal.gif" alt="A recording of the terminal interface: the request is typed, the plan appears and is approved with one key, the agent works through its steps while the terminal shows each one, the change is ready with its test runs and reviews, its diff is read, and it is applied." width="100%">

<sub>The same gates from the keyboard: approve, watch it work, read the diff, apply.</sub>

<table>
<tr>
<td width="50%" valign="top">

**1 · You approve the plan**

<img src="assets/readme/screen-plan.png" alt="Approval gate 1 in the weather-api project: the plan to keep each city's forecast for ten minutes, with the files it will change, its three steps, how it will be tested, its security note, how to undo it and its medium risk, and buttons to reject it, read the whole plan, ask for changes, or approve and build." width="100%">

<sub>The goal, the files it will change, how, and the risk. Nothing is written yet.</sub>

</td>
<td width="50%" valign="top">

**2 · It builds in an isolated copy**

<img src="assets/readme/screen-working.png" alt="A change being built in the habit-tracker project: the steps it has taken so far, checking what the tests cover and writing the change, and the step under way, with how long it has taken." width="100%">

<sub>Step by step, in a copy of your repository. Watch, or carry on elsewhere.</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**3 · It shows you the exact diff**

<img src="assets/readme/screen-diff.png" alt="The diff of a finished change in the inspector, beside the conversation: the new tests/test_checkout.py and the one-line fix in cart.py, both still in the task's isolated copy, with the task ready to accept." width="100%">

<sub>Built in an isolated copy of your repository, never in your working tree.</sub>

</td>
<td width="50%" valign="top">

**4 · With the evidence**

<img src="assets/readme/screen-evidence.png" alt="The task in the inspector's Task tab: what was asked, its lane, model and task, the approved plan, and every step it took, beside the finished change waiting for you to accept." width="100%">

<sub>Your own tests, independent reviews and safety checks, all recorded.</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**5 · You accept it**

<img src="assets/readme/screen-outcome.png" alt="Approval gate 2: the change is ready to accept, with its two changed files, the ten steps it took, including running the tests and the project's checks and the quality review, and buttons to reject it, discard it, ask for changes, view the diff or accept it into your files." width="100%">

<sub>Built and checked in an isolated copy. Your files are untouched until you accept.</sub>

</td>
<td width="50%" valign="top">

**6 · In your terminal, too**

<img src="assets/readme/screen-terminal.png" alt="The bakery-site task in the terminal: implementation complete and waiting for you, the security and quality reviews approved, the two changed files, a summary, the steps it took, and the choice to apply, read the diff, revise, discard or reject." width="100%">

<sub>The same gates in the terminal (<code>albertcode</code>). Your repository stays unchanged until you apply.</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**The agent at work, in the terminal**

<img src="assets/readme/screen-terminal-working.png" alt="The agent at work in the terminal, in the cart-service project: implementation in progress, the steps done so far ticked off, and the one under way, editing cart.py, with the time it has taken." width="100%">

<sub>Every step as it happens, and Esc to stop it.</sub>

</td>
<td width="50%" valign="top">

**The diff, in the terminal**

<img src="assets/readme/screen-terminal-diff.png" alt="The bakery-site change's diff in the terminal, in the task's isolated copy: the opening-hours section added to index.html, and its styles added to styles.css." width="100%">

<sub>Read the change file by file before deciding.</sub>

</td>
</tr>
</table>


<br>

## Why AlbertCode

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/readme/icon-approval.svg" width="32" height="32" alt=""><br>
<b>Approval built in</b><br>
<sub>Two clear decision points, so nothing reaches your repository by surprise.</sub>
</td>
<td width="50%" valign="top">
<img src="assets/readme/icon-proven.svg" width="32" height="32" alt=""><br>
<b>Changes are proven, not just written</b><br>
<sub>AlbertCode runs your own toolchain (pytest, npm scripts, <code>go test</code>, cargo, Maven, Gradle, <code>dotnet</code>) and shows what passed and what didn't.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/readme/icon-isolated.svg" width="32" height="32" alt=""><br>
<b>Choose your pace</b><br>
<sub><i>Governed</i> for changes you care about, <i>direct</i> to work in your files with a prompt before each write (or none, with <i>auto</i>), and <i>ask</i> to explore a codebase without changing anything.</sub>
</td>
<td width="50%" valign="top">
<img src="assets/readme/icon-models.svg" width="32" height="32" alt=""><br>
<b>Any model</b><br>
<sub>Connect a hosted provider or a local model, and switch at any time.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/readme/icon-interfaces.svg" width="32" height="32" alt=""><br>
<b>Wherever you work</b><br>
<sub>Terminal (<code>albertcode</code>), browser (<code>albertcode web</code>), VS Code, and Zed, JetBrains IDEs and other editors (<code>albertcode acp</code>), all driving the same local service.</sub>
</td>
<td width="50%" valign="top">
<img src="assets/readme/icon-private.svg" width="32" height="32" alt=""><br>
<b>Private by default</b><br>
<sub>It runs on your machine, with no account. Your code goes only to the model you choose.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/readme/icon-record.svg" width="32" height="32" alt=""><br>
<b>A record of every change</b><br>
<sub>Each task keeps its plan, test results, review and diff together, in a tamper-evident log you can export.</sub>
</td>
<td width="50%" valign="top">
<img src="assets/readme/icon-extend.svg" width="32" height="32" alt=""><br>
<b>Extensible</b><br>
<sub><a href="docs/extending.md#mcp-servers">MCP servers</a>, plus <a href="docs/extending.md">custom commands and agents</a> written as Markdown files.</sub>
</td>
</tr>
</table>

<br>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/flow-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme/flow-light.png">
  <img src="assets/readme/flow-light.png" alt="Five steps: Plan, Approve (you decide), Build, Verify, Accept (you decide)" width="100%">
</picture>

| | Step | What you see |
|:-:|---|---|
| **1** | **Plan** | The goal, the files it expects to touch, the test plan and the risk. Nothing is written yet. |
| **2** | **Approve** &nbsp;<sub>you decide</sub> | You accept the plan, or reject it and rephrase. |
| **3** | **Build** | The change is made in an isolated copy of your repository, never in your working tree. |
| **4** | **Verify** | Your project's own tests and checks run, and the change is reviewed. |
| **5** | **Accept** &nbsp;<sub>you decide</sub> | You read the diff and the results, then apply it, or discard it. |

> [!NOTE]
> If you edited a file the change also touches, acceptance is refused rather than overwriting your
> work. Accepted changes are ordinary edits: commit them, or undo them, with Git.

<br>

## Using AlbertCode

### One agent, wherever you work

They all use the same local service, so a task started in one can be followed in another. The
terminal, the browser and the editors that speak the Agent Client Protocol also share their sessions:
one started in any of them is in the others at once.

| Interface | Start it | Good for |
|---|---|---|
| **Terminal** | `albertcode` in your project folder | Working where you already are: your sessions, the conversation with its gates, and every list on one screen. `albertcode classic` opens the classic terminal |
| **Browser** | `albertcode web` | Reading plans and diffs side by side, with your files, your app, its tests and a shell beside the conversation |
| **VS Code** | The AlbertCode panel, or right-click a folder → *Open Here* | Staying in your editor. The same extension runs in Cursor, Windsurf and VSCodium |
| **Zed, JetBrains IDEs, Neovim, Emacs** | Add AlbertCode as an agent: the editor runs `albertcode acp` | Staying in your editor, with the gates as its own questions and the change as its own diff |

See [Terminal](docs/terminal.md), [Browser interface](docs/browser.md) and [Other editors](docs/editors.md).

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/readme/screen-terminal-home.png" alt="The terminal's welcome: AlbertCode SWE Agent, the project folder and the model, the commands to start with, and the message box." width="100%">

<sub>The terminal, <code>albertcode</code>, in your project folder.</sub>

</td>
<td width="50%" valign="top">

<img src="assets/readme/screen-terminal-sessions.png" alt="Every session in the terminal: five sessions across five projects, each with its state, when it was last active and its folder." width="100%">

<sub>Every session, in every project, shared with the browser (<kbd>Ctrl</kbd> <kbd>X</kbd> <kbd>L</kbd>).</sub>

</td>
</tr>
</table>

### Three modes

Switch with `/mode`, or use one for a single request with `/plan` or `/do`.

| Mode | What happens | Use it for |
|---|---|---|
| **Governed** <sub>default</sub> | You approve a plan; it works in an isolated copy, runs your tests and reviews the result; you approve the diff | Changes you care about |
| **Direct** | It works in your files, asking before each write, or applying writes as they come with `auto`. Needs Git | Quick changes you're watching |
| **Ask** | It answers questions and changes nothing | Understanding a codebase |

### Everyday commands

Type `/help` for all of them.

| Command | What it does |
|---|---|
| `/connect` | Connect a model provider: its key, or the address of a local model |
| `/model` | Choose a model |
| `/plan <request>` | Start a governed change |
| `/attach <paths>` | Give it files or screenshots |
| `/tasks` | Every task by where it stands; open one to answer its gate |
| `/test` | Browser tests for your app: write them, install what they need, run them |
| `/status` | The service, the engine and what is connected |
| `/exit` | Leave. Sessions and runs keep going; `albertcode stop` stops the service |

<img src="assets/readme/screen-commands.png" alt="Typing / in the browser's message box: the commands, /plan, /do, /direct auto, /new, /model, /mode, /agent and /connect, each with what it does." width="100%">

<sub>Type <code>/</code> for every command, in the browser and the terminal.</sub>

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/readme/screen-themes.png" alt="Settings, General: the themes, Match the system, Nebula, Aurora, Ember (chosen), Ember light, Slate and High contrast, shared with the terminal; where new sessions work and how they start; and the speed, fast, balanced or thorough." width="100%">

<sub>Settings: six themes, shared with the terminal, and how hard the model thinks.</sub>

</td>
<td width="50%" valign="top">

<img src="assets/readme/screen-connectors.png" alt="Settings, MCP servers: none added yet, and 88 connectors ready to add in a click, such as Git, Filesystem, GitLab, Serena, Linear and Notion, with Add MCP servers." width="100%">

<sub>MCP servers: connectors ready to add in a click. See <a href="docs/mcp.md">MCP servers</a>.</sub>

</td>
</tr>
</table>

`albertcode models test` checks that a model can drive AlbertCode. Every step is also a subcommand
(`albertcode create`, `approve`, `diff`, `accept`), and `albertcode run` sends one request without
the interface, so AlbertCode fits scripts and CI. See [Using AlbertCode](docs/usage.md).

### Files panel

In the browser (`albertcode web`), the inspector's **Files** tab shows the repository's files beside
the conversation; click a file to read it. Make a new file or folder, rename, duplicate, copy, cut and paste, copy a path, or move
something to the Trash, from the toolbar, the ⋯ menu on each row, a right-click, or the keyboard.

<img src="assets/readme/screen-files.png" alt="The inspector's Files tab beside the conversation: cart.py from the shop repository open, with the accepted change, the percentage divided by 100, on its last line." width="100%">

| Shortcut | What it does |
|---|---|
| <kbd>F2</kbd> | Rename |
| <kbd>Delete</kbd> (<kbd>⌘</kbd> <kbd>⌫</kbd> on a Mac) | Move to the Trash, after you confirm |
| <kbd>Ctrl</kbd>/<kbd>⌘</kbd> <kbd>C</kbd>, <kbd>X</kbd>, <kbd>V</kbd> | Copy, cut, paste into the selected folder |
| Arrow keys, <kbd>Enter</kbd> | Move around, open a folder or file |

> [!NOTE]
> The panel only works inside the open repository and never through a link. Git's own folder is
> hidden, and files that look like they hold secrets, such as `.env` or keys, are shown with a lock
> and never opened or changed. Nothing is overwritten, and anything you delete can be restored from
> the Trash or Recycle Bin.

### Terminal

**Terminal** in the **Project** menu (or <kbd>Ctrl</kbd> <kbd>`</kbd>) opens a real shell under the
conversation: zsh or bash on macOS and Linux, PowerShell on Windows, in the open repository. Drag
its top edge to make it taller; AlbertCode remembers the height. Open more as tabs, and hide it
whenever you like: your shells keep running, even across a page reload. Colours, clickable links, full-screen programs, and copy and paste all work
as in your own terminal, in light and dark. Run your project's tests and other checks here.

<img src="assets/readme/screen-shell.png" alt="The terminal under the conversation: a bash tab in the shop repository showing the last commit, git status with the two files the accepted change wrote, and a test run with 4 passed." width="100%">

| Shortcut | What it does |
|---|---|
| <kbd>Ctrl</kbd> <kbd>`</kbd> | Show or hide the terminal |
| <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>`</kbd> | New terminal tab |
| <kbd>Ctrl</kbd> <kbd>C</kbd> | Copy the selection, or interrupt when nothing is selected (<kbd>⌘</kbd> <kbd>C</kbd> on a Mac) |
| <kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>C</kbd> / <kbd>V</kbd> | Copy, paste (<kbd>⌘</kbd> <kbd>C</kbd> / <kbd>V</kbd> on a Mac) |

> [!IMPORTANT]
> The terminal is off until you turn it on, and the panel explains what it allows first: what you
> type runs on your computer as you, outside the limits AlbertCode puts on the agent. Only your own
> AlbertCode page can connect to it, and a shared AlbertCode server never offers it. Opening and
> closing a shell are recorded in the evidence ledger; what you type is not. Turn it off at any
> time from the panel's ⋯ menu.

### Preview

**Run the app**, in the **Project** menu (or `/preview`), starts your app if it is not running and
shows it in the inspector's **App** tab, beside the conversation. If the project has no dev script,
it asks for the start command once. Before the app starts,
AlbertCode checks its port: when something else is using it, the app gets the next free one, so it
never shows another project's app. Switch between desktop, tablet
and phone widths, restart or stop it, and open its logs. The status line says whether the app is
answering and how (`Running · localhost:5173 · 200 · 12 ms`). When something is wrong it says so
above the app: it did not start, it stopped, it answers with an error page, or its own output
reports an error now. **Ask Albert to fix** puts the error into the chat for you to send.

<img src="assets/readme/screen-preview.png" alt="The inspector's App tab beside the conversation: the bakery's page running at localhost:3000 and answering 200, with buttons for desktop, tablet and phone widths, Edit, Logs, Restart and Stop." width="100%">

#### Edit by clicking

Turn on **Edit** in the **App** tab and click anything in your app: a heading, a button, a card.
Change its text, text colour, background, size, weight, alignment, padding or corners, and you see
the change at once. Nothing is saved yet.

**Review change** finds where it comes from in your code. When there is exactly one safe place (the
text is written once, or the style comes from one CSS rule), it shows the diff, and **Apply
change** writes exactly that; your app reloads with it. When there is not (the text is built from
data, it appears in several places, or it is styled with utility classes), AlbertCode says why, and
**Ask Albert** makes the change as a normal task, with the plan and diff for you to approve.

Pictures and videos too: click one, or a section with a background picture, then **Replace
picture…** or **Replace video…**, or drop a file on the panel. The app shows it at once, and
**Review change** names the file it adds and the one line of code that changes. Click anything
else, and **Add a picture or video…** puts your file in the project and asks Albert to place it.
Files are checked by what they are (pictures up to 20 MB, videos up to 95 MB) and wait outside your
project until **Apply change**. See [Pictures and videos](docs/preview-and-tests.md#pictures-and-videos).

<img src="assets/readme/screen-visual.png" alt="Editing the app in the App tab: the Order for pickup button is selected and its text changed to Order today's bread; the review has found where it comes from, index.html line 14, and shows the diff, with buttons to ask Albert instead or apply the change." width="100%">

> [!NOTE]
> Direct edits work for React with TypeScript, Next.js, Vite with React, and plain HTML, CSS and
> JavaScript. For other stacks, Albert makes every change. Apply only writes if the files are
> unchanged since you reviewed them, and each change is recorded in the evidence ledger.

### Task board

**Tasks…**, in the **Evidence** menu (or `/tasks`), shows every task on a board, in columns for where each
one stands: Planned, Active, Blocked, Verifying and Completed. Each card shows how far it has come, what it is
waiting for ("Plan waiting for you", "Diff waiting for you"), its checks and files, and why it
failed if it did. Open a card to pick the task up where it is. **List** shows the same tasks as a
searchable list.

<img src="assets/readme/screen-board.png" alt="The task board across five projects: a contact form being planned, a streak counter being built, a plan and a diff waiting for you, and a finished fix with its two checks passed." width="100%">

### Browser tests

The inspector's **Tests** tab (**Browser tests** in the **Project** menu, or `/test`) checks your app the way a person uses it: pages, forms, saved data and
sign-in. The tests are Playwright files in your repository's `e2e/` folder, so you can read them,
change them, run them yourself with `npx playwright test`, and commit them.

1. **Write browser tests** asks Albert for them as a normal task: you approve the plan and the diff.
2. **Install** adds the test runner with your project's package manager.
3. **Run tests** starts the app if needed, runs every test in a browser, and shows what passed and
   what failed. A failure comes with its error, the line in the test, a screenshot and a trace,
   and **Fix with Albert** starts a task with all of that in it.

<img src="assets/readme/screen-tests.png" alt="The inspector's Tests tab beside the conversation: three tests passed, one failed and one was skipped. The failure, [R3] the opening hours are on the home page, shows its error, the screenshot taken when it failed, and buttons to fix it with Albert, open the test, download the trace or run it again." width="100%">

> [!NOTE]
> AlbertCode uses a Chrome, Edge or Chromium that is already on your computer. Only if there is
> none does it offer to download Playwright's Chromium (about 150 MB), and only when you ask.
> Results come from Playwright's own report: a run that leaves no report is shown as not having
> run, never as a pass.

### Requirements

**Requirements…**, in the **Evidence** menu (or `/requirements`), turns your specification into a checklist and shows where each
item stands. Paste the specification and your model drafts one requirement per behaviour; edit
the list and save it. It is kept in your repository as `.albertcode/requirements.json`, numbered
R1, R2 and so on, beside the code it describes.

Each requirement's status is worked out from evidence, never guessed:

| Status | When |
|---|---|
| **Complete** | It has browser tests, and all of them passed in the latest run |
| **Partial** | Some of its tests passed, or it was built but no test checks it yet |
| **Failed** | One of its tests failed, or the task that built it failed |
| **Missing** | Nothing has built it, and no test has passed for it |

Each row says why, lists the browser tests behind it with how each one ended, and offers the next
step: **Build it**, **Prove it** or **Fix it**, which put the request in the message box for you to
send. What Albert makes links back by itself: a browser test titled `[R3] …` checks R3.

<img src="assets/readme/screen-requirements.png" alt="The Requirements dialog: two complete, one partial, one missing and one failed, each requirement with its status, the reason, the browser tests behind it and how each ended, and the next step: Fix it, Prove it or Build it." width="100%">

### Architecture

**Architecture…**, in the **Project** menu (or `/architecture`), shows what your app is made of and how the parts connect, from
its own files, in three columns: what people use (frontends and web pages), what runs (API servers
and background jobs), and what it relies on (databases, caches, sign-in, queues, file storage and
outside services such as payments or email).

Nothing is guessed. Every box comes from a file that declares it (`package.json`,
`pyproject.toml`, `requirements.txt`, `go.mod`, `docker-compose.yml`, or the names in
`.env.example`), and a connection is listed only where a file shows it. Each part says what it is
built with, where it lives, and how many routes, pages and data models it has; **How it was found**
opens to the files behind it, **How they connect** lists each connection and what shows it, and
**Read it again** reads the repository afresh.


<br>

## Models

| Provider | Connect with |
|---|---|
| Major hosted model providers, and Kimi | An API key |
| OpenRouter | An API key: many vendors' models through one account |
| Hugging Face | A token, for open-weight models |
| Any compatible API service | Its address, and a key if it needs one |
| Your own machine | Ollama, LM Studio, vLLM or another local model server |

AlbertCode checks a key or address works before saving it. The model must support tool calling;
`/test` checks one in a single request. More in [Models](docs/models.md).

<br>

## Troubleshooting

<details>
<summary><b>Installing</b> &nbsp;·&nbsp; command not found, macOS and Windows warnings, Linux, networks</summary>

<br>

| Problem | Fix |
|---|---|
| `albertcode: command not found` right after installing | Open a new terminal. The installer added the command to your PATH, and only new terminals see it |
| **macOS:** "could not be executed because you do not have appropriate access privileges" | The browser saved the installer without permission to run. Download the `.zip` for your Mac instead, or run `bash ~/Downloads/Install-AlbertCode-<version>-macos-arm64.command` in Terminal (`x86_64` on Intel) |
| **macOS:** "Apple could not verify…" or "unidentified developer" | Open **System Settings → Privacy & Security**, click **Open Anyway**, and open the installer again. Or use the one-line command |
| **Windows:** "Windows protected your PC" | Choose *More info* → *Run anyway* |
| **Windows:** PowerShell refuses to run the command | Your organisation may block scripts. Download the `.cmd` installer from the release and double-click it instead |
| **Windows:** "failed to remove directory …\Scripts: Access is denied (os error 5)" | AlbertCode was still open somewhere, and Windows does not let a running program's files be replaced. Installers from 1.42.2 close it for you after asking. With an older one, close every terminal and VS Code window using AlbertCode (or run `albertcode stop`), then run the installer again |
| **Linux:** the installer refuses to run under `sudo` | Run it as yourself. It installs for your user, and asks for `sudo` only if Git is missing |
| **Linux:** "the release has no installer for Linux on … processors" | Only x86-64 is supported for now, not ARM |
| **Linux:** the install fails on Alpine or another musl-based system | Not supported: AlbertCode needs a glibc-based distribution such as Ubuntu, Debian or Fedora |
| pypi.org can't be reached | Check your connection. Behind a proxy, set `HTTPS_PROXY` and run the command again |
| `invalid peer certificate` or `UnknownIssuer` | Your network inspects encrypted traffic. Current installers retry with your computer's certificates; if that fails, set `UV_NATIVE_TLS=1` and run again |
| "the package inside it is damaged" | The download was cut short or altered. Download it again |

Every installer run writes a log: `~/.local/share/albertcode-installer/install.log` on macOS and
Linux, `%LOCALAPPDATA%\AlbertCode\install.log` on Windows.

</details>

<details>
<summary><b>Running</b> &nbsp;·&nbsp; model connection, tests, browser sign-in, VS Code, stuck tasks</summary>

<br>

| Problem | Fix |
|---|---|
| "No model is connected" | Run `/connect`, or choose **Connect a provider** in the browser or VS Code |
| After updating, your model is no longer connected | Saved keys are cleared when a new version first starts. Run `/connect` again |
| A model connects but tasks stall or fail early | The model may not handle tool calling well. Run `albertcode models test`, and see [Models](docs/models.md#what-a-model-needs) |
| Tests don't run, or use the wrong tool | Run `albertcode doctor` to see which build tools AlbertCode finds, then install or add the missing one to your PATH |
| The browser page says to open AlbertCode from your terminal | Run `albertcode web`. It signs your browser in |
| **macOS:** "New folder" says the folder is read-only | You are at the top of the disk ("This computer") or in a system folder. Choose **Home** or **Documents** in the picker and make the folder there |
| VS Code can't reach AlbertCode | Run `albertcode` once in a terminal to start the service, then reload the VS Code window |
| The preview says "localhost refused to connect" but the app opens in its own tab | Update to 1.42.1 or later: apps that forbid being shown inside another page now show in the preview too |
| The app starts on a different port than usual | Its usual port was busy, so AlbertCode gave it a free one. The status line shows where it is; nothing else using the usual port is touched |
| Accepting a change is refused | You edited a file the change also touches. Look at your edits, then run the task again |
| Everything seems stuck | Run `albertcode stop`, then `albertcode` again |

</details>

> [!TIP]
> Still stuck? [Open an issue](https://github.com/huynvic/albertcode-swe-agent/issues/new/choose) with
> what you ran, what you expected and what happened, plus `albertcode --version` and your operating
> system. More fixes are in [Troubleshooting](docs/troubleshooting.md).

> [!CAUTION]
> Never include keys, tokens or private code in an issue.

<br>

## Privacy and security

<table>
<tr>
<td width="50%" valign="top">

**Your code** goes to the model provider you choose, and to any MCP servers you add. With a local
model and no outside servers, it stays on your machine.

**No account.** AlbertCode sends only an anonymous usage count, with no ID and nothing about you or
your code, and `albertcode telemetry off` stops it. See [Privacy](PRIVACY.md#anonymous-usage-counts).

</td>
<td width="50%" valign="top">

**Saved keys** are kept by your system's own protection (the macOS Keychain, Windows data
protection or your Linux keyring), and are never given to the commands AlbertCode runs.

**Only AlbertCode itself** can use the service it runs on your computer.

</td>
</tr>
</table>

See the [security model](docs/security.md) and [PRIVACY.md](PRIVACY.md). To report a
vulnerability, follow [SECURITY.md](SECURITY.md). AI output can be wrong: the
[Disclaimer](DISCLAIMER.md) says what AlbertCode can and cannot promise.

### Responsible use

AlbertCode SWE is intended for use with information and systems that users are authorised to access.
Users are responsible for complying with applicable privacy, security, intellectual property and
organisational requirements.

Users should avoid processing confidential, classified, restricted or sensitive information without
appropriate authorisation, safeguards and approved infrastructure.

Commands you approve, and your project's own tests and builds, run with your permissions: the
isolated copy keeps changes away from your files, but it isn't a sandbox. See
[Limitations](docs/security.md#limitations).

<br>

## Benchmarks

<table>
<tr>
<td align="center" width="34%">
<h1>39 / 51</h1>
<sub>resolved &nbsp;·&nbsp; 76%</sub>
</td>
<td valign="top">

**[SWE-bench Pro HARD-51](benchmarks/results/swe-bench-pro-hard51-2026-09-frontier-model/REPORT.md)**<br>
Model: a frontier hosted model<br>
One attempt per task, up to 50 minutes each, no human help<br>
Held out from all development: **14 of 22** resolved

</td>
</tr>
</table>

SWE-bench Pro is Scale AI's benchmark of real software-engineering work: issues and features in
professional open-source projects, judged by each project's own hidden tests. HARD-51 is its
hardest part, the tasks that at least two of five frontier model families failed.

> [!NOTE]
> **Self-reported.** We ran and graded this ourselves; it hasn't been independently verified. The
> [report](benchmarks/results/swe-bench-pro-hard51-2026-09-frontier-model/REPORT.md) gives the
> method, every task's outcome and the limitations.

<br>

## Documentation

The full guide covers every command, page and button, with examples. It is also inside AlbertCode,
offline: **Help → Search the guide…** in the browser, or `/docs` in the terminal.

| Guide | What's in it |
|---|---|
| [**Getting started**](docs/getting-started.md) | Install, connect a model, and complete a first task |
| [**How AlbertCode works**](docs/how-it-works.md) | The service, the modes, a change's two approvals, tasks, sessions and evidence |
| [**Chatting with Albert**](docs/chat.md) | Asking, changing, approving, sessions, chats grouped by topic, attachments |
| [**Using AlbertCode**](docs/usage.md) | The short version of everything, with links |
| [**Terminal**](docs/terminal.md) | The full-screen interface and the classic terminal: every option, slash command and subcommand, scripting, environment variables |
| [**Browser interface**](docs/browser.md) | The workspace, its menus and inspector, the command palette, every shortcut, Files and Terminal |
| [**VS Code**](docs/vscode.md) | The extension, its panel, every command and setting |
| [**Other editors**](docs/editors.md) | Cursor, Windsurf and VSCodium; Zed, JetBrains IDEs, Neovim, Emacs and others through the Agent Client Protocol |
| [**Models**](docs/models.md) | Providers, local models, and what a model needs |
| [**Architecture**](docs/architecture.md) | What a repository is made of, read from its own files |
| [**Requirements**](docs/requirements.md) | What the app must do, as a checklist backed by evidence |
| [**Preview and browser tests**](docs/preview-and-tests.md) | Run the app beside the chat, edit it by clicking, test it in a real browser |
| [**Tasks and evidence**](docs/tasks-and-evidence.md) | The task board, a task's evidence, the evidence ledger and compliance exports |
| [**The contract**](docs/contract.md) | What AlbertCode may do in a repository |
| [**Extending**](docs/extending.md) | Custom commands, custom agents, saved tools and skills |
| [**MCP servers**](docs/mcp.md) | Connectors, adding servers, sign-in, prompts and resources |
| [**Plugins**](docs/plugins.md) | Installing, updating and making plugins |
| [**Installation**](docs/installation.md) | Options, updating, uninstalling and requirements |
| [**Security model**](docs/security.md) | How your keys, code and data are protected |
| [**Troubleshooting**](docs/troubleshooting.md) | Fixes for common problems |
| [**FAQ**](docs/faq.md) | Short answers |
| [**Glossary**](docs/glossary.md) | Every term, in one place |

<br>

## FAQ

<details>
<summary><b>How is AlbertCode different from other coding agents?</b></summary>

<br>

Many agents edit your working tree as they go, and leave you to work out whether the result is
right. AlbertCode builds the change in an isolated copy. It runs your own tests, reviews the
change, and brings you a diff with the evidence, and you decide whether it lands. When you want
speed instead, direct mode skips the ceremony.

</details>

<details>
<summary><b>Is AlbertCode open source?</b></summary>

<br>

No. AlbertCode SWE Agent is proprietary software. This repository is open: its documentation,
installer, examples and benchmark methodology welcome contributions. See
[the FAQ](docs/faq.md#is-albertcode-open-source).

</details>

<details>
<summary><b>Does it cost anything?</b></summary>

<br>

AlbertCode SWE is currently available without a platform access fee. Users independently configure
their preferred AI model providers through the Bring Your Own Key (BYOK) approach. Third-party
provider charges may apply.

You can also use a local model, and the [End User Licence Agreement](EULA.md) covers use at work.

</details>

<br>

## Community

| | |
|---|---|
| **Questions and ideas** | [Discussions](https://github.com/huynvic/albertcode-swe-agent/discussions) |
| **Bugs and feature requests** | [Issues](https://github.com/huynvic/albertcode-swe-agent/issues/new/choose) |
| **What's coming** | The [roadmap](ROADMAP.md) and the [changelog](CHANGELOG.md) |
| **Contributing** | Docs, examples, the installer and integrations. See [CONTRIBUTING.md](CONTRIBUTING.md) |

<div align="center">

<br>

**If AlbertCode saves you time, a ⭐ helps other developers find it.**

</div>

<br>

## Project Independence

AlbertCode SWE is an independent personal project developed by Huy Nguyen in his private capacity.

Development is undertaken during personal time, using personally owned equipment and privately
funded resources.

The project is pursued as a personal interest in artificial intelligence, software engineering,
independent research, technical experimentation and knowledge sharing.

AlbertCode SWE is developed independently of the creator's professional employment. It does not
represent the views, policies, activities or official position of any employer, government agency or
institution.

No employer or institutional affiliation, endorsement, sponsorship or authorisation is expressed or
implied.

All published technical findings, implementations, experiments and evaluations are attributable to
the individual creator unless otherwise acknowledged.

<br>

## License

AlbertCode SWE Agent is proprietary software, currently available without a platform access fee under
its [End User Licence Agreement](EULA.md). By installing or using it, you agree to that agreement. See
also the [Disclaimer](DISCLAIMER.md) and the [Privacy notice](PRIVACY.md). It
isn't covered by the licences in this repository: code in this repository is
[Apache-2.0](LICENSE), and its documentation is
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSING.md](LICENSING.md).

<div align="center">
<br>
<img src="assets/logo/albertcode-logo.png" alt="AlbertCode" width="40" height="40">
</div>
