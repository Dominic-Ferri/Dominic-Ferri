<p align="center">
  <img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/banner.svg" width="100%" alt="Dom: Mac apps, security tools and self-hosted tools, mostly in Rust">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/repositories-182-F4BD47?style=flat-square&labelColor=000000" alt="182 repositories">
  <img src="https://img.shields.io/badge/Rust-64%20repositories-F4BD47?style=flat-square&logo=rust&logoColor=white&labelColor=000000" alt="64 repositories in Rust">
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

There's also a version for the terminal, [Dasypus-Linux](https://github.com/Dominic-Ferri/Dasypus-Linux), which works on a server that you can only reach over SSH. Most servers have no file manager, so it can also put an item back or empty the Trash. So far it's only been tested on Fedora.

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

These projects are private, so there are no links. I put pictures or examples with the first nine instead, and after them there's a table with six more. The other 22 are in the list below that table, which you can open.

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/rustoraptor/banner.svg" alt="Rustoraptor" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Swift-000000?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/macOS-Apple%20silicon-F4BD47?style=flat-square&labelColor=000000" alt="For Macs with Apple silicon">
</p>

Rustoraptor runs Linux, Windows and macOS in virtual machines on a Mac. Apple has its own virtualization framework for this, but it couldn't start Windows. Because of that, I added a second engine, and the Mac app and most of the commands work with both of them. One command downloads and installs Windows 11 or Linux, and all it asks for is a password for the new account. After that, Windows programs can open in their own windows on the Mac.

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/rustoraptor/new-machine.png" width="720" alt="The Rustoraptor window for a new machine, with buttons to download Windows 11 or Linux, or macOS">

<details>
<summary>Example</summary>

```sh
rustoraptor install windows-11 win   # download Windows 11 and set it up
rustoraptor install ubuntu box       # the same for Ubuntu
rustoraptor suspend box              # save its memory, and start picks up where it left off
rustoraptor clone win win-2          # copy a machine that is off, and only store what changes
```

</details>

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/agent-skills/banner.svg" alt="Agent Skills" width="100%">

<p>
  <img src="https://img.shields.io/badge/skills-130%2B-F4BD47?style=flat-square&labelColor=000000" alt="More than 130 skills">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Python-000000?style=flat-square&logo=python&logoColor=white" alt="Python">
</p>

A skill is a folder that teaches a coding agent how to do one job the way I want it done. It holds the instructions, and often the scripts or the Rust program that the job needs. I have more than 130 of them now, from my Mac, my homelab and my Linux machines. An agent can easily say that something is finished when it isn't, so in several of these a program has the last word. With the 3D printing skill, for example, a model is only ready when PrintProof prints READY.

| Group | What the skills do | Examples |
|---|---|---|
| 3D | Model buildings in Rust, make rides and fly-overs of a place, change 3D characters and get models ready for a printer | rust-3d, place-tour, humanoit, printproof |
| Testing | Test web pages, terminal apps and Mac apps, scan for accessibility problems and check an app against Apple's App Store rules | ui-test, ui-test-mac, axe-scan, app-store-review |
| Systems | Check domain controllers, read the logs of every homelab server, map a Proxmox network and review the security of a Linux server | activedirectory-sysadmin, all-log-scan, proxmox-lab-topology, harden |
| Security | Look for live tech-support scam sites, follow Windows patches and their CVEs, and examine a website that may be compromised | rdp-hunt, windows-patch-cve-tracker, web-compromise-triage |
| Research | Write a report with sources and check that every work it cites exists | deepsearch, ars-citation-gate |
| Projects | Write a short plan before anything gets built, and explain a repository to someone who doesn't code | prd, git-understand |
| Everyday | Find restaurants along a drive, and find cheap flights | meal-finder, southwest-cheap-flights |

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/site-scans/banner.svg" alt="Site Scans" width="100%">

