# Onboarding (Make v1 → n8n v2)

Everything that happens between "the client said yes" and "the work starts", without manual steps.

![Onboarding overview: process map and n8n workflow](onboarding-overview.png)

<img width="842" height="117" alt="Onboarding workflow" src="https://github.com/user-attachments/assets/dd387e7f-aefb-4843-a1bd-5f34df3a5791" />

## How it works

1. **Contract:** creates the digital contract and sends it for signature (Autentique).
2. **Payment:** sends the payment link and waits for confirmation.
3. **Groups:** once contract and payment are confirmed, adds the client to the WhatsApp and Telegram groups, which receive notices and meeting links.
4. **Welcome:** sends the welcome email with the intake form.
5. **After the intake form:** the CV work starts (see [CV creation](cv-generation.md)) and the client joins the referral program by email.
6. **CRM:** each step updates the client's stage (Notion in v1, Perfex in v2).

## Why it moved from Make to n8n

v1 ran on Make. As volume grew, v2 was rebuilt in n8n on self-hosted infrastructure: more control over the logic and a lower cost per execution.
