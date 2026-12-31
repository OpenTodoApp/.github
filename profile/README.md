<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenTodoApp/OpenTodo/main/brand/png/lockup-on-dark-852x192.png">
    <img src="https://raw.githubusercontent.com/OpenTodoApp/OpenTodo/main/brand/png/lockup-on-light-852x192.png" width="300" alt="OpenTodo">
  </picture>
</h1>

<p align="center"><strong>Plan your day without renting your to-do list.</strong><br>
A free, open-source task manager you run on your own server or have hosted for you. It works on your phone and your computer, even offline, shares lists with your family or your team, and keeps your data with you.</p>

<p align="center">
  <a href="https://demo.open-todo.app"><strong>Try the demo</strong></a> ·
  <a href="https://open-todo.app/get/"><strong>Get OpenTodo</strong></a> ·
  <a href="https://open-todo.app/docs/"><strong>Docs</strong></a> ·
  <a href="https://open-todo.app"><strong>Website</strong></a>
</p>

<p align="center">
  <a href="https://github.com/OpenTodoApp/OpenTodo/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/OpenTodoApp/OpenTodo?logo=github"></a>
  <a href="https://github.com/OpenTodoApp/OpenTodo/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/OpenTodoApp/OpenTodo?sort=semver"></a>
  <a href="https://github.com/OpenTodoApp/OpenTodo/blob/main/LICENSE"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/license-AGPL--3.0-blue"></a>
  <img alt="Works offline" src="https://img.shields.io/badge/works-offline-6366f1">
  <img alt="No telemetry" src="https://img.shields.io/badge/telemetry-none-64748b">
</p>

<p align="center">
  <a href="https://github.com/sponsors/pixari"><img alt="Sponsor on GitHub" src="https://img.shields.io/badge/GitHub%20Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
  <a href="https://buymeacoffee.com/pixari"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>
  <a href="https://discord.gg/mmSsuCRduD"><img alt="Join the Discord" src="https://img.shields.io/badge/Join%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/OpenTodoApp/OpenTodo/main/docs/screenshots/demo.gif" width="820" alt="Quick add in plain language with date, priority and project chips, a card moved across a project board, then a task added offline that syncs on reconnect">
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/opentodo/id6832200428"><img src="https://raw.githubusercontent.com/OpenTodoApp/OpenTodo/main/docs/images/badges/app-store.svg" height="40" alt="Download on the App Store"></a>
  <a href="https://play.google.com/store/apps/details?id=app.opentodo"><img src="https://raw.githubusercontent.com/OpenTodoApp/OpenTodo/main/docs/images/badges/google-play.svg" height="40" alt="Get it on Google Play"></a>
</p>

### What you get

- **Quick add the way you say it** (`Call Sarah next Wed 3pm #work p1`), voice, the share sheet, a browser extension and email
- **Today, Upcoming and a time-blocking calendar**, with two-way calendar sync over CalDAV
- **Projects as a list, a board or a timeline**, shared with your family or your team
- **Notes** beside your tasks: a Stream, voice notes, writing together, and any line becomes a task
- **Habits, goals and Focus** with Pomodoro and time tracking
- **Works offline** on every device and syncs when it is back; optional **end-to-end encryption**
- **Open standards**: a REST API, the `ot` CLI, CalDAV, webhooks and an MCP server for AI assistants
- **One small binary or container** with SQLite. No telemetry, no paid tier

```bash
docker run -d -p 8080:8080 -v opentodo-data:/data ghcr.io/opentodoapp/opentodo:stable
```

Open http://localhost:8080 and create your account. Hosted on [PikaPods](https://www.pikapods.com/apps/opentodo), or on Unraid, Home Assistant, Kubernetes and more: see the [self-hosting handbook](https://open-todo.app/docs/).

### The OpenTodo ecosystem