<p>
  <img src="https://img.shields.io/badge/Node.js-000000?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/counts-no%20score-F4BD47?style=flat-square&labelColor=000000" alt="Counts instead of a score">
</p>

Site Scans is a group of skills that I made for checking the websites of small businesses. The SEO check reads the sitemap of a site and opens every page in it. Then it lists what can keep a page out of the search results, like a noindex tag or a wrong canonical link. It also checks titles, headings, redirects, business details and if the AI bots are allowed in. The other scans look at accessibility, colors, shapes and the logo, and site-aio-audit puts four of the tests into one report. That report has a count for each test and never adds them up to one score. A test that didn't run is listed as not run.

| Scan | What it checks |
|---|---|
| seo-check | Sitemap, noindex tags, canonical links, titles, descriptions, redirects, dead pages, structured data and AI bots |
| axe-scan | WCAG 2.2 A/AA accessibility at four widths, in light and dark and in every frame. When a frame can't be scanned, the scan counts as incomplete |
| visual-psy-audit | 12 points about color, first impression, type and shape. Each one says how strong the research behind it is |
| logo-rate | A logo in grayscale, in one color, down to 16 pixels, blurred, and as two kinds of color blindness show it |
| spider-audit | Broken links, redirect chains, titles and descriptions, read from the export of a commercial crawler |
| site-aio-audit | Runs a UI test, axe-scan, visual-psy-audit and logo-rate on one site and builds one report |

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/site-scans/logo-sheet.png" width="720" alt="The test sheet for a made-up bike shop logo: in one color the word Bikes is gone, and at 16 pixels nothing is readable">

The bike shop is made up. The sheet shows two problems with its logo: the word "Bikes" disappears in one color, and at 16 pixels you can't read anything.

<details>
<summary>Example</summary>

I broke three of the four pages of the bike shop's website on purpose. These are the first four things that the SEO check found.

```console
$ node seo-crawl.mjs http://localhost:8791
- /repairs/: meta robots "noindex" blocks indexing
- /contact/: canonical http://localhost:8791/ does not match final URL http://localhost:8791/contact/
- /contact/: no h1 found
- /rentals/: final status 404
```

</details>

Four more skills cover the work around a website, and these don't scan anything. In the first three an agent reads the material and writes the result. The estimate comes from a Rust program instead, so the agent only asks the questions and the price never comes from it.

| Skill | What it does |
|---|---|
| paid-ads-audit | Reviews the Google and Meta ads of a small business from exports or screenshots. It never logs in to the ad account and never changes an ad. Parts are adapted from MIT-licensed skills |
| site-marketing | Drafts service pages, local SEO fixes and business listings for the websites that I build, and helps to count the calls. It never posts anything. Parts are adapted from MIT-licensed skills |
| site-proposal | Turns an audit into three HTML files for the business owner: a report card, a two-page brief and the full report with every measurement |
| Website estimate | Suggests a price range for a new website. An online shop, a video or a site with many pages gets no price until I look at it |

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/ui-test/banner.svg" alt="UI-Test" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/web%20%7C%20Mac%20%7C%20terminal-F4BD47?style=flat-square" alt="For web pages, Mac apps and terminal apps">
</p>

UI-Test is two skills, one for web pages and one for Mac and terminal apps. The web skill is based on the open-source ui-test skill from Browserbase, and I changed it to work on my own machines. I also added 89 checks, which are adapted from the open-source rules of UI UX Pro Max. The agent has to write its whole plan before the first test, and every test ends as a pass, a fail or a skip.

The Mac skill has my own Rust program behind it, UI-Test-Mac. It runs a terminal app without a window and sends it keys, clicks and new sizes. Then it saves the screen as a picture, as text and as data. Native Mac apps and Electron apps have their own scripts. A test can also pass for the wrong reason, so the skill always asks for two extra tests that have to fail.

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/ui-test/capture.png" width="720" alt="A capture from UI-Test-Mac: a small terminal app that shows Count: 2">

