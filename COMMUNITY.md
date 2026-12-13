[Español](COMUNIDAD.md) · **English**

# Clawdito ecosystem rules

> **Status: draft.** This document describes how we want the ecosystem to work. Sections marked *proposal* are not decided yet and may change.

## 1. What Clawdito is

An ecosystem of open-source AI agents built on [OpenClaw](https://github.com/openclaw/openclaw), so that businesses that don't have access to AI today can use it.

The code is shared. Anyone can take an agent, improve it and sell it in their industry or region. Nobody has to go through the Clawdito core to do business.

## 2. Roles

**Builder.** Creates an industry's agent and maintains it: fixes bugs, reviews contributions and sets its direction. They are the reference for that industry within the community.

**Implementer.** Installs, configures and adapts published agents for specific businesses. They can charge for their work; price and terms are agreed directly with the business.

**Business.** Uses an agent. It can run it on its own, hire an implementer or use the managed platform.

**Clawdito core.** Maintains the shared base (`clawdito-core`), the agent template, these rules, the catalog and the hosting platform.

One person can hold several roles at once.

## 3. What is shared

- Each agent's code lives in its own repo within the `clawdito-ai` organization (or in its builder's account, linked from the catalog).
- Improvements should go back to the agent's repo so the whole ecosystem benefits.
- Each business's configuration and data are **not** shared: every installation is private.

## 4. License — *proposal*

We propose **AGPL-3.0** for ecosystem agents:

- Anyone can use, modify and sell the agent.
- Whoever offers it as a service to third parties must publish the changes they made.
- This way improvements go back to the community instead of staying closed.

The alternative under discussion is **MIT**, which allows closing modified code. Until this is decided, each repo will state its own license.

OpenClaw, the foundation the agents are built on, is MIT-licensed.

## 5. Brand

The code is open; the **Clawdito** name and logo are not. See [TRADEMARK.md](TRADEMARK.md).

## 6. What the core supports and what it doesn't

**The core takes care of:**
- `clawdito-core` and the agent template.
- The catalog and these rules.
- The agents it maintains directly.

**The core does not take care of:**
- Installations done by implementers.
- Commercial agreements between implementers and businesses.
- Agents maintained by other builders (support comes from their builder).

## 7. Commercial agreements

The community connects businesses with implementers, but **does not guarantee** anyone's work or take part in payments. Each agreement is between the parties.

## 8. Possible revenue sources for the core — *early ideas*

To keep the ecosystem sustainable, the core could offer paid services. **None of these options is defined**; they are possibilities under evaluation:

- **Managed hosting:** running agents on the Clawdito platform for businesses or implementers who don't want to manage servers.
- **Implementer support:** paid technical support for those deploying agents for their clients.

Using the code and selling it will remain free, with or without these services.

## 9. Conduct

See the [code of conduct](CODE_OF_CONDUCT.en.md).
