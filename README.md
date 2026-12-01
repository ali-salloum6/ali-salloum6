I'm an AI and backend engineer. I build AI agents that answer from a company's own data, connect them to CRMs and messengers, and test them before they ship. I work in Python, Go and TypeScript, and have built software since 2021.

Most of my work is in private client repositories, so here is a summary.

## Selected work

- **AI agents for business websites** (LUUK, tech lead, 2025–2026). A multi-tenant platform where each partner's agent answers from its own catalogue and documents. I built its test suite on frozen production data: a test passes only if 3 of 3 live-model runs pass (386 tests). With the suite in place I rewrote the agent loop. Empty answers fell from 9–13% to 0.2–0.5%, and model calls per answer from 2.9 to 1.9.
- **The chat widget** that puts these agents on websites and in apps, in English, Russian, Arabic and Hebrew. [Live demo](https://ai.axia-platform.com/demo/).
- **Broker platforms for Vesper and SENSE** (Axioma, 2026). The Go backend behind a mobile app and Telegram mini-apps for two real-estate developers. Each backend has about 1,000 tests, and its CRM sync turns 4 simultaneous submits into exactly one lead.
- **GPU scale-out** (2026). I took a face-photo analysis API from 1 to 4 GPU servers before a launch: from 55–68 to 393 analyses a minute, with 1,999 of 2,000 requests OK at 100 concurrent clients.

## Public code

- [agent-coach](https://github.com/ali-salloum6/agent-coach): Telegram coaching bots with long-term memory. Code keeps a memory edit only if its quote is in the message it cites. I use it daily.
- [odoo-19-ports](https://github.com/ali-salloum6/odoo-19-ports): open-source Odoo modules ported from version 18 to 19, with each module's tests passing on the official Odoo 19 image.
- [orgs-directory](https://github.com/ali-salloum6/orgs-directory): a FastAPI and PostgreSQL API with geo-radius search, migrations, API-key auth and tests.

## More

- Site and case studies: [alisalloum.tech](https://www.alisalloum.tech)
- MSc in Artificial Intelligence at Innopolis University. Second author of a [KES 2024 paper](https://doi.org/10.1016/j.procs.2024.09.311) on QBoost.

I build with AI coding agents: I design the work, set the rules, review the code and run it in production.
