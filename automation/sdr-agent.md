# SDR agent on WhatsApp (n8n)

An AI agent that answers and qualifies leads on WhatsApp before a human gets involved.

<img width="980" height="424" alt="SDR agent workflow in n8n" src="https://github.com/user-attachments/assets/137bb27c-ea87-4789-9b32-b65a73b841be" />

## How it works

1. **Inbound (Chatwoot):** messages arrive from WhatsApp (Evolution API) through Chatwoot. Audio is transcribed and images are described, so the agent always receives text.
2. **Debounce (Redis):** people often send several short messages in a row. The flow waits a few seconds and joins them into one turn, so the agent answers once.
3. **Agent (OpenAI, Tools Agent):**
   - Short-term memory per conversation in Redis.
   - Knowledge base with RAG over a Supabase vector store: services, process, timelines, opportunities, visas and documentation.
4. **Tools the agent can call:**
   - Qualify the lead and record the result.
   - Open a ticket or hand the conversation off to a human.
   - Send the consultant a summary of the lead before the sales call.
5. **Next step:** qualified leads go to the sales call; leads that are not a fit go to a downsell or remarketing path.

## Results

- 15–20 lead conversations a day, including after hours
- 3–4 of every 10 leads filtered out before reaching the team
- Conversations of up to ~10 minutes, with common questions answered by the agent
