# Andrew Berezovskyi

**Software Developer · Systems Programming & Backend Engineering**

I'm a bachelor's student at Igor Sikorsky Kyiv Polytechnic Institute building an independent operating system in Rust, backend APIs, database-driven applications, and full-stack software. My interests also include computer networks and industrial automation.

<a href="https://andrew-berezovskyi.github.io/portfolio/"><img src="./assets/icons/globe.svg" width="18" height="18" alt="Website icon">&nbsp;<strong>Portfolio</strong></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/andrew-berezovskyi-83131a397/"><img src="./assets/icons/linkedin.svg" width="18" height="18" alt="LinkedIn logo">&nbsp;<strong>LinkedIn</strong></a>

## Featured project — B-nix OS

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/bnix-logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/bnix-logo-light.svg">
  <img alt="B-nix OS" src="./assets/bnix-logo-light.svg" width="224">
</picture>

An independent x86-64 desktop operating system with a custom modular monolithic Rust kernel, developed independently of Linux. I created B-nix OS and work with its development team to advance the native system architecture and original Silver Birch desktop environment.

- **Verified in QEMU:** UEFI/Limine boot, physical memory and paging, isolated Ring 3 processes, native system calls, ELF64 loading, initramfs, and an interactive serial shell.
- **In development:** Silver Birch's shared Rust renderer and UI toolkit have working host-side previews and native-memory verification. Production SMP scheduling, persistent storage, native graphical display and input still require integration.
- **Roadmap:** native networking and application services, with Linux and Windows application compatibility as long-term research goals.

<img src="./assets/icons/rust.svg" width="18" height="18" alt="Rust logo">&nbsp;Rust · x86-64 assembly · UEFI · Limine · <img src="./assets/icons/qemu.svg" width="18" height="18" alt="QEMU logo">&nbsp;QEMU · Cargo

