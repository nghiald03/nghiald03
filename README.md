<p align="center">
  <img src="./assets/banner.svg" alt="nghiald03 — I build the software behind the stage" width="100%"/>
</p>

<p align="center">
  <a href="https://application.nghiald03.site"><img src="https://img.shields.io/badge/software__HUB-application.nghiald03.site-22D3EE?style=flat-square&labelColor=0B0D14" alt="software_HUB"/></a>
  <img src="https://img.shields.io/badge/Resolume-FFGL%20plugins-F472B6?style=flat-square&labelColor=0B0D14" alt="Resolume FFGL plugins"/>
  <a href="https://www.facebook.com/chals.nit/"><img src="https://img.shields.io/badge/Facebook-chals.nit-818CF8?style=flat-square&logo=facebook&logoColor=white&labelColor=0B0D14" alt="Facebook"/></a>
</p>

<p align="center">
  Software engineer working where code meets the stage: LED walls, live audio and show control.<br/>
  I ship native plugins and the platform that distributes, licenses and updates them.
</p>

---

## ◆ Flagship: software_HUB

<a href="https://application.nghiald03.site"><img src="./assets/hub.svg" alt="software_HUB" width="100%"/></a>

A self-hosted platform for storing and distributing my desktop and mobile apps. Every product below is published and updated through it.

| | |
|---|---|
| **Release pipeline** | CI publishes builds with a scoped API key. Each release has a channel (stable / beta), platform, architecture and SHA-256 checksum, and can be marked as a mandatory update. |
| **In-app updates** | Apps ask one endpoint for updates. Private apps receive short-lived signed download URLs. |
| **Licensing** | License keys with machine limits and expiry dates. Signed tokens (ECDSA P-256) are verified offline, so plugins work without internet during a show. |
| **Share links** | Short links with QR codes, expiry dates and download limits. They can point to the latest build or to one fixed file. |
| **Library** | Notes, scripts and video tutorials grouped by tool (Photoshop, After Effects, Blender…), with accent-insensitive full-text search. |
| **Desktop app** | A Tauri 2 tray app for Windows. **Ctrl+Shift+H** creates a share link in one step. |
| **Audit log** | Records who did what, when and from which IP. |

<sub><b>Stack:</b> Next.js 16 · Tailwind 4 · shadcn/ui · NestJS on Bun · Drizzle + SQLite · better-auth · Tauri 2 · Docker · Nginx Proxy Manager</sub>

---

## ◆ Resolume plugins

Native **FFGL 2.1 source plugins** for Resolume Arena / Avenue, written in C++. Capture runs on its own thread, so the composition keeps its frame rate.

<p align="center">
  <img src="./assets/plugin-desktop-capture.svg" alt="Desktop Capture" width="32%"/>
  <img src="./assets/plugin-browser-source.svg" alt="Browser Source" width="32%"/>
  <img src="./assets/plugin-source-toolkit.svg" alt="Source Toolkit" width="32%"/>
</p>

| Plugin | What it does on stage |
|---|---|
| **Desktop Capture** | Captures a monitor or a single app window, even when other windows cover it. Can match a window by its title or exe name and reconnects when the app restarts. Corrects rotated screens. |
| **Browser Source** | Renders a URL or a local HTML file with real alpha, for lower thirds, scoreboards, alerts and clocks. *Interact* mode lets you log in or click on the page. Custom CSS updates live. |
| **Source Toolkit** | All of the above, plus PDF and PowerPoint slides (transitions preserved), in one clip with a *Mode* selector and one license key. |

**Every plugin includes:** an installer that needs no admin rights · a *License Key* field you activate from inside Resolume · silent auto-update that installs only after Resolume closes · a watermarked demo mode.

📦 Installers are on **[software_HUB](https://application.nghiald03.site)**.

---

## ◆ Live production toolbox

| Project | |
|---|---|
| **MagicSlideNDI** | Sends PDF or PPTX to LED walls over NDI, with PowerPoint transitions preserved. `C#` |
| **DeFeedback** | Detects and notches feedback frequencies automatically on digital mixers (X32, XR18, WING, Qu-5D). `Rust` |
| **TimeCodeMaster** | Timecode tooling for synchronised shows. `Rust` |
| **LCP Match Ops** | Esports match operations: backend, desktop apps and a Companion module. `Python` |

---

## ◆ Tech stack

<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun"/>
  <img src="https://img.shields.io/badge/Tauri-24C8D8?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri"/>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET"/>
  <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Resolume%20FFGL-F472B6?style=for-the-badge&logoColor=white" alt="Resolume FFGL"/>
  <img src="https://img.shields.io/badge/DirectX%20%2F%20DXGI-0B0D14?style=for-the-badge" alt="DirectX / DXGI"/>
  <img src="https://img.shields.io/badge/WebView2-0078D7?style=for-the-badge&logo=microsoftedge&logoColor=white" alt="WebView2"/>
  <img src="https://img.shields.io/badge/NDI-6B21A8?style=for-the-badge" alt="NDI"/>
</p>
<p>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
</p>

---

## ◆ GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=nghiald03&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0B0D14&title_color=22D3EE&icon_color=F472B6&text_color=CBD5E1" alt="GitHub stats" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=nghiald03&layout=compact&hide_border=true&bg_color=0B0D14&title_color=22D3EE&text_color=CBD5E1" alt="Top languages" height="170"/>
</p>
<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=nghiald03&hide_border=true&background=0B0D14&ring=22D3EE&fire=F472B6&currStreakLabel=22D3EE&sideLabels=CBD5E1&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=64748B&stroke=1F2740" alt="GitHub streak"/>
</p>

<p align="center">
  <sub>Built for the stage · Shipped through <a href="https://application.nghiald03.site">software_HUB</a></sub><br/>
  <a href="https://visitcount.itsvg.in"><img src="https://visitcount.itsvg.in/api?id=ledainghia&icon=0&color=0" alt="Visitors"/></a>
</p>
