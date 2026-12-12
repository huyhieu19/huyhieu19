<div align="center">

<!-- Header Banner matching Portfolio (#11071F -> #2B1250 -> #763CAC) -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:11071F,50:2B1250,100:763CAC&height=200&section=header&text=Hi%20there,%20I'm%20John%20(Huy%20Hieu)%20👋&fontSize=38&fontColor=FFFFFF&fontAlignY=38&desc=Back-end%20Software%20Engineer%20%E2%80%A2%20Building%20systems%20that%20scale&descSize=18&descColor=C084FC&descAlignY=62" width="100%" alt="Header Banner" />

<!-- Animated Role Subtitle matching portfolio.ts -->
<a href="https://huyhieu19.github.io/portfolio/">
  <img src="https://readme-typing-svg.demolab.com?font=Plus+Jakarta+Sans&weight=600&size=21&pause=1400&color=A855F7&center=true&vCenter=true&width=640&lines=Software+Engineer+%40+AvePoint;Back-end+Developer+%E2%80%A2+C%23+%26+.NET;Building+Enterprise+EduTech+Platforms;Because+reliable+architecture+powers+every+great+experience." alt="Typing SVG" />
</a>

<br />

<!-- Primary Personal Brand Portfolio CTA -->
<a href="https://huyhieu19.github.io/portfolio/" target="_blank">
  <img src="https://img.shields.io/badge/🌐_Personal_Portfolio-huyhieu19.github.io/portfolio-763CAC?style=for-the-badge&labelColor=11071F" alt="Personal Portfolio" />
</a>
<a href="mailto:huyhieuit.work@gmail.com">
  <img src="https://img.shields.io/badge/Email-huyhieuit.work%40gmail.com-A855F7?style=for-the-badge&logo=gmail&logoColor=white&labelColor=11071F" alt="Email" />
</a>
<a href="https://github.com/huyhieu19">
  <img src="https://img.shields.io/badge/GitHub-huyhieu19-6D28D9?style=for-the-badge&logo=github&logoColor=white&labelColor=11071F" alt="GitHub" />
</a>

</div>

<br />

---

## About

I'm **John (Nguyen Huy Hieu)**, a **Back-end Software Engineer** based in **Hanoi, Vietnam** with **4+ years of experience** building educational software management systems and scalable SaaS platforms.

- Currently working as a **Software Engineer at [AvePoint](https://www.avepoint.com/)**
- Key contributor to enterprise academic & lifelong learning platforms for **[NUS Singapore (L3AP)](https://l3ap.nus.edu.sg/)**
- Focused on **C#, .NET, Clean Architecture, PostgreSQL**, REST APIs, caching, and transactional workflows
- Portfolio: **[https://huyhieu19.github.io/portfolio/](https://huyhieu19.github.io/portfolio/)**
- Contact: **[huyhieuit.work@gmail.com](mailto:huyhieuit.work@gmail.com)**

For a detailed overview of my experience and projects, visit **[huyhieu19.github.io/portfolio](https://huyhieu19.github.io/portfolio/)**.

---

## 🛠️ Tech Stack

<div align="center">

**Backend & Data**

![C#](https://img.shields.io/badge/C%23-9B4F96?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MQTT / IoT](https://img.shields.io/badge/MQTT_%2F_IoT-10B981?style=for-the-badge&logo=eclipse-mosquitto&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=0B1020)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=0B1020)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## Architecture & Engineering Focus

| Area | Focus & Practices |
| :--- | :--- |
| **Distributed Systems & Messaging** | Event-Driven, Outbox Pattern, Idempotency, Retry/DLQ, RabbitMQ / MQTT |
| **Database & Performance** | PostgreSQL Tuning, Execution Plans, Indexing, Caching Strategies, Transactions |
| **Cloud, CI/CD & Containers** | Docker, Nginx, GitHub Actions, Cloud-ready SaaS Deployment |
| **Observability & Reliability** | Structured Logging, Health Checks, OpenTelemetry, Resilience Patterns |
| **Testing & Quality** | Clean Architecture, FluentValidation, Unit & Integration Testing |
| **Auth & Security** | RBAC, OAuth 2.0 / OIDC, JWT, OWASP Best Practices |

---

## Featured Projects

| Project | Category | Technical Highlights | Stack & Links |
| :--- | :--- | :--- | :--- |
| **MStore — Retail & POS System** | `Featured Project` | 4-layer **Clean Architecture** (Domain/Application/Infrastructure/API); **Domain Events** + transactional stock, batch expiry & price history consistency; **FluentValidation** pipelines. | `C#` `.NET` `PostgreSQL` `React` `TypeScript`<br />[Portfolio Details](https://huyhieu19.github.io/portfolio/#lab) |
| **[NUS L3AP — Academic Portal](https://l3ap.nus.edu.sg/)** | `Enterprise EduTech` | Core academic workflow APIs with strict multi-role **RBAC**; **PostgreSQL** query tuning and transactional workflows; backward-compatible SaaS API maintenance at **AvePoint**. | `C#` `.NET` `PostgreSQL` `REST API` `JavaScript`<br />[Live Portal](https://l3ap.nus.edu.sg/) · [AvePoint](https://www.avepoint.com/) |
| **Smart Agriculture & IoT Automation** | `IoT & Automation` | Decoupled telemetry & device commands via **MQTT** pub/sub; background job scheduling for automated irrigation & threshold alerts; 3-repo split with clear protocol contracts. | `C# .NET` `MQTT` `SQL Server` `Mobile App` `IoT`<br />[Backend](https://github.com/huyhieu19/AgriculturalManagement) · [Mobile](https://github.com/huyhieu19/AgriculturalManagement-MobileApp) · [IoT](https://github.com/huyhieu19/AgriculturalManagerment_IoT) |

### High-Level Architecture Flows

```mermaid
flowchart LR
  subgraph MStore["MStore (Clean Architecture)"]
    M1["React / TS SPA"] --> M2[".NET API + FluentValidation"]
    M2 --> M3["Domain Events & Handlers"]
    M3 --> M4[("PostgreSQL")]
  end
```

```mermaid
flowchart LR
  subgraph L3AP["NUS L3AP (Enterprise EduTech)"]
    L1["Web Client"] --> L2[".NET REST Services + RBAC"]
    L2 --> L3[("Redis Cache")]
    L2 --> L4[("PostgreSQL")]
  end
```

```mermaid
flowchart LR
  subgraph IoT["Smart Agriculture & IoT"]
    I1["IoT Nodes"] <--> I2["MQTT Broker"]
    I2 <--> I3[".NET API & Scheduler"]
    I3 --> I4[("SQL Server")]
    I3 <--> I5["Mobile App"]
  end
```

---

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=huyhieu19&show_icons=true&bg_color=11071F&title_color=A855F7&icon_color=C084FC&text_color=E2E8F0&border_color=3B1E66&hide_border=false" alt="HuyHieu GitHub Stats" />
  <img height="165" src="https://github-readme-streak-stats.herokuapp.com?user=huyhieu19&background=11071F&border=3B1E66&stroke=3B1E66&ring=A855F7&fire=C084FC&currStreakNum=FFFFFF&sideNums=E2E8F0&currStreakLabel=A855F7&sideLabels=C084FC&dates=94A3B8" alt="HuyHieu GitHub Streak" />
</div>

<br />

---

<div align="center">

### 🤝 Let's Connect

Have a project or opportunity in mind? Feel free to reach out or explore my portfolio!

[![Portfolio](https://img.shields.io/badge/Portfolio-huyhieu19.github.io/portfolio-763CAC?style=flat-square&logo=googlechrome&logoColor=white)](https://huyhieu19.github.io/portfolio/)
[![Email](https://img.shields.io/badge/Email-huyhieuit.work%40gmail.com-A855F7?style=flat-square&logo=gmail&logoColor=white)](mailto:huyhieuit.work@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-@huyhieu19-1A0B2E?style=flat-square&logo=github&logoColor=white)](https://github.com/huyhieu19)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:763CAC,50:2B1250,100:11071F&height=90&section=footer" width="100%" alt="Footer Wave" />

</div>
