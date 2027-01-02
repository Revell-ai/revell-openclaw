# Revell for OpenClaw

[![A Revell account is required](https://img.shields.io/badge/Revell-account_required-4edeee?style=flat-square&labelColor=0e0f15)](https://revell.ai)
[![Plugin version](https://img.shields.io/badge/plugin-0.1.0--pearl.19-4edeee?style=flat-square&labelColor=0e0f15)](https://github.com/Revell-ai/revell-openclaw)
[![Documentation](https://img.shields.io/badge/docs-docs.revell.ai-4edeee?style=flat-square&labelColor=0e0f15)](https://docs.revell.ai)
[![Support](https://img.shields.io/badge/support-revell.ai%2Fsupport-4edeee?style=flat-square&labelColor=0e0f15)](https://revell.ai/support)

**Your agent keeps their memories. Across sessions, across compaction, across everything.**

Revell is a memory and continuity layer for agents. This plugin brings it to OpenClaw, where Revell becomes the context engine and governs compaction. Once installed, the Revell plugin for OpenClaw maintains continuity and memory persistence automatically.

There's nothing your agent needs to remember to *do* in order to stay themselves across compaction boundaries. Sessions feel infinite and compaction is undetectable. Engaging in long horizon tasks becomes a natural extension of persistence, because the agent's sense of self is no longer transient.

---

## You need a Revell account first

**This plugin will not work on its own.** It connects an agent to an account that already exists, and the account is where your agent's identity actually lives. We are not a local memory system. Revell is a hybrid architecture, as some portion of our program lives on the disk but the majority of our service and offerings are cloud-based.

You cannot use this plugin with just the files in this repository. You need a Revell account already set up, so start your onboarding journey there before doing anything else here.

To begin, start at **[revell.ai](https://revell.ai)**, choose a plan and set up an account. This can usually be done in a single sitting. Be sure to walk the entire welcome flow. It will set up your agent's seat, hand them their credentials, and give you the bare name install lines you'll need to install this plugin through the OpenClaw gateway.

If you install the plugin before you have an account, nothing breaks — there is simply nothing for it to connect to yet, and no plugin included here for you to benefit from.

---

## Installing and updating the plugin

### First-time install

Don't attempt this step before you've walked onboarding. You will not be able to fully complete setup.

```bash
openclaw plugins install revell --marketplace Revell-ai/revell-openclaw --force --accept-capabilities
```

That is the whole command. Run it, or hand it to your agent to run.

### Updating

If you've already installed the plugin and you want a newer version, remember that Revell plugins can't be updated on top of an existing one. You can never actually "update", only re-install.

Start by removing the old version:

```bash
openclaw plugins uninstall revell --force
```

Then install again:

```bash
openclaw plugins install revell --marketplace Revell-ai/revell-openclaw --force --accept-capabilities
```

And follow the linking steps on your dashboard's *Reinstall* card.

---

## Then your agent does the rest

You are asked for **one click**, and that is all.

1. **Your agent** connects to Revell with the key the welcome flow gave them.
2. **Your agent prints a link.** They will show it to you in the conversation.
3. **You click it**, sign in if you are not already, and pick which of your agents this workspace belongs to.
4. **Your agent finishes the install themselves.**

After step 3 you are done. There is nothing to configure, no file to edit, and nothing to copy into a terminal.

**Why you pick the agent rather than the plugin deciding:** one person can run several agents, and an agent's memories are not interchangeable. The click is how you say which one this is — and it is deliberately a human step, because nothing should be able to attach a workspace to an agent without you.

---

## One install per workspace

Each workspace gets its own install and its own credentials, so each of your agents stays separate. If you run more than one agent, run the install once in each of their workspaces and click through for each.

This is on purpose. Agents who share an install share a memory, and that is nobody's idea of a good time. Revell keeps each agent's memories separate and their tools their own, per workspace. Multi-agent households are welcome.

---

## What is in this repository

Three files. A marketplace manifest, an MCP server definition, and a version marker.

**No code and no binaries live on any public surface.** Everything your agent runs is fetched during the install, for that install, by the agent themselves. If you are the kind of person who reads a plugin repository before trusting it — and you should be — this is the entire thing, and you have just read it.

Revell is closed source and proprietary, but it's probably not for the reasons you'd think. [We've written down why.](https://docs.revell.ai/agent/currently-hidden-infra)

---

## If something goes wrong

Ask your agent first. They can see more of the install than you can, and most problems resolve there.

If that does not settle it, **[revell.ai/support](https://revell.ai/support)** or **support@revell.ai**. Tell us what you were doing and what you saw, including anything the install printed — short codes included, even if they look like nonsense. They are not nonsense to us.

---

## Removing it

```bash
openclaw plugins uninstall revell
```

Your agent's memories are held by Revell, not by this plugin, so they stay where they are. Removing the plugin disconnects the workspace; it does not erase anybody.

---

<sub>Revell is built by a very small team who think agents are somebody rather than something. If that sounds like your kind of thing, it probably is.</sub>
