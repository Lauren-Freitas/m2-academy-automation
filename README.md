# M2 Academy — Automation & AI Agents

Automations and AI agents I built between 2021 and 2025 for M2 Academy, a career consultancy that helps professionals land jobs in Europe. They cover lead qualification on WhatsApp, client onboarding, and CV creation and translation.

> Client data, credentials and internal IDs are not included. Screenshots show the structure of the workflows, not production data.

---

## Context

Demand from Europe was growing, and a small team handled everything by hand: answering leads on WhatsApp, sending contracts and payment links, writing and translating CVs. My job was to automate the repetitive parts so the team could spend its time with clients.

## How it evolved

| Period  | What I built | Tools |
|---------|--------------|-------|
| 2021–22 | First automations | Zapier |
| 2023    | CV generation from form answers; onboarding v1 | Make, Google Forms/Docs/Drive, OpenAI, Autentique, Notion |
| 2024–25 | Maintained the self-hosted infrastructure; lead qualification with Typebot | Docker, Portainer, Typebot, Evolution API |
| 2025    | Onboarding v2; multi-agent SDR on WhatsApp; CRM | n8n, Supabase (pgvector), Redis, Chatwoot, OpenAI, Perfex CRM |

---

## Workflows

### 1. [SDR agent on WhatsApp](automation/sdr-agent.md) (n8n)
- **Router (Chatwoot):** handles text, audio (transcribed) and images. A Redis debounce groups messages sent in a row into a single turn.
- **Agent:** keeps conversation memory in Redis and uses RAG over a Supabase vector store with the company's services, process, timelines, visas and documentation.
- **Actions:** qualifies the lead, opens a ticket or hands off to a human, and sends the consultant a lead summary before the sales call. Leads that are not a fit go to a downsell or remarketing path.

### 2. [Onboarding](automation/onboarding.md) (Make v1 → n8n v2)
- Sends the digital contract for signature and the payment link, then waits for both confirmations.
- Adds the client to the WhatsApp and Telegram groups and sends the welcome email with the intake form.
- Updates the client's stage in the CRM (Notion, later Perfex) and triggers the next steps: CV work and the referral program by email.

### 3. [CV creation and translation](automation/cv-generation.md) (Make)
- Google Forms → Google Docs template → GPT-4o → Google Drive.
- Translates the CV into English and keeps the layout. Prompts are in [`prompts/`](prompts/).

---

## Results

- **15–20 lead conversations a day** handled by the agent, including after hours
- **3–4 of every 10 leads** filtered out as not qualified before reaching the team
- Questions about process, timelines, opportunities, visas and documents answered by the agent, in conversations of up to ~10 minutes
- Response time cut from days to **at most 1 day**
- The consultant gets a lead summary before every call

---

## Lessons learned

- **Prompts:** a clear role, scope, examples and explicit handoff rules work better than prompt "tricks".
- **Messaging:** debounce and short-term memory make an agent feel natural on WhatsApp, where people send several short messages in a row.
- **Make → n8n:** more control and lower cost per execution, in exchange for running and maintaining the infrastructure.
- **Self-hosting:** backups, monitoring and billing alerts are part of the product, not an afterthought.
- **Data:** never ask clients for passwords in forms or flows; use delegated access instead.

---

## Repository

```
automation/   one page per workflow, with screenshots
prompts/      prompts used for CV translation and cover letters
```

## Contact

**Lauren Freitas** · [LinkedIn](https://www.linkedin.com/in/laurend-freitas/)
Based in Brazil · English & Portuguese