<details>
<summary>Example</summary>

These steps press the space bar twice and check the number each time. The picture above is the capture with the name "two".

```json
[
  {"wait_for": "Count: 0", "shot": "start"},
  {"type": " ", "until": "Count: 1"},
  {"type": " ", "until": "Count: 2", "shot": "two"},
  {"type": "q", "until": {"exit": true}}
]
```

</details>

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/printproof/banner.svg" alt="PrintProof" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/3D%20printing-F4BD47?style=flat-square" alt="3D printing">
</p>

A 3D model can look finished on the screen and still fail on the printer. In one of my own models, 27% of the edges were open, so it wasn't a closed solid at all. PrintProof scales a model, closes it into one solid and runs seven checks on it, for things like thin walls, overhangs and balance. A part is only READY when all seven pass, and when the program can't prove something, it says so instead of guessing. It can also prove that a model with many parts comes apart. I used that on a 1:87 model of a real house, and all 70 of its parts come off. It doesn't check how strong the print is or how well it sticks to the bed.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/printproof/whole.png" alt="A small gingerbread house with icing, gumdrops, candy canes and a gingerbread man"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/printproof/apart.png" alt="The same house taken apart: the roof, the icing and the gumdrops float above the walls"></td>
  </tr>
</table>

<details>
<summary>Example</summary>

This command starts from the drawings of a plain house and makes the one in the pictures. The last line is the answer that PrintProof gives when everything passed.

```console
$ printproof set drawings --units mm --scale 1 --title "Small house" --gingerbread --out house
READY house/Gingerbread house: 24 parts that all come apart, on 10 plates
```

</details>

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/place-tour/banner.svg" alt="Place Tour" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/WebAssembly-000000?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly">
  <img src="https://img.shields.io/badge/works%20offline-F4BD47?style=flat-square" alt="The ride works offline">
</p>

Place Tour turns a town into a front-seat ride and a fly-over film, and both come from the same 3D model. The streets and buildings come from OpenStreetMap, and the height of the ground comes from the USGS. It also uses the trees that are on the map, and plants more of them along the streets and in the yards. At first I made a ride and a film as two separate projects. The same stop ended up with a different name in each one. Because of that, 32 checks now look for mistakes like this one, and nothing gets delivered if a check fails or is skipped. Alder Mill, the town in the pictures, is made up.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/place-tour/ride.jpg" alt="The ride: a street from the front seat, with the names of the shops and a small map"></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/place-tour/map.jpg" alt="The end of the film: the town from above, with two routes and the names of the buildings"></td>
  </tr>
</table>

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/rust-3d/banner.svg" alt="Rust 3D" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/WebGL-000000?style=flat-square&logo=webgl&logoColor=white" alt="WebGL">
  <img src="https://img.shields.io/badge/works%20offline-F4BD47?style=flat-square" alt="The page works offline">
</p>

Rust 3D turns a building into a web page that you can walk around or ride past. The page is a single file and works offline. There's no 3D editor involved, because the walls are function calls in Rust and the main sizes are rows in a file. Each row also says if the size was measured, read from a photo or guessed. The checks look at the finished picture too, not only at the code. The book shop in the picture is made up, and its whole page is only 0.5 MB.

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/rust-3d/book-shop.jpg" width="720" alt="A made-up brick book shop with a striped awning beside a road, with buttons to walk around it or ride past">

I also have three smaller 3D tools for scenes, characters and real places.

