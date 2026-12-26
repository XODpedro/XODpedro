<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0e75b6,100:2ea44f&height=180&section=header&text=XODpedro&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20Computer%20engineering&descAlignY=58&descSize=18&animation=fadeIn" alt="header"/>

<p align="center">
  <a href="https://github.com/XODpedro">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=2800&pause=900&color=2EA44F&center=true&vCenter=true&width=620&lines=I+build+web+apps+end+to+end;Node.js+%C2%B7+SQL+%C2%B7+C%2B%2B+%C2%B7+VHDL;Wrote+a+path+tracer+from+scratch;Wrote+a+SQL+engine+from+scratch;Built+my+own+remote+desktop+(WebRTC);Built+a+Wi-Fi+and+PC+benchmark+tool;Built+AirDrop+for+every+OS+and+phone;Mapped+my+disk+in+3D;Mapped+where+my+lag+starts;Explained+my+own+PC+crashes;Built+a+PC+check+for+game+servers" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=XODpedro&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views"/>
  <img src="https://img.shields.io/github/followers/XODpedro?label=Followers&style=flat&color=0e75b6" alt="Followers"/>
  <img src="https://img.shields.io/badge/Focus-Full--stack-2ea44f?style=flat" alt="Focus: Full-stack"/>
  <img src="https://img.shields.io/badge/Open%20to-freelance-2ea44f?style=flat" alt="Open to freelance"/>
</p>

---

### 🛡️ [Fair Check](https://github.com/XODpedro/faircheck-download): a PC check for game servers

Reads the records Windows already keeps, lists what ran and what was erased, and explains each finding with its innocent reasons too. Windows app + web panel + Discord bot · free download, source not public for now.

- **Forensics without a driver:** own parsers for Prefetch, Amcache, the NTFS change journal and the SRUM database (ESE format), so deleted programs still show up
- **End-to-end encrypted reports:** ECDH P-256 + AES-256-GCM. The report is encrypted on the player's PC and opened in the checker's browser; the server can't read it
- **Panel on Cloudflare Workers + D1:** one-time PINs, live progress, roles, team rules, share links and view-only screen viewing over WebRTC
- **Discord bot with no server of its own:** signed interactions, `/pin`, results in the channel you choose and decision buttons
- **Consent first:** the player sees who is asking and what is read, and nothing runs before they agree

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/XODpedro/faircheck-download"><img src="https://raw.githubusercontent.com/XODpedro/faircheck-download/main/docs/findings.png" width="100%" alt="Fair Check findings"/></a></td>
<td width="50%" valign="top"><a href="https://github.com/XODpedro/faircheck-download"><img src="https://raw.githubusercontent.com/XODpedro/faircheck-download/main/docs/panel-scans.png" width="100%" alt="Fair Check panel"/></a></td>
</tr>
</table>

### 🔭 Open-source projects

<p align="center">
  <a href="https://github.com/XODpedro/crash-explainer"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=crash-explainer&theme=github_dark&hide_border=true" alt="Crash Explainer"/></a>
  <a href="https://github.com/XODpedro/scrubber"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=scrubber&theme=github_dark&hide_border=true" alt="Screenshot Scrubber"/></a>
  <a href="https://github.com/XODpedro/cablecheck"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=cablecheck&theme=github_dark&hide_border=true" alt="Cable Check"/></a>
  <a href="https://github.com/XODpedro/wifi-walk"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=wifi-walk&theme=github_dark&hide_border=true" alt="Wi-Fi Walk"/></a>
  <a href="https://github.com/XODpedro/pulse-test"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=pulse-test&theme=github_dark&hide_border=true" alt="Pulse Test"/></a>
  <a href="https://github.com/XODpedro/diskscape"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=diskscape&theme=github_dark&hide_border=true" alt="DiskScape"/></a>
  <a href="https://github.com/XODpedro/landrop"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=landrop&theme=github_dark&hide_border=true" alt="LAN Drop"/></a>
  <a href="https://github.com/XODpedro/Ponte"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=Ponte&theme=github_dark&hide_border=true" alt="Ponte"/></a>
  <a href="https://github.com/XODpedro/photon"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=photon&theme=github_dark&hide_border=true" alt="photon"/></a>
  <a href="https://github.com/XODpedro/minisql"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=minisql&theme=github_dark&hide_border=true" alt="minisql"/></a>
