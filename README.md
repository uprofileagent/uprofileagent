<div align="center">

<img src="https://uprofileai.com/favicon.png" width="72" alt="Uprofile AI" />

# Uprofile AI

**Universal identity, memory, trust, and permission infrastructure for AI agents.**

Building the user layer for the agentic web — so every AI agent knows who it's working with from the very first interaction.

[![Website](https://img.shields.io/badge/website-uprofileai.com-blue?style=flat-square)](https://uprofileai.com)
[![API](https://img.shields.io/badge/API-live-brightgreen?style=flat-square)](https://api.uprofileai.com/api/healthz)
[![X](https://img.shields.io/badge/follow-%40Uprofile__Ai-black?style=flat-square&logo=x)](https://x.com/Uprofile_Ai)

</div>

---

Every AI agent starts blind. No context. No memory. No trust signals. No idea who it's working with.

Uprofile AI is the infrastructure layer that fixes this — a single API that gives any agent persistent user identity, structured context blocks, semantic memory, 7-dimension trust scoring, and granular permission controls from day one.

---

### What We Build

| | |
|---|---|
| 🧠 **Identity** | Persistent, portable user profiles across every agent and platform |
| 📦 **Context** | Structured facts agents query in real time — preferences, expertise, style |
| 💾 **Memory** | Durable entries with importance weighting and automatic freshness decay |
| 🔒 **Trust** | 7-dimension computed trust score updated continuously per user |
| 🔑 **Permissions** | User-controlled, agent-specific, expiring access scopes |

---

### Get Started

```bash
npm install @uprofile/client
```

```ts
const client = new UprofileClient({ apiKey: process.env.UPROFILE_KEY });

await client.bootstrap({ userId: "user_123", displayName: "Aria Chen" });
await client.context.set("user_123", { timezone: "Asia/Jakarta" });
await client.memory.add("user_123", { content: "Preparing for Series A", importance: 0.9 });
const { overall } = await client.trust.score("user_123");
```

---

### Links

[uprofileai.com](https://uprofileai.com) &nbsp;·&nbsp;
[Docs](https://uprofileai.com/docs) &nbsp;·&nbsp;
[API Reference](https://uprofileai.com/api-reference) &nbsp;·&nbsp;
[SDK](https://uprofileai.com/sdk) &nbsp;·&nbsp;
[CLI](https://uprofileai.com/cli) &nbsp;·&nbsp;
[@Uprofile_Ai](https://x.com/Uprofile_Ai)

<div align="center"><sub>Built for the agentic era.</sub></div>