**[Repository](https://github.com/andrew-berezovskyi/B-nix-OS)** · **[Official website](https://andrew-berezovskyi.github.io/B-nix-OS/)** · [Roadmap](https://github.com/andrew-berezovskyi/B-nix-OS/blob/main/ROADMAP.md) · [Verified status](https://github.com/andrew-berezovskyi/B-nix-OS/blob/main/docs/STATUS.md)

## Selected projects

### Full-stack development

#### <img src="./assets/projects/playboard.svg" width="26" height="26" alt="PlayBoard logo"> [PlayBoard](https://github.com/andrew-berezovskyi/PlayBoard)

Bilingual board-game platform with lessons, matchmaking, live games and a Vue storefront.

**Status:** Public beta · automated build, integration and browser checks.

<img src="./assets/icons/typescript.svg" width="18" height="18" alt="TypeScript logo">&nbsp;TypeScript · <img src="./assets/icons/react.svg" width="18" height="18" alt="React logo">&nbsp;React · <img src="./assets/icons/vuejs.svg" width="18" height="18" alt="Vue 3 logo">&nbsp;Vue 3 · <img src="./assets/icons/fastify.svg" width="18" height="18" alt="Fastify logo">&nbsp;Fastify · <img src="./assets/icons/socketio.svg" width="18" height="18" alt="Socket.IO logo">&nbsp;Socket.IO · <img src="./assets/icons/php.svg" width="18" height="18" alt="PHP/PDO logo">&nbsp;PHP/PDO · <img src="./assets/icons/postgresql.svg" width="18" height="18" alt="PostgreSQL logo">&nbsp;PostgreSQL · <img src="./assets/icons/docker.svg" width="18" height="18" alt="Docker logo">&nbsp;Docker

**[Repository](https://github.com/andrew-berezovskyi/PlayBoard)** · **[Live demo](https://playboard-rc19.onrender.com/)**

#### <img src="./assets/projects/book.svg" width="26" height="26" alt="Workshop icon"> [SkillBridge](https://github.com/andrew-berezovskyi/SkillBridge)

Server-rendered workshop discovery and enrollment application with organizer workflows, capacity constraints and transactional updates.

**Status:** Educational project · automated tests and local Docker environment.

<img src="./assets/icons/python.svg" width="18" height="18" alt="Python logo">&nbsp;Python · <img src="./assets/icons/django.svg" width="18" height="18" alt="Django logo">&nbsp;Django · <img src="./assets/icons/htmx.svg" width="18" height="18" alt="HTMX logo">&nbsp;HTMX · <img src="./assets/icons/bootstrap.svg" width="18" height="18" alt="Bootstrap logo">&nbsp;Bootstrap · <img src="./assets/icons/sqlite.svg" width="18" height="18" alt="SQLite logo">&nbsp;SQLite

**[Repository](https://github.com/andrew-berezovskyi/SkillBridge)**

### Backend & API engineering

#### <img src="./assets/projects/calendar.svg" width="26" height="26" alt="Booking calendar icon"> [Conference Room Booking API](https://github.com/andrew-berezovskyi/Conference-Booking-API)

REST API for availability, time-slot bookings, pricing and utilization reports, with transactional overlap prevention.

**Status:** Tested educational reference implementation.

<img src="./assets/icons/python.svg" width="18" height="18" alt="Python standard library logo">&nbsp;Python standard library · <img src="./assets/icons/sqlite.svg" width="18" height="18" alt="SQLite logo">&nbsp;SQLite · <img src="./assets/icons/openapi.svg" width="18" height="18" alt="OpenAPI logo">&nbsp;OpenAPI · <img src="./assets/icons/docker.svg" width="18" height="18" alt="Docker logo">&nbsp;Docker

**[Repository](https://github.com/andrew-berezovskyi/Conference-Booking-API)**

#### <img src="./assets/projects/pulse.svg" width="26" height="26" alt="Equipment monitoring icon"> [Equipment-Monitoring](https://github.com/andrew-berezovskyi/Equipment-Monitoring)

University team Web API for equipment registration, measurements, threshold warnings and maintenance planning.

**Status:** Containerized coursework · SQLite and PostgreSQL integration checks.

<img src="./assets/icons/csharp.svg" width="18" height="18" alt="C# logo">&nbsp;C# · <img src="./assets/icons/dotnetcore.svg" width="18" height="18" alt="ASP.NET Core logo">&nbsp;ASP.NET Core · EF Core · <img src="./assets/icons/postgresql.svg" width="18" height="18" alt="PostgreSQL logo">&nbsp;PostgreSQL · xUnit · Testcontainers · <img src="./assets/icons/docker.svg" width="18" height="18" alt="Docker Compose logo">&nbsp;Docker Compose

**[Repository](https://github.com/andrew-berezovskyi/Equipment-Monitoring)**

### Database & desktop engineering

#### <img src="./assets/projects/database.svg" width="26" height="26" alt="Database icon"> [Meridian Hotels](https://github.com/andrew-berezovskyi/Meridian-Hotels)

Windows desktop application and SQL Server database for hotel availability, bookings, payment summaries and transactional tariff updates.

**Status:** Database programming coursework · automated installation and rollback checks.

<img src="./assets/icons/csharp.svg" width="18" height="18" alt="C# logo">&nbsp;C# · <img src="./assets/icons/dot-net.svg" width="18" height="18" alt=".NET logo">&nbsp;.NET · Windows Forms · ADO.NET · T-SQL · <img src="./assets/icons/microsoftsqlserver.svg" width="18" height="18" alt="SQL Server logo">&nbsp;SQL Server

**[Repository](https://github.com/andrew-berezovskyi/Meridian-Hotels)**

## Technology stack

**Programming languages**

<img src="./assets/icons/rust.svg" width="20" height="20" alt="Rust logo">&nbsp;Rust · <img src="./assets/icons/python.svg" width="20" height="20" alt="Python logo">&nbsp;Python · <img src="./assets/icons/csharp.svg" width="20" height="20" alt="C# logo">&nbsp;C# · <img src="./assets/icons/typescript.svg" width="20" height="20" alt="TypeScript logo">&nbsp;TypeScript · <img src="./assets/icons/javascript.svg" width="20" height="20" alt="JavaScript logo">&nbsp;JavaScript · <img src="./assets/icons/php.svg" width="20" height="20" alt="PHP logo">&nbsp;PHP · SQL · x86-64 assembly · <img src="./assets/icons/c.svg" width="20" height="20" alt="C (legacy kernel work) logo">&nbsp;C (legacy kernel work)

**Systems programming**

<img src="./assets/icons/rust.svg" width="20" height="20" alt="Rust logo">&nbsp;Rust · <img src="./assets/icons/qemu.svg" width="20" height="20" alt="QEMU logo">&nbsp;QEMU · UEFI · Limine · Cargo · WSL2

**Backend engineering**

<img src="./assets/icons/dotnetcore.svg" width="20" height="20" alt="ASP.NET Core logo">&nbsp;ASP.NET Core · EF Core · <img src="./assets/icons/django.svg" width="20" height="20" alt="Django logo">&nbsp;Django · <img src="./assets/icons/fastify.svg" width="20" height="20" alt="Fastify logo">&nbsp;Fastify · <img src="./assets/icons/socketio.svg" width="20" height="20" alt="Socket.IO logo">&nbsp;Socket.IO · REST · <img src="./assets/icons/openapi.svg" width="20" height="20" alt="OpenAPI logo">&nbsp;OpenAPI

**Frontend development**

<img src="./assets/icons/react.svg" width="20" height="20" alt="React logo">&nbsp;React · <img src="./assets/icons/vuejs.svg" width="20" height="20" alt="Vue logo">&nbsp;Vue · <img src="./assets/icons/astro.svg" width="20" height="20" alt="Astro logo">&nbsp;Astro · <img src="./assets/icons/html5.svg" width="20" height="20" alt="HTML logo">&nbsp;HTML · <img src="./assets/icons/css3.svg" width="20" height="20" alt="CSS logo">&nbsp;CSS · <img src="./assets/icons/bootstrap.svg" width="20" height="20" alt="Bootstrap logo">&nbsp;Bootstrap · <img src="./assets/icons/htmx.svg" width="20" height="20" alt="HTMX logo">&nbsp;HTMX

**Databases**

<img src="./assets/icons/postgresql.svg" width="20" height="20" alt="PostgreSQL logo">&nbsp;PostgreSQL · <img src="./assets/icons/microsoftsqlserver.svg" width="20" height="20" alt="SQL Server logo">&nbsp;SQL Server · <img src="./assets/icons/sqlite.svg" width="20" height="20" alt="SQLite logo">&nbsp;SQLite · ADO.NET

**Tools & platforms**

<img src="./assets/icons/git.svg" width="20" height="20" alt="Git logo">&nbsp;Git · <img src="./assets/icons/githubactions.svg" width="20" height="20" alt="GitHub Actions logo">&nbsp;GitHub Actions · <img src="./assets/icons/docker.svg" width="20" height="20" alt="Docker Compose logo">&nbsp;Docker Compose · <img src="./assets/icons/linux.svg" width="20" height="20" alt="Linux/WSL2 logo">&nbsp;Linux/WSL2 · <img src="./assets/icons/windows11.svg" width="20" height="20" alt="Windows logo">&nbsp;Windows · xUnit

## Education

**Igor Sikorsky Kyiv Polytechnic Institute** — Bachelor's degree in progress, expected graduation in 2028.
