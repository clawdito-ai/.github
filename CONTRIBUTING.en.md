[Español](CONTRIBUTING.md) · **English**

# How to contribute

Thanks for joining. This guide applies to every `clawdito-ai` repo that doesn't have its own.

## Ways to contribute

- **Report a problem:** open an issue with the *Bug* template.
- **Request an industry:** use the *Pedido de rubro* (industry request) template. If a similar request exists, add a 👍 instead of opening a new one.
- **Improve an existing agent:** open a pull request in that agent's repo.
- **Publish a new agent:** open an issue with the *Nuevo agente* (new agent) template to coordinate before you start.

## Pull requests

1. Fork the repo and work on your own branch.
2. One PR per change. Explain what changes and why.
3. If you change the agent's behavior, update its documentation.
4. Test the change on your own installation before opening the PR.
5. The agent's builder reviews it and decides whether to merge.

## Security and data

- **Never** commit credentials, tokens, API keys, phone numbers or customer data. Use `.env` (kept out of git) and provide a `.env.example` with dummy values.
- If you committed a secret by mistake, report it right away and rotate it: removing it from the latest commit isn't enough, it stays in the history.
- To report a vulnerability, see [SECURITY.en.md](SECURITY.en.md).

## Publishing a new agent

An ecosystem agent should include:

- A README explaining what it does, for which industry and how to install it.
- A `.env.example` with every required variable.
- OpenClaw workspace files (`AGENTS.md`, `SOUL.md`, `TOOLS.md`) and their skills.
- A license stated in the repo.
- An identified responsible builder.

Once reviewed, it is added to the catalog.

## Language

The community's main language is Spanish, but issues and PRs in English are welcome. Variable and function names can be in English.
