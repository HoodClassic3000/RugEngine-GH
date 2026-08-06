<div align="center">

<img src="assets/logo.svg" alt="Rug Engine" width="140">

# Rug Engine

**A desktop client for [rugplay.com](https://rugplay.com) with a built in remote host and a LuaU module system.**

Non coder friendly. Try the first complete Rugplay "language".

*1998 I arrive.*

![version](https://img.shields.io/badge/version-2.0.1-blue?style=flat-square)
![platform](https://img.shields.io/badge/Windows-10%2F11-informational?style=flat-square)
![platform](https://img.shields.io/badge/Linux-deb%20%7C%20AppImage%20%7C%20AUR-informational?style=flat-square)
![license](https://img.shields.io/badge/license-closed%20source-lightgrey?style=flat-square)

[**Download**](../../releases/latest) · [**Module docs**](https://hoodclassic3000.github.io/RugEngine-GH/) · [**Report a bug**](../../issues/new?template=bug_report.yml) · [**Request a feature**](../../issues/new?template=feature_request.yml)

<img src="Preview/Home.png" alt="Rug Engine home screen" width="820">

</div>

---

## Contents

- [Download](#download)
- [Features](#features)
- [Screenshots](#screenshots)
- [Where is the code](#where-is-the-code)
- [Security](#security)
- [Why](#why)
- [Docs and guides](#docs-and-guides)
- [Issues and requests](#issues-and-requests)

---

## Download

Grab the latest build from the [releases page](../../releases/latest).

| Platform | File | Install |
| --- | --- | --- |
| **Windows 10/11** | `Rug-Engine-2.0.1-WIN-x64-setup.exe` | Run it. SmartScreen will warn because it is unsigned, choose More info then Run anyway. An `.msi` of the same build is also there. |
| **Debian / Ubuntu** | `rug-engine_2.0.1_amd64.deb` | `sudo apt install ./rug-engine_2.0.1_amd64.deb` |
| **Any other Linux** | `Rug-Engine-2.0.1-x86_64.AppImage` | `chmod +x` it and run. Bundles its own dependencies. |
| **Arch Linux** | `PKGBUILD` | `makepkg -si` |

Verify what you downloaded before installing:

```
sha256sum -c SHA256SUMS
```

On first run you sign in with your Rugplay session token. The app shows you where to find it.

---

## Features

**The module system**

- Write **LuaU modules** and share them with anyone using the `.rugmod` framework. Sandboxed, permissioned, and safe to hand around.
- Build modules **without writing code** using the blueprint editor. Drag blocks, connect them, done.
- **Practice mode** runs a module's full logic without spending a cent, so you can watch what it would have done.
- Modules draw **their own panels** with buttons, inputs, tables, and stats.

**Things the website cannot do**

- **Remote access from your phone** over a Cloudflare tunnel, password protected.
- **Real liquid value.** Rugplay shows you a headline number. Rug Engine shows what your holdings would actually cash out for after slippage and fees.
- **Search any user's holdings**, not just your own.
- **Recent transactions on every coin page**, logged locally as they happen.
- **Portfolio performance graph** of your profit over time.
- **Built in tabs** with split view, back and forward history, and a live search.
- **Custom themes**, all of them from 1998, plus a theme editor if you want your own.

**Everything else from the game**

Arcade, Hopium prediction markets, achievements, daily rewards, account management, batch trading, quick trade keys, and a live trade feed with filters. Nearly every main Rugplay feature is built in, most of them with something extra on top.

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="Preview/CoinPage.png" alt="Coin page"><br><sub><b>Coin page</b> with fee aware estimates and calculators</sub></td>
<td width="50%"><img src="Preview/Port.png" alt="Portfolio"><br><sub><b>Portfolio</b> with real liquid value and a performance graph</sub></td>
</tr>
<tr>
<td><img src="Preview/BPeditor.png" alt="Blueprint editor"><br><sub><b>Blueprint editor</b> for building modules without code</sub></td>
<td><img src="Preview/LuaEditor.png" alt="Lua editor"><br><sub><b>LuaU editor</b> with the full <code>rug</code> API</sub></td>
</tr>
<tr>
<td><img src="Preview/Modules.png" alt="Modules list"><br><sub><b>Modules</b> with per module permissions and practice mode</sub></td>
<td><img src="Preview/ModulePanel.png" alt="Module panel"><br><sub><b>Module panels</b> that modules draw themselves</sub></td>
</tr>
<tr>
<td><img src="Preview/Arcade.png" alt="Arcade"><br><sub><b>Arcade</b></sub></td>
<td><img src="Preview/Hopium.png" alt="Hopium"><br><sub><b>Hopium</b> prediction markets</sub></td>
</tr>
<tr>
<td><img src="Preview/RemoteHost.png" alt="Remote host"><br><sub><b>Remote host</b> for phone access</sub></td>
<td><img src="Preview/CustomThemes.png" alt="Custom themes"><br><sub><b>Themes</b>, all from 1998</sub></td>
</tr>
</table>

---

## Where is the code

Rug Engine is closed source for two reasons:

- **Malicious modules and module exploits.** The module system is the whole point of the app, and it runs on other people's machines.
- **Using Rug Engine to abuse Rugplay.**

I am not a dumb dumb. I know anyone can see the code if they really really try hard enough, and that is the point. I would rather there is a barrier to entry than leave the code on GitHub for a bad actor and an over confident AI.

The smart ones who see the code will tell you it is sweet.

To the less gifted, you have my Hood Classic promise.

---

## Security

Hood takes security seriously 😎. Modules you share with other people will never do anything you did not give them permission to do.

**Your token**

Your Rugplay session token is encrypted before it is written to disk. The key is derived from your own machine's hardware ID through Argon2, and the token is sealed with AES-GCM. Copying the database file to another computer gives you nothing, because the key does not travel with it. The token is only ever sent to rugplay.com.

**The module sandbox**

Every module gets exactly one global table, `rug`. There is no `io`, no `os`, no `require`, and no network access of any kind beyond that table. A module cannot read your files, run a program, open a socket, or phone home. Every call it can make goes to rugplay.com through the host and nowhere else.

On top of the sandbox:

- **Permissions per module.** Trading, transfers, gambling, and social actions are each off until you grant them.
- **Practice mode** so a module proves itself before it touches real money.
- **A watchdog** that kills a module that runs too long, and **quarantine** for one that keeps erroring.
- **Memory and rate limits** so a module cannot hog your machine or spam the API.
- **Conflict detection** that warns you when two modules would fight over the same coin.

**Everything stays local**

There is no account system, no telemetry, and no analytics. Your database, modules, and settings live on your machine. Rug Engine talks to rugplay.com and to nothing else.

Rug Engine is already used by a few people who also chose to trust me bro.

Found something? Open a [security report](../../issues/new?template=security_report.yml).

---

## Why

This project was made for fun and is not intended to be used to misuse Rugplay. It was made to have a lightweight client for Rugplay without a large browser overhead.

Anything modules can do can be done with a tool like Tampermonkey and a free AI model. That is not me incentivising you to make modules that misuse Rugplay. In fact, if you do, I hate you.

I love Rug Engine and have used it for a while now. Without it, rugplay.com feels sluggish.

If I ever stop maintaining this repo, I will hand it to a new maintainer from Discord to keep Rug Engine up to date, or open source it.

---

## Docs and guides

Full module documentation lives at **[hoodclassic3000.github.io/RugEngine-GH](https://hoodclassic3000.github.io/RugEngine-GH/)**.

- The complete `rug` API reference
- The blueprint node reference
- How the engine runs your modules, and the limits it enforces
- Getting started guides

---

## Issues and requests

- [Report a bug](../../issues/new?template=bug_report.yml)
- [Request a feature](../../issues/new?template=feature_request.yml)
- [Publish a security audit or scan](../../issues/new?template=security_report.yml)
- [Ask a question](../../discussions)

---

## License

Free to use, not open source. See [LICENSE](LICENSE).

Rug Engine is an unofficial third party client. It is not made by, endorsed by, or affiliated with Rugplay.
