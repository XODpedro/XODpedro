<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0e75b6,100:2ea44f&height=180&section=header&text=XODpedro&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Full-stack%20developer%20%C2%B7%20Computer%20engineering&descAlignY=58&descSize=18&animation=fadeIn" alt="header"/>

<p align="center">
  <a href="https://github.com/XODpedro">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=2800&pause=900&color=2EA44F&center=true&vCenter=true&width=620&lines=I+build+web+apps+end+to+end;Node.js+%C2%B7+SQL+%C2%B7+C%2B%2B+%C2%B7+VHDL;Wrote+a+path+tracer+from+scratch;Wrote+a+SQL+engine+from+scratch;Building+my+own+remote-desktop+app" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=XODpedro&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views"/>
  <img src="https://img.shields.io/github/followers/XODpedro?label=Followers&style=flat&color=0e75b6" alt="Followers"/>
  <img src="https://img.shields.io/badge/Focus-Full--stack-2ea44f?style=flat" alt="Focus: Full-stack"/>
  <img src="https://img.shields.io/badge/Open%20to-freelance-2ea44f?style=flat" alt="Open to freelance"/>
</p>

---

### 🔭 Open-source projects

<p align="center">
  <a href="https://github.com/XODpedro/photon"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=photon&theme=github_dark&hide_border=true" alt="photon"/></a>
  <a href="https://github.com/XODpedro/minisql"><img src="https://github-readme-stats.vercel.app/api/pin/?username=XODpedro&repo=minisql&theme=github_dark&hide_border=true" alt="minisql"/></a>
</p>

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

### 🏗️ Private work: architecture

<details>
<summary><b>🌉 Ponte</b>: my own remote-desktop app (click to expand)</summary>

<br/>

Full control of a computer from a phone, from anywhere, also over mobile data. Devices pair once with a one-time code. One phone can manage many computers, and each computer has exactly one phone.

```mermaid
flowchart LR
    P["📱 Phone client"] <-- "screen stream / input events" --> S["☁️ Relay server<br/>(Node.js on Render)"]
    S <-- "screen stream / input events" --> C["💻 Desktop agent"]
    S --- D[("Turso<br/>pairings")]
    C -. "one-time pairing code" .-> S
```

Pairings live in Turso (libSQL) instead of local SQLite, so they survive when the free-tier server sleeps.
</details>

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

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,nodejs,express,php,mysql,sqlite,firebase,cpp,git,github,vercel,discord&perline=14" alt="Tech stack"/>
</p>

<details>
<summary><b>Full list with badges</b></summary>

**Frontend** &nbsp;
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>

**Backend** &nbsp;
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"/>
<img src="https://img.shields.io/badge/Discord%20Bots-5865F2?style=flat-square&logo=discord&logoColor=white"/>

**Databases** &nbsp;
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/Turso-4FF8D2?style=flat-square&logo=turso&logoColor=black"/>
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black"/>

**Cloud & tools** &nbsp;
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>
<img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black"/>
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

**Systems** &nbsp;
<img src="https://img.shields.io/badge/C++17-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/VHDL-Vivado-6E4C13?style=flat-square"/>
<img src="https://img.shields.io/badge/CLion-000000?style=flat-square&logo=clion&logoColor=white"/>

</details>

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
- [ ] **Ponte**: lower-latency video

---

### 📈 Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=XODpedro&show_icons=true&count_private=true&include_all_commits=true&theme=github_dark&hide_border=true&rank_icon=github" alt="GitHub stats"/>
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=XODpedro&layout=compact&langs_count=8&theme=github_dark&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=XODpedro&theme=github-dark-blue&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=XODpedro&theme=github-compact&hide_border=true&area=true" alt="Activity graph"/>
</p>

### 🏆 Trophies

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=XODpedro&theme=darkhub&no-frame=true&no-bg=true&margin-w=8&column=7" alt="Trophies"/>
</p>

### 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake.svg"/>
  <img alt="Snake eating the contribution graph" src="https://raw.githubusercontent.com/XODpedro/XODpedro/output/github-snake.svg"/>
</picture>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:2ea44f,50:0e75b6,100:0d1117&height=110&section=footer" alt="footer"/>
