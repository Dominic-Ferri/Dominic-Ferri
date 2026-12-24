<p align="center">
  <img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/banner.svg" width="100%" alt="Dom: Mac apps, security tools and self-hosted tools, mostly in Rust">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/repositories-173-F4BD47?style=flat-square&labelColor=000000" alt="173 repositories">
  <img src="https://img.shields.io/badge/Rust-57%20repositories-F4BD47?style=flat-square&logo=rust&logoColor=white&labelColor=000000" alt="57 repositories in Rust">
  <img src="https://img.shields.io/badge/languages-13-C00027?style=flat-square&labelColor=000000" alt="13 languages">
</p>

I build Mac apps, tools for my home network and security tools, mostly in Rust. All of the projects in the first section are public, and you can open each one to read its code. The rest of my work is private, so it has no links.

## Public projects

<a href="https://github.com/dominicferri/Dasypus"><img src="https://raw.githubusercontent.com/dominicferri/Dasypus/main/docs/images/banner.svg" alt="Dasypus" width="100%"></a>

<p>
  <img src="https://img.shields.io/github/v/release/dominicferri/Dasypus?style=flat-square&labelColor=000000&color=F4BD47" alt="Latest Dasypus release">
  <img src="https://img.shields.io/github/last-commit/dominicferri/Dasypus?style=flat-square&labelColor=000000&color=C00027" alt="Last Dasypus commit">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/review%20first-000000?style=flat-square" alt="Moves nothing until you review it">
</p>

A native cleanup app for Macs with Apple silicon, written in Rust. It shows where the space on the startup disk goes. It finds caches, leftover installers, large old files and build folders, and moves only what you review to the Trash. Homebrew items and the uv cache are the two exceptions, because their own tools remove them and you cannot put them back. It is one self-contained app, so it also runs straight from a disk image or a thumb drive.

<a href="https://github.com/dominicferri/Dasypus"><img src="https://raw.githubusercontent.com/dominicferri/Dasypus/main/docs/images/storage.png" width="720" alt="The Dasypus Overview: each part of the startup disk with its size"></a>

There's also a version for the terminal, [Dasypus-Linux](https://github.com/Dominic-Ferri/Dasypus-Linux), which works on a server that you only reach over SSH. Most servers have no file manager, so it can also put an item back or empty the Trash. So far it's only been tested on Fedora.

<details>
<summary>Screenshot of Dasypus-Linux</summary>

<a href="https://github.com/Dominic-Ferri/Dasypus-Linux"><img src="https://raw.githubusercontent.com/Dominic-Ferri/Dasypus-Linux/main/docs/images/overview.png" width="720" alt="The Dasypus-Linux Overview in a terminal: a storage bar, and below it what to review next"></a>

</details>

<a href="https://github.com/Dominic-Ferri/mactriage"><img src="https://raw.githubusercontent.com/Dominic-Ferri/mactriage/main/docs/images/banner.svg" alt="mactriage" width="100%"></a>

<p>
  <img src="https://img.shields.io/github/v/release/Dominic-Ferri/mactriage?style=flat-square&labelColor=000000&color=F4BD47" alt="Latest mactriage release">
  <img src="https://img.shields.io/github/last-commit/Dominic-Ferri/mactriage?style=flat-square&labelColor=000000&color=C00027" alt="Last mactriage commit">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/read--only-000000?style=flat-square" alt="Read-only">
</p>

A read-only command-line tool for Mac support work. It reads the crash reports, panic records, unified log and live state that macOS already keeps, then gives one list of problems sorted by severity, with a next step for each. It also builds a double-click MacSecurity.app that runs the security audit and writes an HTML report.

<details>
<summary>Screenshot</summary>

<a href="https://github.com/Dominic-Ferri/mactriage"><img src="https://raw.githubusercontent.com/Dominic-Ferri/mactriage/main/docs/images/report.png" width="720" alt="The mactriage HTML report for a demo Mac, with invented data"></a>

</details>

<a href="https://github.com/Dominic-Ferri/office-license-removal"><img src="https://raw.githubusercontent.com/Dominic-Ferri/office-license-removal/main/docs/images/banner.svg" alt="Office License Removal" width="100%"></a>