</p>

### 🧰 Four small desktop tools (Windows · macOS · Linux)

Electron apps in the same style, each with one job, plain-language answers and nothing sent anywhere.

<table>
<tr>
<td width="50%" valign="top">

#### 💥 [Crash Explainer](https://github.com/XODpedro/crash-explainer)
Reads the Windows event logs (blue screens, sudden shutdowns, app and game crashes, GPU resets, WHEA and disk errors) and says **what happened and what to do**. Works on any Windows language by reading event IDs and data, not translated text.

<a href="https://github.com/XODpedro/crash-explainer"><img src="https://raw.githubusercontent.com/XODpedro/crash-explainer/main/docs/windows-results.png" width="100%" alt="Crash Explainer"/></a>

</td>
<td width="50%" valign="top">

#### 🫥 [Screenshot Scrubber](https://github.com/XODpedro/scrubber)
Local OCR (tesseract.js) finds emails, IPs, tokens, keys, cards, IBANs, paths with your user name and **QR codes**, and hides them with pixel blocks that can't be undone, all **offline**.

<a href="https://github.com/XODpedro/scrubber"><img src="https://raw.githubusercontent.com/XODpedro/scrubber/main/docs/editor.png" width="100%" alt="Screenshot Scrubber"/></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🔌 [Cable Check](https://github.com/XODpedro/cablecheck)
Is your charger or cable lying to you? Measures the power that really reaches the laptop (WMI on Windows, the negotiated USB-C PD contract on Mac) and points at the bottleneck.

<a href="https://github.com/XODpedro/cablecheck"><img src="https://raw.githubusercontent.com/XODpedro/cablecheck/main/docs/demo-result.png" width="100%" alt="Cable Check"/></a>

</td>
<td width="50%" valign="top">

#### 🚶 [Wi-Fi Walk](https://github.com/XODpedro/wifi-walk)
A Wi-Fi heatmap of your home: walk with your phone (no app, a page served by the PC), tap where you are, and it measures real latency and throughput over WebSocket and HTTP. The map fills in live.

<a href="https://github.com/XODpedro/wifi-walk"><img src="https://raw.githubusercontent.com/XODpedro/wifi-walk/main/docs/desktop.png" width="100%" alt="Wi-Fi Walk"/></a>

</td>
</tr>
</table>

### 📡 [Pulse Test](https://github.com/XODpedro/pulse-test): network diagnosis, Lag Map + PC benchmark

A desktop app for Windows, macOS and Linux (Electron) with three tools, one button each. No admin rights, no accounts, no tracking · releases built by GitHub Actions.

#### 🗺️ Lag Map (new in v0.2.0)
Follows the route to a game server **router by router** and draws it on a world map, so you see **where** the lag starts.

- System `tracert` / `traceroute` + parallel pings to every hop (TCP for servers that ignore pings), router locations and owners from IP registries
- Judges each stretch against **physics**: light in fibre needs ~1 ms per 100 km there and back, so only delay beyond the distance counts as lag
- Doesn't blame routers that are just slow to answer pings, treats private hops after the ISP as **inside the provider**, and drops router locations that are physically impossible (faster than light from you)

<a href="https://github.com/XODpedro/pulse-test"><img src="https://raw.githubusercontent.com/XODpedro/pulse-test/main/docs/lagmap-us.png" width="49%" alt="Lag Map: Madeira to Virginia"/></a>
<a href="https://github.com/XODpedro/pulse-test"><img src="https://raw.githubusercontent.com/XODpedro/pulse-test/main/docs/lagmap-hops.png" width="49%" alt="Lag Map: every router on the way"/></a>

<table>
<tr>
<td width="50%" valign="top">

#### 🌐 Network test
Tells you **what** is making your connection lag, not just how fast it is.

- Signal, band, channel and nearby networks from the OS (`netsh`, `system_profiler`, `nmcli`), plus the least crowded channel
- Latency split into **PC → router** and **router → internet**: your Wi-Fi or your provider?
- **Bufferbloat** (ping while the line is busy) and apps using bandwidth in the background

</td>
<td width="50%" valign="top">

#### 🖥️ PC benchmark
Measures the machine and gives one score (1000 = typical recent laptop).

- **CPU** single and multi-core, run in worker threads
- **Memory** bandwidth
- **Disk** sequential write and 4K random IOPS

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/XODpedro/pulse-test"><img src="https://raw.githubusercontent.com/XODpedro/pulse-test/main/docs/windows-network.png" width="100%" alt="Pulse Test network diagnosis"/></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/XODpedro/pulse-test"><img src="https://raw.githubusercontent.com/XODpedro/pulse-test/main/docs/windows-computer.png" width="100%" alt="Pulse Test PC benchmark"/></a>
</td>
</tr>
</table>

### 🧊 [DiskScape](https://github.com/XODpedro/diskscape): see where your disk space went, in 3D

Every folder is a block: the bigger and redder, the more space it eats. Click a block to open it · Electron + three.js · Windows, macOS, Linux.

- **Fast scanner** in a worker thread with limited parallel I/O: 412,000 files on a 476 GB drive in 41 s
- **3D squarified treemap**: size sets the area and height, colour shows the share (red → green), plus a block for free space
- **"Safe to clean"** finds caches, temp folders, `node_modules` and old installers; nothing is deleted without asking, and only to the trash
- **Fully offline:** every network request from the window is blocked

<a href="https://github.com/XODpedro/diskscape"><img src="https://raw.githubusercontent.com/XODpedro/diskscape/main/docs/windows-3d.png" width="100%" alt="DiskScape on a Windows drive"/></a>

### 📲 [LAN Drop](https://github.com/XODpedro/landrop): files between computers and phones over Wi-Fi

Like AirDrop, but for Windows, macOS, Linux and any phone. No cloud, no cables, no accounts · Electron · releases built by GitHub Actions.

- **Finds devices by itself** with small UDP broadcasts; drop files or whole folders on a device
- **Nothing arrives until you accept**; files stream over HTTP into `.part` files and are only kept when every byte arrived
- **Phone without an app:** scan the QR code; the phone sends photos and downloads files in the browser, protected by a fresh secret key
- **Beats client isolation:** on Windows it can turn on the PC's own Wi-Fi hotspot through the WinRT tethering API, so the phone still connects
- **Safe by default:** cleaned file names, no overwrites, nothing ever leaves your network

<table>
<tr>
<td width="68%" valign="top"><a href="https://github.com/XODpedro/landrop"><img src="https://raw.githubusercontent.com/XODpedro/landrop/main/docs/desktop.png" width="100%" alt="LAN Drop desktop app"/></a></td>
<td width="32%" valign="top"><a href="https://github.com/XODpedro/landrop"><img src="https://raw.githubusercontent.com/XODpedro/landrop/main/docs/phone.png" width="100%" alt="LAN Drop on a phone"/></a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

#### 🌌 [photon](https://github.com/XODpedro/photon)
A Monte Carlo **path tracer** in a single C++17 file.

- BVH built with the **Surface Area Heuristic**
- **Next-event estimation** with shadow rays
- Glass (Fresnel), rough metal, diffuse materials
- Thin-lens depth of field, ACES tone mapping
- Multithreaded tile renderer

</td>
<td width="50%" valign="top">
<a href="https://github.com/XODpedro/photon"><img src="https://raw.githubusercontent.com/XODpedro/photon/main/render.png" width="100%" alt="photon render"/></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🗄️ [minisql](https://github.com/XODpedro/minisql)
A **relational database engine** in plain JavaScript.

- Lexer and **Pratt parser** for SQL
- Query planner: index lookup vs full scan, `EXPLAIN`
- **Hash joins**, `GROUP BY`/`HAVING`, three-valued logic
- Constraints, atomic inserts, transactions
- 20 tests · index lookups **~440× faster** than a scan on 100k rows

</td>
<td width="50%" valign="top">

```sql
minisql> EXPLAIN SELECT * FROM users
    ...> WHERE id = 2;
┌────────┬─────────────────────────┐
│ step   │ detail                  │
├────────┼─────────────────────────┤
│ access │ INDEX LOOKUP users      │
│        │ USING users_id_idx (id) │
│ filter │ WHERE                   │
└────────┴─────────────────────────┘
```

</td>
</tr>
</table>

### 🌉 [Ponte](https://github.com/XODpedro/Ponte): my own remote desktop

Full control of a Mac from a phone, from anywhere, without third-party apps. The server only does signalling: video and input go **peer-to-peer over WebRTC**, end-to-end encrypted.

```mermaid
flowchart LR
    P["📱 Phone PWA"] -- "pairing + signalling (WebSocket)" --> S["☁️ Node.js server<br/>Express · WS · Turso"]
    M["💻 Mac agent (Electron)"] -- "pairing + signalling (WebSocket)" --> S
    P <== "screen video + mouse/keyboard<br/>WebRTC · DTLS-SRTP" ==> M
```

- **Signed pairing:** each device makes its own ECDSA P-256 key pair, and the private key never leaves it. Both sides pin each other's public key and show a 6-digit safety code, so not even the server can step in the middle.
- **Pairing rules:** one-time 8-character codes valid for 5 minutes. One Mac has one phone, and one phone can have many Macs.
- **Hardening:** tokens are stored only as hashes, code guessing is rate-limited, and the Mac shows a notification when a session starts.
- **Trackpad-style gestures** on the phone: move, click, drag, right click, scroll, pinch zoom and modifier keys.

### 🏗️ Private work: architecture

<details>
<summary><b>📷 Sports photo store</b>: e-commerce with three roles (click to expand)</summary>

<br/>

```mermaid
flowchart LR
    PH["📸 Photographer"] -- "upload" --> ST["Private staging"]
    AD["🛡️ Admin"] -- "review + publish" --> ST
    ST -- "watermark" --> CL["Cloudinary"]
    CL --> AL["Public albums"]
    CU["🛒 Customer"] -- "browse / buy" --> AL
    CU -- "order no. + MB WAY" --> API["Express API"]
    API --- DB[("SQLite")]
```
</details>

---

### 🧰 Tech stack

**Frontend**
<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
</p>

**Backend**
<p>
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white"/>
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white"/>
  <img src="https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white"/>
  <img src="https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white"/>
  <img src="https://img.shields.io/badge/Discord%20Bots-5865F2?style=for-the-badge&logo=discord&logoColor=white"/>
</p>

**Databases**
<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white"/>
  <img src="https://img.shields.io/badge/Turso-4FF8D2?style=for-the-badge&logo=turso&logoColor=black"/>
  <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black"/>
</p>

**Cloud & tools**
<p>
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black"/>
  <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

**Systems & low level**
<p>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/VHDL-Vivado-6E4C13?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/CLion-000000?style=for-the-badge&logo=clion&logoColor=white"/>
</p>

### 🧠 What I know

| Area | Topics |
|---|---|
| **Web apps** | REST APIs with Express, role-based access, file and image pipelines, payment flows, Discord bots |
| **Databases** | Relational modelling and normalisation, SQL, indexing and query plans, Firestore, graph databases (property graphs, GQL, SQL/PGQ) |
| **Graphics** | Ray tracing, Monte Carlo integration, importance sampling, BVH acceleration structures |
| **Systems** | C++ data structures, state machines, multithreading |
| **Hardware** | Combinational and sequential circuits, FSMs in VHDL on Vivado |
| **Deployment** | Render, Vercel, Railway, serverless databases, GitHub Actions |
| **Maths** | Numerical methods, discrete maths, linear programming (Simplex) |

### 🧪 Next up

- [ ] **photon**: multiple importance sampling and OBJ mesh loading
- [ ] **minisql**: B+tree indexes for range queries and subqueries
- [ ] **Ponte**: multi-monitor support and audio
- [ ] **Pulse Test**: code-signed builds, per-app bandwidth on Windows, and Lag Map reading city codes from router names
- [ ] **LAN Drop**: send to many devices at once and resume big transfers
- [ ] **DiskScape**: compare two scans to see what grew

---

### 📈 Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=XODpedro&show_icons=true&count_private=true&include_all_commits=true&theme=github_dark&hide_border=true&rank_icon=github" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=XODpedro&layout=compact&langs_count=8&theme=github_dark&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=XODpedro&theme=github-dark-blue&hide_border=true" alt="GitHub streak"/>
</p>

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake.svg"/>
  <img alt="Snake eating the contribution graph" src="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake.svg"/>
</picture>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2ea44f,50:0e75b6,100:0d1117&height=110&section=footer" alt="footer"/>
