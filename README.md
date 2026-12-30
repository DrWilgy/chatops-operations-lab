# chatops-operations-lab
A self-contained lab showcasing ChatOps engineering, operational automation and production safeguards. Inspired by tooling I developed and maintained during my time as a SaaS Operations Engineer at Cisco.

**Status — design only.** The application and containers are not yet implemented. The lab will use synthetic customers and local services. It will require no enterprise accounts.

## The demo we’re building

Type `@bot voiceconfig` to open an inline form. Select US, customer ACME-001 and organization ORG-1001. Enter an assignment ID for one seat or leave it blank to preview and confirm a change to every seat.

An operator asks the bot to enable voicemail for ACME-001. Follow the request from chat to a change ticket, inspect the configuration before and after execution, then try a failure where the change succeeds but the ticket update fails. How would you tell whether it’s safe to retry?

The goal is to run the lab with `docker compose up --build` and investigate both outcomes in a browser within five minutes.

- [Architecture and execution flow](docs/architecture.md)
- [Requirements and acceptance tests](docs/requirements.md)
- [Why the runner never rolls back an entire configuration](docs/decisions/001-change-scope.md)

This independent simulation uses AI-assisted drafting and development. It contains no employer code or customer records.