<p>
  <img src="https://img.shields.io/github/v/release/Dominic-Ferri/office-license-removal?style=flat-square&labelColor=000000&color=F4BD47" alt="Latest office-license-removal release">
  <img src="https://img.shields.io/github/last-commit/Dominic-Ferri/office-license-removal?style=flat-square&labelColor=000000&color=C00027" alt="Last office-license-removal commit">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
</p>

A Rust replacement for the postinstall script in Microsoft's Office for Mac License Removal Tool 2.7. The original had two faults: the flight reset never ran, and the keychain deletes did not remove the user's sign-in items. This one fixes both, and it runs as a native app, as a terminal UI or from the command line.

<details>
<summary>Screenshot</summary>

<a href="https://github.com/Dominic-Ferri/office-license-removal"><img src="https://raw.githubusercontent.com/Dominic-Ferri/office-license-removal/main/docs/images/terminal-ui.png" width="720" alt="The Office License Removal terminal UI in lab mode after a remove"></a>

</details>

<a href="https://github.com/Dominic-Ferri/JamfSecurityAudit"><img src="https://raw.githubusercontent.com/Dominic-Ferri/JamfSecurityAudit/main/docs/images/banner.svg" alt="JamfSecurityAudit" width="100%"></a>

<p>
  <img src="https://img.shields.io/github/v/release/Dominic-Ferri/JamfSecurityAudit?style=flat-square&labelColor=000000&color=F4BD47" alt="Latest JamfSecurityAudit release">
  <img src="https://img.shields.io/github/last-commit/Dominic-Ferri/JamfSecurityAudit?style=flat-square&labelColor=000000&color=C00027" alt="Last JamfSecurityAudit commit">
  <img src="https://img.shields.io/badge/JavaScript%20for%20Automation-000000?style=flat-square&logo=apple&logoColor=white" alt="JavaScript for Automation">
  <img src="https://img.shields.io/badge/read--only-000000?style=flat-square" alt="Read-only">
</p>

Checks one Mac for 30 common security gaps in Jamf-managed Macs. It changes nothing and writes a private HTML report. The whole audit is a single JavaScript for Automation script, so it runs on stock macOS with no Python, Homebrew or Jamf credentials.

<details>
<summary>Screenshot</summary>

<a href="https://github.com/Dominic-Ferri/JamfSecurityAudit"><img src="https://raw.githubusercontent.com/Dominic-Ferri/JamfSecurityAudit/main/docs/images/report.png" width="720" alt="An example JamfSecurityAudit report for an invented demo Mac"></a>

</details>

<a href="https://github.com/Dominic-Ferri/memory-lane"><img src="https://raw.githubusercontent.com/Dominic-Ferri/memory-lane/main/assets/banner.png" alt="memory-lane" width="100%"></a>

<p>
  <img src="https://img.shields.io/github/v/release/Dominic-Ferri/memory-lane?style=flat-square&labelColor=000000&color=F4BD47" alt="Latest memory-lane release">
  <img src="https://img.shields.io/github/last-commit/Dominic-Ferri/memory-lane?style=flat-square&labelColor=000000&color=C00027" alt="Last memory-lane commit">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
</p>

Big Dale checks a computer's idle RAM, CPU and GPU, then writes one email a day about it. He's a made-up character, but the numbers in his emails come straight from the machine that the program runs on, so they're real. It works on macOS, Linux and Windows, and when an email can't be sent, it tries again on the next run.

<details>
<summary>Demo</summary>

<a href="https://github.com/Dominic-Ferri/memory-lane"><img src="https://raw.githubusercontent.com/Dominic-Ferri/memory-lane/main/assets/demo.gif" width="720" alt="Terminal demo: memory-lane shows the letter of the day without sending it"></a>

</details>

## Private projects

All of these repositories are private, and the table only has the six that I'd show first. The other 23 are in the closed list below it.

| Project | What it does | Built with |
|---|---|---|
| Rust-RSAT | Manages Active Directory users, groups and computers from a Mac, in an app or on the command line. It is read-only until you choose the part of the directory that it may change | Rust, AppKit |
| RustMail | Mac app for Gmail and Google Calendar. Mail is stored on the Mac and searched there, and remote images are blocked by default | Rust, AppKit, SQLite |
| Rust-Snap | Runs a ScanSnap S1100 scanner without the ScanSnap Home app. It reads the text of each page on the Mac itself and saves a searchable PDF | Rust, AppKit, Vision |
| RustKap | Native screen recorder for Macs with Apple silicon, rebuilt in Rust from the behavior and test fixtures of the Kap recorder | Rust, ScreenCaptureKit |
| axe-scan | Runs WCAG 2.2 A/AA accessibility scans with axe-core in headless Chromium, at every page width, in light and dark, and in every frame | Rust, axe-core, Chromium |
| rpack | Compresses files on Linux. It takes longer than gzip, but made the smallest file in five of six tests, and a proof shows that each block comes back unchanged | Rust, Rattle |

