<img src="assets/fllopa-header.svg" width="100%" alt="Volodymyr Alieksieiev · Fllopa · Desktop and mobile developer">

<p align="center">
  <a href="#desktop-and-mobile"><strong>Apps</strong></a> &nbsp; / &nbsp;
  <a href="#web-projects">Web</a> &nbsp; / &nbsp;
  <a href="#under-the-hood">Engineering</a> &nbsp; / &nbsp;
  <a href="https://github.com/BrainMcLore?tab=repositories">Repositories ↗</a> &nbsp; / &nbsp;
  <a href="https://t.me/Noname_crack">Telegram ↗</a>
</p>

I’m **Volodymyr**, also known as **Fllopa**. I build Windows and Android apps for gaming and everyday use. I work on the parts you see, like a sound picker or a map editor, and the services that keep them running.

## Desktop and mobile

<a href="https://github.com/BrainMcLore/discord-teamspeak-sounds"><img src="assets/audio.png" width="100%" alt="SoundSpace 4.0 · Windows sound pack picker for Discord"></a>

**[Download SoundSpace ↗](https://github.com/BrainMcLore/discord-teamspeak-sounds/releases/latest)** &nbsp; · &nbsp; [Source](https://github.com/BrainMcLore/discord-teamspeak-sounds) &nbsp; · &nbsp; [Release notes](https://github.com/BrainMcLore/discord-teamspeak-sounds/blob/main/CHANGELOG.md)

Miss the TeamSpeak voice when someone joins a channel? Pick a preset, preview it and change just the sounds you want. Mix WAV and MP3 clips across seven Discord events, then share your pack in the workshop.

The native Rust launcher supports **Discord Phoenix and Electron**. Optional update checks can remind you to restore your saved selection.

<details>
<summary>SoundSpace gallery · Pack picker and sound editor</summary>

<img src="assets/wave.gif" width="100%" alt="Animated audio waveform">
<img src="assets/soundspace.png" width="100%" alt="SoundSpace presets">
<img src="assets/soundspace-editor.png" width="100%" alt="SoundSpace editor with seven selectable events">

</details>

<br>

<a href="https://github.com/BrainMcLore/teamsync"><img src="assets/team.png" width="100%" alt="TeamSync · CS2 map library on Windows"></a>

**[Get TeamSync ↗](https://github.com/BrainMcLore/teamsync/releases/latest)** &nbsp; · &nbsp; [Source](https://github.com/BrainMcLore/teamsync) &nbsp; · &nbsp; [Documentation](https://github.com/BrainMcLore/teamsync#readme)

Build a **CS2 playbook** with your teammates. Draw routes, place player markers and assign practice tasks. After a match, review the demo against the plan and export a PDF for the next session.

Windows handles demo processing. Teammates can open the shared library and check their practice assignments on Android.

<details>
<summary>TeamSync gallery · Map library, tactics and mobile training</summary>

<img src="assets/playbook.gif" width="100%" alt="Two animated routes on a schematic practice map">
<img src="assets/teamsync-library.png" width="100%" alt="TeamSync map library">
<img src="assets/teamsync-editor.png" width="76%" alt="TeamSync tactic editor with routes and notes">
<img src="assets/team-mobile.png" width="22%" alt="TeamSync training assignment on Android">

</details>

<br>

<a href="https://github.com/BrainMcLore/riot-profiles"><img src="assets/riot-card.png" width="100%" alt="Riot Profiles · Windows launcher with three sample Android profiles"></a>

**[Download Riot Profiles ↗](https://github.com/BrainMcLore/riot-profiles/releases/latest)** &nbsp; · &nbsp; [Source](https://github.com/BrainMcLore/riot-profiles) &nbsp; · &nbsp; [Full screenshot](assets/riot.png)

Switch between **Android emulator profiles** on Windows. Each keeps its own apps, accounts, saved data and Quick Boot state. A shared read-only system image saves space across installations.

<br>

<a href="https://github.com/BrainMcLore/petcareapp"><img src="assets/pet.png" width="100%" alt="PetCareApp · Pet list, registration form and care dashboard"></a>

**[Get the Android app ↗](https://github.com/BrainMcLore/petcareapp)** &nbsp; · &nbsp; [Companion website](https://github.com/BrainMcLore/pet-tracker-web)

Keep a separate care dashboard for each pet. Open a profile to check vet visits, vaccines and medication reminders, or start tracking an activity.

<details>
<summary>PetCareApp gallery · From the pet list to the care dashboard</summary>

<p align="center">
<img src="assets/pet-screen-2.png" width="31%" alt="Pet list">
<img src="assets/pet-screen-3.png" width="31%" alt="Add a pet">
<img src="assets/pet-screen-1.png" width="31%" alt="Care dashboard">
</p>
</details>

## Web projects

<img src="assets/web-card.png" width="100%" alt="Pet Tracker Web and English for IT">

| [Pet Tracker Web ↗](https://github.com/BrainMcLore/pet-tracker-web) | [English for IT ↗](https://siteprojeng.vercel.app) |
| --- | --- |
| Preview the Android app, browse the mobile screens and find the APK download. | Explore computer hardware and learn 24 IT terms with a visual glossary and animated examples. |
| [Page source](https://github.com/BrainMcLore/pet-tracker-web/blob/main/public/index.html) | [Source](https://github.com/BrainMcLore/siteprojeng) · [Project report](https://github.com/BrainMcLore/siteprojeng/blob/main/report.md) |

## Under the hood

| Component | What it does |
| --- | --- |
| [SoundSpace Workshop](https://github.com/BrainMcLore/discord-teamspeak-sounds/tree/main/cloud-workshop) | Cloudflare Workers and D1 handle accounts, uploads and pack discovery. |
| [Phoenix audio module](https://github.com/BrainMcLore/discord-teamspeak-sounds/blob/main/launcher/phoenix.rs) | Rust checks the available space for each clip and selects an MP3 bitrate that fits. |
| [TeamSync server](https://github.com/BrainMcLore/teamsync/tree/main/server) | The API keeps team data available across desktop and mobile clients. |
| [TeamSync demo companion](https://github.com/BrainMcLore/teamsync/tree/main/worker) | The Windows companion downloads and processes demos for review. |

**Desktop** &nbsp; Rust · egui · Python · C# · PowerShell<br>
**Mobile and web** &nbsp; Flutter · Dart · React · JavaScript · CSS<br>
**Services** &nbsp; FastAPI · PostgreSQL · SQLite · Cloudflare Workers · D1<br>
**Releases** &nbsp; Cargo · GitHub Actions · Inno Setup

---

<p align="center"><strong>Have a project in mind?</strong> &nbsp; <a href="https://t.me/Noname_crack">Message me on Telegram ↗</a></p>
