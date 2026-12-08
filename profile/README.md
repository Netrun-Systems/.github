## Netrun Systems

Platform and infrastructure engineering, out of Ojai, California.

Built by **[Daniel Garza](https://www.linkedin.com/in/garza)**.

### Writing, paired with the code behind it

Each row is a write-up explaining a decision, next to the repository that lets
you check it rather than take it on faith.

| Write-up | Code |
|---|---|
| [A jury of local models, and the tests that kept it honest](https://www.netrunsystems.com/blog/a-jury-of-local-models) | [`jury-of-local-models`](https://github.com/Netrun-Systems/jury-of-local-models) — protocol, data and scoring code for five local LLMs voting blind on code answers |
| [Moving a Legacy Java WAR to a Signed, Container-Delivered Pipeline: A Case Study, Including Everything That Broke](https://www.netrunsystems.com/blog/legacy-java-modernization-case-study) | [`legacy-java-modernization-lab`](https://github.com/Netrun-Systems/legacy-java-modernization-lab) — the lab the case study was written from |

### Projects

**[`sigil-cms`](https://github.com/Netrun-Systems/sigil-cms)** — Multi-tenant
headless CMS. Tenant isolation is PostgreSQL row-level security rather than
application-layer filtering, so a missing tenant context denies rather than
leaks. GraphQL and REST, plugin system, Next.js integration. Self-hosted, MIT.

**[`sovereign-forge`](https://github.com/Netrun-Systems/sovereign-forge)** —
Deployment kit for a self-hosted Git forge and CI on lean cloud infrastructure:
Terraform, Forgejo or Jenkins, backups, and a cost model so you know what it
runs to before you start. MIT.

**[`netrun-oss`](https://github.com/Netrun-Systems/netrun-oss)** — Small Python
libraries extracted from internal FastAPI services rather than designed in the
abstract: `netrun-config`, `netrun-logging`, `netrun-auth`. Published to
[pypi.org/user/NetrunSystems](https://pypi.org/user/NetrunSystems/).

### Elsewhere

- Engineering writing — **[netrunsystems.com/blog](https://www.netrunsystems.com/blog)**
- Daniel — [LinkedIn](https://www.linkedin.com/in/garza)