<details>
<summary><b>23 more private projects</b></summary>

### Mac and everyday tools

| Project | What it does | Built with |
|---|---|---|
| UI-Test-Mac | Runs a program on a terminal that no window shows and sends it a script of steps. It captures the screen as an image, as text and as data | Rust |
| aldi-monitor | Watches Aldi's Weekly Finds page, saves a CSV only when the products change, and emails an HTML report | JavaScript, Node.js, Playwright |
| CLI-Starter-Kit | Ready-to-run terminal app examples in four stacks: Ratatui, Bubble Tea with Lip Gloss, Ink and Gum | Rust, Go, TypeScript, shell |
| Rust-WRDP | Remote desktop client that rebuilds the interface of Microsoft's Windows App with native Mac controls. It has connected to a real Windows PC, but it is still in development | Rust, AppKit, IronRDP |
| pdf-merge-drop | Merges the PDFs that you drag into a Terminal window and puts the result on the Desktop. Fillable forms stay fillable, and the original files are only read | Rust |
| MP Lifeline | RimWorld mod for groups that play with the Multiplayer mod. It shows the latency of each player and saves the host's game when a player falls out of sync | C#, Harmony |

### Web, network and self-hosting

| Project | What it does | Built with |
|---|---|---|
| CodeClinical | Training platform for medical coding with ICD-10, CPT and HCPCS: a FastAPI web app on a Python core library | Python, FastAPI |
| NetLedger | My security-hardened fork of NetLedger. It backs up the configurations of network devices from several vendors into Git and tracks each change | Python, NAPALM |
| Dischord | Security-hardened Matrix and Element chat deployment, with a written specification, a staging stack and acceptance evidence | Python, Docker, shell |
| RustDC | Domain controller for Linux that rebuilds the directory services of Windows Server: Kerberos sign-in, LDAP and DNS. It is still in development | Rust, SQLite |

### Security tools

Some of these tools are only for authorized testing in an isolated lab. The summaries say what each tool is for, not how it works.

| Project | What it does | Built with |
|---|---|---|
| pdf-redactor | Finds names, Social Security numbers and other sensitive data in PDF and text files, then redacts them | Python |
| metascrub-cli | Removes metadata from PDF and DOCX files and redacts personal and health information | Python |
| rdp-hunt | Finds live tech-support scam sites that use remote-access tools such as AnyDesk, TeamViewer and ScreenConnect | Rust |
| AppleIDUnlock | Makes a Mac sync its Activation Lock status with Apple again. It is for cases where Find My is off but Apple's records still show it on | Shell |
| Mac Audit | Mac app that runs 30 local checks and writes an HTML report with matching JSON. It changes no security settings | Swift, JavaScript, shell |
| SharkMan | Wi-Fi security awareness toolkit for authorized lab testing | Bash, Python |
| WEMP | Wireless security testing console for an authorized lab | Python |
| HideMe-macOS | Network privacy tool for authorized penetration tests on macOS | Shell |
| tor-proxy-manager | Runs and monitors several Tor proxies at the same time | JavaScript, Tor |
| BearTrap-Z2 | Adversary-emulation lab for Windows and Android, built for an isolated training range | Python |
| Red-ARTEX | My fork of the ARTEX penetration-testing platform, set up to run inside a fenced lab | Go |
| Nucifraga | Self-hosted shared memory. Several people store facts in one place and find them again with a plain question | Rust |
| IP-Egress-Endpoints | Mac firewall for outgoing connections. The rules and the app are built, but the part that blocks traffic has not run yet, because it needs a permission from Apple | Rust, AppKit |

</details>

The counts at the top come from my GitHub repository list on 24 December 2026. The languages count uses the main language of each repository.

## What I work with

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=apple,linux,windows,rust,py,go,js,ts,bash,git,github&perline=11" alt="Apple, Linux, Windows, Rust, Python, Go, JavaScript, TypeScript, Bash, Git, GitHub"></a>
</p>
