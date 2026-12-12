Northstar Web Browser is a minimalist web browser written in C, started in 2026. Its engine targets practical HTML5, modern CSS and JavaScript compatibility without embedding Gecko, WebKit, Blink or another browser engine. It is licensed under GPL-3.0-or-later.

This wiki holds platform notes and background that do not belong in the source tree. The reference documentation lives in the repository's [docs/](https://github.com/nordstjernen-web/northstar-web-browser/tree/main/docs) directory and is linked below.

## At a glance

* **One process, one page per window.** No tabs and no renderer processes. The GTK 4 shell runs on the main thread and the page engine on its own thread, so a slow page does not freeze the window.
* **Its own engine.** HTML and CSS parsing by lexbor, the cascade and layout by Northstar itself, JavaScript on QuickJS, WebAssembly on WAMR, images through Wuffs. About 238,000 lines of original C.
* **Sandboxed on Linux.** A Landlock filesystem sandbox and a default-deny seccomp syscall filter, in both windowed and headless mode. There is no JIT.
* **Quiet.** No telemetry and no update pings. A build from source contacts no service on its own.
* **Scriptable.** A headless mode dumps text, DOM, layout, PNG or PDF, which is also how the web-platform-tests are run.

## Wiki pages

* [Northstar Browser on Alpine Linux](Northstar-Browser-on-Alpine-Linux): packaging status, building from source, running it on a desktop or in VirtualBox, and the musl-specific notes.

## Getting Northstar

| Platform | How |
|----------|-----|
| Linux | The x86_64 AppImage on the [releases page](https://github.com/nordstjernen-web/northstar-web-browser/releases/latest), or build from source; see [building.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/building.md). Arch has its own page, [Arch.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/Arch.md), and Alpine is covered [in this wiki](Northstar-Browser-on-Alpine-Linux). |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9p39zb79jv0t). |
| macOS, BSDs | Build from source; see [building.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/building.md). |
| npm | `npm install -g northstar-browser` builds the release from source on your machine; see [npm.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/npm.md). |

Linux is the primary platform. A build needs meson, ninja and a C compiler; no C++ compiler is required.

## Documentation in the repository

| Document | What it covers |
|----------|----------------|
| [README](https://github.com/nordstjernen-web/northstar-web-browser#readme) | Overview, feature list, what this edition includes and leaves out |
| [building.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/building.md) | Dependencies per distribution, build options, running and testing |
| [architecture.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/architecture.md) | How the shell, the engine thread and the subprojects fit together |
| [security-model.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/security-model.md) | The sandbox and isolation posture per mode, and the known gaps |
| [compliance.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/compliance.md) | web-platform-tests scores per area |
| [webgl.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/webgl.md) | WebGL 1 and 2 support and how to turn it off |
| [quickjs.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/quickjs.md), [js-engine-comparison.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/js-engine-comparison.md) | The JavaScript engine and the alternatives that were measured |
| [vscode.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/docs/vscode.md) | Building and debugging from VS Code |
| [Changelog](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/Changelog.md) | What changed in each release |

## The three browser variants

Northstar is one of three browsers developed side by side, to test and compare approaches:

* **[Northstar Web Browser](https://github.com/nordstjernen-web/northstar-web-browser)** (this project): the minimalist, single-process, GPL-only edition, more about research into browser technology.
* **[Nordstjernen Sol](https://github.com/nordstjernen-web/nordstjernen-sol-browser)**: the most complete, fully featured browser, with tabs in sandboxed renderer processes and builds for desktop and Android.
* **[Southstar](https://github.com/nordstjernen-web/southstar-browser)**: Nordstjernen Sol rewritten in Rust, with the Boa JavaScript engine.

## Reporting problems

* Bugs and site-compatibility problems: [open an issue](https://github.com/nordstjernen-web/northstar-web-browser/issues). The page URL and the output of `northstar --version` help most.
* Security issues: follow [SECURITY.md](https://github.com/nordstjernen-web/northstar-web-browser/blob/main/SECURITY.md) rather than filing a public issue.

## Links

* Source: https://github.com/nordstjernen-web/northstar-web-browser
* Homepage: https://nordstjernen.org
* Releases: https://github.com/nordstjernen-web/northstar-web-browser/releases
