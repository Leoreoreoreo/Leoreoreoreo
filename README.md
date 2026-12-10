<div align="center">

# Leo Zhang

### Software Engineer · Workflow Automation & Internal Tools · Discovery to Live System

London, UK  ·  [![Email](https://img.shields.io/badge/-Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:jinluezhang@gmail.com) [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/leozhang668)

</div>

---

I spent five years editing audiobooks. Somewhere in there I got tired of doing the same fiddly things by hand, so I built tools to do them, and my team still uses them every day. That is when it clicked: the part of the job I liked most was sitting with the people who have the problem and shipping the thing that fixes it.

In 2026 I did the same for a client: a management system for a London after-school club, from the first meeting to a live system that around 70 families use. What I deliver is workflow automation and internal tools. I build with AI coding agents: they write most of the code, and I own the requirements, the architecture, the testing and what goes live.

> *Everything I touch, I understand, change, optimise.*

---

## How I work

- I like owning a thing end to end — understanding the whole system, not just my corner of it.
- Most of what I've built started as something that annoyed me in my own day-to-day. Real problems first.
- I'm genuinely excited about AI as a development partner — I think we've barely scratched the surface of what it can do, and I lean on it a lot. At the same time I care about the fundamentals underneath: I want to understand what ships, not just that it works.
- Working on a team taught me the obvious-in-hindsight lesson: reviewing each other's code and talking things through is the foundation. Different people, different solutions — that's the point.

---

## What I'm building

### After-school club management system — *client project, live*

A London after-school club was running bookings, registers and invoices with spreadsheets and manual admin. I sat down with the manager and the finance lead, worked out how the club really runs, and shipped one app for the office, staff and parents: bookings, daily sign-in and sign-out, invoicing, matching bank payments to invoices, and messaging. It went live on 3 Sep 2026 and around 70 families use it. The code was written by AI coding agents under my direction, and a second developer did roughly 20-25% of the build. My part was requirements, architecture, the data-protection choices (it holds children's data, so access rules live in the database and were tested role by role), testing and every release. No AI inside the product: the club needed the invoices to be right.

> *Private — client project.*

### Record Shop — *Full-Stack Blazor App*

A small record shop, built end to end in C# and Blazor for my Northcoders project. Six reusable components sharing state through cascading parameters, talking to a five-endpoint REST API backed by EF Core. Full CRUD on both sides. Still polishing it.

> Frontend: [cs-record-shop-front-end](https://github.com/Leoreoreoreo/cs-record-shop-front-end) · Backend: [NC-Record-Shop-API-Mini-Project](https://github.com/Leoreoreoreo/NC-Record-Shop-API-Mini-Project)

### VEGG.TABLE — *Local Produce Marketplace (team capstone)*

Five of us built this in two and a half weeks — a peer-to-peer marketplace for local produce, on Clean Architecture. I owned the **Produce, User, and Likes** backend end to end (controllers, services, repositories, tests), did the role-based auth and password hashing, added a `/health` check, and got the API and client running together in Docker Compose. The interesting part wasn't the code — it was learning how five people's very different instincts turn into one codebase.

> Team repo: [github.com/khalosmoscato/VEGG.TABLE](https://github.com/khalosmoscato/VEGG.TABLE)

### AutoEditor — *Audio Edit Automation Pipeline*

This one came straight out of the audiobook job. A cross-platform .NET pipeline that turns handwritten edit marks into machine-readable cut lists using Whisper.net, tuned up to 95.5% token match on hour-long audio. Built with a lot of AI assistance — I drove the scope, the integration approach, and the testing (400+ xUnit tests), and reviewed everything that went in.

> *Cleaning it up for a public release.*

### Heavy Processor & Heavy Check — *the tools that started all this*

The Python tools I built at Heavy Entertainment. **Heavy Processor** (Flask) handles the boring half of post-production — ingest, metadata, delivery prep — and saved 2–3 hours per title once it was in daily use. **HeavyCheck** started as a script that ran cloud transcription jobs and prepared transcripts for QC. It is now a web tool my team uses daily: it turns master audio into text with Whisper, lines it up with the script word by word, and shows every difference on the real page with the audio one click away. Before switching engines I compared both on one full book: about 4.5 times fewer wrong differences for a reviewer to dismiss. The rule I hold it to is simple: never hide a possible real error to make the result look cleaner. Built with AI coding agents under my direction; I set the QC rules and check what it reports. Both internal, so no public repo, but they're the reason I'm here.

> *Private — internal Heavy Entertainment tools.*

---

## Tech

**Languages**

![C#](https://img.shields.io/badge/-C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=microsoftsqlserver&logoColor=white)

**Backend & Frameworks**

![.NET](https://img.shields.io/badge/-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/-ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework](https://img.shields.io/badge/-Entity%20Framework-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Blazor](https://img.shields.io/badge/-Blazor-512BD4?style=flat-square&logo=blazor&logoColor=white)
![Flask](https://img.shields.io/badge/-Flask-000000?style=flat-square&logo=flask&logoColor=white)

**Cloud, APIs & DevOps**

![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)

**Testing**

![xUnit](https://img.shields.io/badge/-xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![NUnit](https://img.shields.io/badge/-NUnit-007ACC?style=flat-square&logoColor=white)

---

## A bit of background

| | |
|---|---|
| **Heavy Entertainment Ltd** *(Nov 2019 – present)* | Audiobook editor → workflow automation. 600+ titles, 7,500+ hours. |
| **Northcoders** *(Mar – Jun 2026)* | C# Software Development bootcamp. |
| **UCL** *(2019 – 2020)* | MSc Scientific Computing (Merit). |

---

## What I'm after

I'm looking for the next thing — somewhere I can keep finding problems worth solving and build software people actually use. Backend, full-stack, automation, internal tooling; open to where the interesting work is. Based in London, up for change, and keen to build something with a team.

If any of that sounds like your kind of thing, say hello.

<div align="center">

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jinluezhang@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/leozhang668)

</div>
