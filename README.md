I'm an AI engineer. I design and ship multi-tenant agent platforms end to end: backend, admin app, chat widget, evaluation and CI/CD. I work in TypeScript, Python and Go, remotely, and I speak English, Arabic and Russian.

Most of my work is in private client repositories, so here is a summary. The full stories are on [alisalloum.com](https://www.alisalloum.com).

## Selected work

- **An AI agent platform I designed and built alone** (Axioma, since November 2026, on staging). One TypeScript and PostgreSQL service runs every client's AI agents, with an admin app, a chat widget, roles, usage billing, tracing and MCP. A new agent needs only a website's address, and a test on every API route checks that one client can't reach another's data. It does the previous platform's work in a tenth of the code, passes more of its quality tests and answers a third faster. [Try the demo](https://ai.axia-platform.com/demo/?lang=en) in English, Arabic or Russian.
- **Broker platforms for Vesper and SENSE** (Axioma's clients, since May 2026). I'm the sole backend developer, in Go, of the broker apps of two real-estate developers. Each backend has over 1,100 automated tests. Four submits at the same moment make one lead in the CRM, and the second CRM was connected in two days.
- **AI agents on brands' websites** (LUUK AI, tech lead, 2025 to 2026). I built tests that run the real agent three times on each question and pass only if all three answers are right. With them I rewrote the agent: a third fewer model calls, and the slowest answers went from 12.9 to 7.0 seconds.
- **GPU inference** (LUUK AI, 2026). I took a face-photo analysis API from one GPU server to four before a partner's launch: from 55–68 to 393 analyses a minute.

## Public code

- [agent-coach](https://github.com/ali-salloum6/agent-coach): Telegram coaching bots that remember only what was really said. Code finds each memory's quote in the chat, and a second model call checks that it says so.
- [odoo-19-ports](https://github.com/ali-salloum6/odoo-19-ports): open-source Odoo modules ported from version 18 to 19, with their tests passing in CI.
- [zoo-honeypot](https://github.com/ali-salloum6/zoo-honeypot): a fake SSH server whose visitors Claude describes as wildlife. Attackers write the log, so the model gets no tools and its reply is checked before it's published.

## More

An MSc in Artificial Intelligence in progress at Innopolis University, and second author of a [KES 2024 paper](https://doi.org/10.1016/j.procs.2024.09.311) on QBoost.

I build with Claude Code and Cursor: I design the work, set the rules, review the code and run it in production.