**[OpenTodo Family](https://github.com/OpenTodoApp/OpenTodoFamily)** is a simple app for the people you live with, on a workspace of your own OpenTodo server: what is yours today and what anyone could take, a shopping list sorted by aisle, shared or private lists, and a tablet in the kitchen that shows when a chore is done. Early work: [try the demo](https://demo-family.open-todo.app), where nothing leaves your browser.

**[OpenTodo Read](https://github.com/OpenTodoApp/OpenTodoRead)** is a reader for what you follow: feeds, blogs, newsletters and podcasts, fetched by your own server and read as a list or a newspaper. Five a day can be chosen for you, by what you usually open or by an AI you bring. With OpenTodo, what you put off to read can become a task. Early work too: [try the demo](https://demo-read.open-todo.app).

**[OpenTodo Wall](https://github.com/OpenTodoApp/OpenTodoWall)** is a wall for what belongs together: pictures, notes, links, colours and drawings side by side, and walls inside walls. With OpenTodo, a task can hang on a wall; with Read, so can what you kept. The newest of the four, with no release yet: [try the demo](https://demo-wall.open-todo.app).

### Companion apps

Made by people who use OpenTodo, on its API ([all community apps](https://open-todo.app/get/community/)):

- **[Dayline](https://open-todo.app/get/community/dayline/)**: a native task app for iPhone, Mac and Apple Watch
- **[DoFlow](https://open-todo.app/get/community/doflow/)**: a calm to-do list for Android, Wear OS and Windows
- **[Odot](https://open-todo.app/get/community/odot/)**: an offline-first Android app
- **[Buddy for OpenTodo](https://open-todo.app/get/community/buddy/)**: a keyboard-first desktop companion for macOS, Windows and Linux
- **[otclip](https://open-todo.app/get/community/otclip/)**: OpenTodo in your terminal

### Themes

Fourteen built-in themes from editor palettes such as Solarized, Gruvbox, Catppuccin, Nord and Dracula, a theme editor in Settings, and a **[gallery of community themes](https://open-todo.app/themes/)** you open in one click. Add yours in [OpenTodoApp/themes](https://github.com/OpenTodoApp/themes).

### Repositories

| Repository | What it is |
|---|---|
| [**OpenTodo**](https://github.com/OpenTodoApp/OpenTodo) | The app: Go server with SQLite, web app, iPhone and Android apps, `ot` CLI and browser extension |
| [OpenTodo Family](https://github.com/OpenTodoApp/OpenTodoFamily) | The app for the people you live with |
| [OpenTodo Read](https://github.com/OpenTodoApp/OpenTodoRead) | The reader for what you follow |
| [OpenTodo Wall](https://github.com/OpenTodoApp/OpenTodoWall) | The wall for what belongs together |
| [themes](https://github.com/OpenTodoApp/themes) | The community theme gallery |
| [OpenTodoWebsite](https://github.com/OpenTodoApp/OpenTodoWebsite) | [open-todo.app](https://open-todo.app) and its documentation |
| [OpenTodoFamilyWebsite](https://github.com/OpenTodoApp/OpenTodoFamilyWebsite) · [OpenTodoReadWebsite](https://github.com/OpenTodoApp/OpenTodoReadWebsite) | [family.open-todo.app](https://family.open-todo.app) and [read.open-todo.app](https://read.open-todo.app) |
| [obsidian-opentodo](https://github.com/OpenTodoApp/obsidian-opentodo) | The Obsidian plugin |
| [opentodo-homeassistant](https://github.com/OpenTodoApp/opentodo-homeassistant) · [add-ons](https://github.com/OpenTodoApp/opentodo-homeassistant-addons) | Home Assistant integration, and OpenTodo as a Home Assistant add-on |
| [n8n-nodes-opentodo](https://github.com/OpenTodoApp/n8n-nodes-opentodo) | n8n nodes and a signed webhook trigger |
| [opentodo-claude](https://github.com/OpenTodoApp/opentodo-claude) | Skills and the MCP server for Claude Code |
| [opentodo-runtipi](https://github.com/OpenTodoApp/opentodo-runtipi) · [opentodo-unraid](https://github.com/OpenTodoApp/opentodo-unraid) | App store templates for Runtipi and Unraid |

### Join us

**Come and say hello on [Discord](https://discord.gg/mmSsuCRduD)**: ask for help, show what you built and tell us what to make next. Bug reports and ideas go in [issues](https://github.com/OpenTodoApp/OpenTodo/issues) and [Discussions](https://github.com/OpenTodoApp/OpenTodo/discussions); code starts with [CONTRIBUTING.md](https://github.com/OpenTodoApp/OpenTodo/blob/main/CONTRIBUTING.md).

OpenTodo is free and made in the open. If it helps you, a ⭐ on [the main repository](https://github.com/OpenTodoApp/OpenTodo) helps other people find it, and either button keeps it going:

<p>
  <a href="https://github.com/sponsors/pixari"><img alt="Sponsor on GitHub" src="https://img.shields.io/badge/GitHub%20Sponsors-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white"></a>
  <a href="https://buymeacoffee.com/pixari"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>
</p>
