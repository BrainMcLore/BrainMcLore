<img src="assets/fllopa-header.svg" width="100%" alt="Volodymyr Alieksieiev · Fllopa · Desktop and mobile developer">

<p align="center">
  <a href="#soundspace"><strong>SoundSpace</strong></a> &nbsp; / &nbsp;
  <a href="#teamsync"><strong>TeamSync</strong></a> &nbsp; / &nbsp;
  <a href="#more-projects">More projects</a> &nbsp; / &nbsp;
  <a href="#behind-the-apps">Backend & tools</a> &nbsp; / &nbsp;
  <a href="https://t.me/Noname_crack">Telegram ↗</a>
</p>

## Hi, I’m Volodymyr 👋

I go by **Fllopa** online. I build Windows and Android apps, mostly around gaming, audio and the little things I want to do faster on my own devices.

I like working on both sides of an app. In SoundSpace, that means everything from the play button next to a sound to the service that lets someone else download the pack. In TeamSync, it means connecting a map editor on a phone to demo processing on a Windows PC.

**[Browse my repositories ↗](https://github.com/BrainMcLore?tab=repositories)**

## SoundSpace

<a href="https://github.com/BrainMcLore/discord-teamspeak-sounds"><img src="assets/wave.gif" width="100%" alt="SoundSpace · animated audio waveform"></a>

**A native Windows launcher for customizing Discord sounds.** If the old TeamSpeak voice is the sound of joining a channel for you, start there. You can also pick a different WAV or MP3 for each of seven voice events and keep the Discord defaults for the rest.

Version **4.0** brings the launcher to Rust and egui. It supports Discord Phoenix and Electron, with an interface in English, Russian and Ukrainian.

- Preview a voice pack or build one from individual clips.
- Export a collection as a single `.dspack` file, or publish it in the community workshop.
- Opt into update checks and reload your saved selection if Discord resets the sounds.

[**Download for Windows**](https://github.com/BrainMcLore/discord-teamspeak-sounds/releases/latest) · [Source code](https://github.com/BrainMcLore/discord-teamspeak-sounds) · [Changelog](https://github.com/BrainMcLore/discord-teamspeak-sounds/blob/main/CHANGELOG.md)

<img src="assets/soundspace.png" width="100%" alt="SoundSpace 4.0 with three sound packs and a preview button beside each one">

## TeamSync

<a href="https://github.com/BrainMcLore/teamsync"><img src="assets/playbook.gif" width="100%" alt="TeamSync · two animated routes on a schematic practice map"></a>

**A shared CS2 playbook for Windows and Android.** A team can draw a route, assign practice tasks and come back to the same plan when reviewing a demo.

The desktop companion handles the heavier demo processing. On Android, teammates can open the shared library and review prepared material away from their PCs.

| Before practice | During review |
| --- | --- |
| Pick a map, place player markers and draw routes. Add notes for each role. | Compare the plan with a prepared demo, update the tactic and export a PDF playbook. |

[**Get TeamSync**](https://github.com/BrainMcLore/teamsync/releases/latest) · [Source code](https://github.com/BrainMcLore/teamsync) · [Документация на русском](https://github.com/BrainMcLore/teamsync/blob/main/README.ru.md)

<img src="assets/teamsync-editor.png" width="100%" alt="TeamSync tactic editor with player markers, notes and routes">

<details>
<summary>Explore the map library</summary>

<img src="assets/teamsync-library.png" width="100%" alt="TeamSync map library and offline availability">

</details>

## More projects

### 03 &nbsp; [Riot Profiles](https://github.com/BrainMcLore/riot-profiles) · Windows

Run separate Android emulator profiles from one Python launcher. Each profile keeps its own accounts, apps, saved data and Quick Boot state. They share a read-only system image to avoid duplicating the base installation.

**English · Russian · Ukrainian · European Portuguese**

[Download Riot Profiles ↗](https://github.com/BrainMcLore/riot-profiles/releases/latest)

### 04 &nbsp; [PetCareApp](https://github.com/BrainMcLore/petcareapp) · Android

A mobile pet tracker that keeps care information with each animal’s profile. The screens below follow the flow from choosing a pet to adding a new one and opening its dashboard.

<p align="center">
<img src="assets/pet-screen-2.png" width="30%" alt="Pet list"> &nbsp;
<img src="assets/pet-screen-3.png" width="30%" alt="Add a pet"> &nbsp;
<img src="assets/pet-screen-1.png" width="30%" alt="Pet profile and care dashboard">
</p>

### 05 &nbsp; [Pet Tracker Web](https://github.com/BrainMcLore/pet-tracker-web) · Web

The companion page for PetCareApp. Visitors can look through the mobile screenshots and find the Android download before installing the app.

[Page source](https://github.com/BrainMcLore/pet-tracker-web/blob/main/public/index.html) · [Android build](https://github.com/BrainMcLore/petcareapp)

### 06 &nbsp; [English for IT](https://github.com/BrainMcLore/siteprojeng) · Education

A class project about how computers work. The site pairs explanations of hardware components with an IT glossary, a scrolling stream of terms and responsive layouts built in HTML, CSS and JavaScript.

[Visit the website ↗](https://siteprojeng.vercel.app) · [Read the project report](https://github.com/BrainMcLore/siteprojeng/blob/main/report.md)

## Behind the apps

Some of the most interesting code in these projects runs outside the main window.

| Component | What it does |
| --- | --- |
| [SoundSpace Workshop](https://github.com/BrainMcLore/discord-teamspeak-sounds/tree/main/cloud-workshop) | A Cloudflare Worker and D1 database handle accounts, pack discovery, uploads and downloads. |
| [Phoenix audio module](https://github.com/BrainMcLore/discord-teamspeak-sounds/blob/main/launcher/phoenix.rs) | Rust checks the available space for each clip and selects an MP3 bitrate that fits. |
| [TeamSync server](https://github.com/BrainMcLore/teamsync/tree/main/server) | The API keeps team data available across desktop and mobile clients. |
| [TeamSync demo companion](https://github.com/BrainMcLore/teamsync/tree/main/worker) | The Windows companion downloads and processes demos for review. |

## Tools I use

| Area | Stack |
| --- | --- |
| Windows apps | Rust · egui · Python · C# · PowerShell |
| Cross-platform interfaces | Flutter · Dart |
| Web | HTML · CSS · JavaScript · React |
| Services and storage | FastAPI · PostgreSQL · SQLite · Cloudflare Workers · D1 |
| Builds and releases | Cargo · GitHub Actions · Inno Setup |

## Get in touch

For a bug report, open an issue in the project repository and include the app version and your operating system. For collaboration or a question about how something works, [**message me on Telegram ↗**](https://t.me/Noname_crack).
