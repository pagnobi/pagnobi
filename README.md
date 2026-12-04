# Hi, I'm Jacob Pagnotta 👋

Computer Engineering grad (B.Eng., University of Guelph) based in St. Catharines, Ontario.

I spent four years at **iNTERFACEWARE**, a healthcare integration software company, where I went from Technical Support Engineer to Technical Manager. I debugged integration, API and data issues for hospitals and health-IT customers, and I like fixing problems at the source: a self-serve license activation page I built cut those support tickets by about 50%.

Outside of work I build things: full-stack web apps, browser games and tools that real people use.

## 🔨 Projects

### [North Finance](https://northfinance.ca) · live budgeting app for Canadian households
Lead developer. Syncs real bank accounts and helps people track budgets, spending and net worth.
- **Backend:** Node.js, Express, PostgreSQL with migrations, real-time updates over WebSockets (Postgres LISTEN/NOTIFY)
- **Security:** JWT cookie sessions, bcrypt, email verification, password reset, rate limiting, AES-256-GCM encryption for bank tokens, signed webhook verification
- **Integrations:** Plaid API and webhooks for live bank sync; an LLM for automatic categorization and an AI advisor that only answers from the user's own data
- **Mobile:** React Native (Expo) app
- **DevOps:** Docker, Fly.io, GitHub Actions CI running ~25 test files against a real Postgres

*The code is private because it handles real financial data. Happy to walk through it in an interview.*

### [Arcane Tricks](https://pagnobi.github.io/arcane-tricks/) · [repo](https://github.com/pagnobi/arcane-tricks)
A trick-taking card game of wizards and jesters you can play in VR or the browser, solo against AI bots or online with friends.
- JavaScript, Three.js, WebXR, WebRTC for peer-to-peer multiplayer
- Automated tests (Vitest) that simulate full online games to check the rules and make sure no hidden cards leak between players

### [Cut Above](https://pagnobi.github.io/cut-above/) · [repo](https://github.com/pagnobi/cut-above)
A 3D lawn mowing game that runs in the browser, built with Three.js.

## 🧰 Skills

- **Languages:** JavaScript, TypeScript, Python, SQL, PowerShell, C#
- **Web:** Node.js, Express, React, React Native (Expo), REST APIs, WebSockets
- **Data:** PostgreSQL, SQL migrations
- **Cloud and DevOps:** Docker, Fly.io, GitHub Actions, Git
- **Integrations:** Plaid, LLM APIs, HL7 / healthcare interfaces
- **Support:** troubleshooting production systems, root-cause analysis, documentation, Jira, Confluence

## 📫 Get in touch

Open to software, support engineering and integration roles in Niagara, Hamilton, the GTA or remote in Canada.
