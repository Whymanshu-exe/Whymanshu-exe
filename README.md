<h1 align="center">himanshu@workstation</h1>

<p align="center">
  <img src="assets/space.svg" alt="Cargo freighter carrying api, redis, db and worker containers through deep space" width="900" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-GNU%2FLinux-1f2937?style=flat-square&logo=linux&logoColor=white" alt="GNU/Linux" />
  <img src="https://img.shields.io/badge/Distro-Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/WM-Hyprland-2A81D1?style=flat-square&logo=hyprland&logoColor=white" alt="Hyprland" />
  <img src="https://img.shields.io/badge/Certified-SAP-0FAAFF?style=flat-square&logo=sap&logoColor=white" alt="SAP certified" />
</p>

```bash
       .--.           himanshu@workstation
      |o_o |          --------------------
      |:_/ |          OS: Ubuntu GNU/Linux
     //   \ \         WM: Hyprland
    (|     | )        Role: CS student · SAP consultant
   /'\_   _/`\        Focus: backend · systems · cloud
   \___)=(___/        Skill: FAFO
```

## `$ ls /usr/bin`

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,git,js,nodejs,express,react,postgres,redis,prisma,docker,nginx,aws,githubactions,vercel&perline=8&theme=dark" alt="Linux, Ubuntu, Bash, Git, JavaScript, Node.js, Express, React, PostgreSQL, Redis, Prisma, Docker, Nginx, AWS, GitHub Actions, Vercel" />
</p>

## `$ systemctl status lie.service`

```bash
● lie.service - Learning Intelligence Engine
     Active: active (running) — built solo
     Source: github.com/Whymanshu-exe/LIE
       Live: lie.hiimanshu.me
```

Full-stack learning platform with Google sign-in, role-based access, classrooms and quizzes, plus APEX: learning-material ingestion and AI-generated quiz decks processed in the background by a Redis/BullMQ worker.

```mermaid
flowchart LR
    U[User] --> FE["React / Vite<br/>Vercel"]
    FE --> NG["Nginx<br/>EC2"]
    NG --> API["Express 5 API"]
    API --> PG[(PostgreSQL)]
    API -->|enqueue| R[(Redis/BullMQ)]
    R --> W[Worker]
    W --> PG
```

```mermaid
flowchart LR
    P["git push"] --> GA["GitHub Actions"]
    GA --> IMG["GHCR image<br/>latest + sha"]
    C["EC2 cron · every 2 min"] -->|check digest| IMG
    IMG -->|pull on change| DEP["prisma migrate deploy<br/>docker compose up -d"]
```

## `$ ls ~/projects`

| Project | About | Stack | Repo |
| --- | --- | --- | --- |
| [LIE](https://github.com/Whymanshu-exe/LIE) | Learning Intelligence Engine — full-stack learning platform with classrooms, quizzes and APEX personalized learning | Express 5, React/Vite, Prisma, PostgreSQL, Redis/BullMQ, Docker, GHCR, EC2 | [github.com/Whymanshu-exe/LIE](https://github.com/Whymanshu-exe/LIE) · [lie.hiimanshu.me](https://lie.hiimanshu.me) |
| [Inventory-Management](https://github.com/Whymanshu-exe/INVENTORY_MANAGEMENT) | ABAP RAP backend project for inventory management, built from database table to Fiori Elements preview | ABAP RAP, CDS View Entities, OData V4, Fiori Elements | [github.com/Whymanshu-exe/INVENTORY_MANAGEMENT](https://github.com/Whymanshu-exe/INVENTORY_MANAGEMENT) |

## `$ tail -f ~/currently-learning.log`

```bash
[ OK ] ABAP
[ OK ] Networking
[ OK ] Shell Scripting
[ OK ] Algorithms
[ .. ] System Design
[ .. ] Autonomous Enterprise
```

## `$ xdg-open`

<p align="center">
  <a href="https://www.linkedin.com/in/himanshu-mishra-389085373"><img src="https://img.shields.io/badge/LinkedIn-himanshu%20mishra-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://medium.com/@mishrahimanshu7372"><img src="https://img.shields.io/badge/Medium-@mishrahimanshu7372-12100E?style=flat-square&logo=medium&logoColor=white" alt="Medium" /></a>
</p>

```bash
himanshu@workstation:~$ xdg-open ~/links
opening linkedin.com/in/himanshu-mishra-389085373 ... done
opening medium.com/@mishrahimanshu7372 ... done
himanshu@workstation:~$ logout. (just kidding, I never close my terminal)
```