| More 3D tools | What it does | Built with |
|---|---|---|
| blender-mcp-rust | Connects a coding agent to a running Blender, so that it can build a scene and check how it looks. It is my Rust port of an open-source Python server, and it still uses that server's Blender scripts | Rust, Blender |
| humanoit-mcp | Starts the Humanoit character editor on my render machine and lets an agent work in it. It covers the body, the face, the hair and the finished GLB file | Rust |
| geo3d | Takes the buildings of a real place from OpenStreetMap and the terrain from the USGS, then makes a Blender scene and renders it | Rust, Blender |

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/dasypus-windows/banner.svg" alt="Dasypus for Windows" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Windows%2011-F4BD47?style=flat-square" alt="Windows 11">
  <img src="https://img.shields.io/badge/review%20first-000000?style=flat-square" alt="Moves nothing until you review it">
</p>

This is the Dasypus from the top of the page, rebuilt for Windows. Much of the Mac code underneath had to be replaced, because the Recycle Bin, the drive letters and uninstalling programs all work differently there. The disk map draws a folder to scale, so the biggest things in it are easy to find. In the picture, AppData is protected, and that means Dasypus shows how big it is but won't move it. There's no download yet, because so far it's only been tested on a virtual machine.

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/dasypus-windows/disk-map.png" width="720" alt="The disk map of Dasypus for Windows: a demo folder drawn to scale, with a list of its folders below">

<img src="https://raw.githubusercontent.com/Dominic-Ferri/Dominic-Ferri/main/assets/ui-test-win/banner.svg" alt="UI-Test-Win" width="100%">

<p>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Windows%2011-F4BD47?style=flat-square" alt="Windows 11">
</p>

UI-Test-Win started with Dasypus for Windows, which had to be tested on a virtual machine that I can only reach over SSH. It starts a program, works through a list of steps and prints PASS or FAIL for each one. Windows describes every button and text field to screen readers, and this program uses the same interface. That way the mouse doesn't move, and whoever is working on that computer can keep typing. Every run also looks for a text that can't be there. If it ever finds it, something is wrong with the test itself, so the run doesn't count. The program that it tests can still jump to the front on its own, and then the report says so. I still haven't tried the part that takes pictures on a real desktop.

<details>
<summary>Example</summary>

These steps wait for the window, type a name, press a button and check the answer. The last one closes the window and expects the program to end.

```json
[
  {"wait_for": "Ready", "shot": "start"},
  {"type": "Ada", "into": {"name": "Name", "role": "Edit"}},
  {"click": "Greet", "until": "Hello Ada!", "shot": "greeted"},
  {"close": true, "until": {"exit": true}}
]
```

</details>

### More private projects

| Project | What it does | Built with |
|---|---|---|
| Rust-RSAT | Manages Active Directory users, groups and computers from a Mac, in an app or on the command line. It is read-only until you choose the part of the directory that it may change | Rust, AppKit |
| RustMail | Mac app for Gmail and Google Calendar. Mail is stored on the Mac and searched there, and remote images are blocked by default | Rust, AppKit, SQLite |
| Rust-Snap | Runs a ScanSnap S1100 scanner without the ScanSnap Home app. It reads the text of each page on the Mac itself and saves a searchable PDF | Rust, AppKit, Vision |
| RustKap | Native screen recorder for Macs with Apple silicon, rebuilt in Rust from the behavior and test fixtures of the Kap recorder | Rust, ScreenCaptureKit |
| axe-scan | Runs WCAG 2.2 A/AA accessibility scans with axe-core in headless Chromium, at every page width, in light and dark, and in every frame | Rust, axe-core, Chromium |
| rpack | Compresses files on Linux. It takes longer than gzip, but made the smallest file in five of six tests, and a proof shows that each block comes back unchanged | Rust, Rattle |

<details>
<summary><b>22 more private projects</b></summary>

### Mac and everyday tools

| Project | What it does | Built with |
|---|---|---|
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

The counts at the top come from my GitHub repository list on 30 December 2026. The language count uses the main language of each repository.

## What I work with

<p align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=apple,linux,windows,rust,py,go,js,ts,bash,git,github&perline=11" alt="Apple, Linux, Windows, Rust, Python, Go, JavaScript, TypeScript, Bash, Git, GitHub"></a>
</p>
