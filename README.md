# AI customer service agent (n8n + Gemini + Telegram)

A Telegram bot for a demo online store. It answers product, shipping and promotion questions from a Google Sheet, remembers the conversation, and hands refunds, complaints and unknown questions to a human.

![n8n workflow](images/workflow.png)

## What it does

- Answers from store data in Google Sheets, so prices can change without editing the workflow
- Replies in the customer's language
- Remembers the last 10 messages of each chat
- Writes a one-line summary and a priority to an Escalation sheet when a person is needed
- Sorts each message into one of six categories and logs it

## Example conversations

The test chats are in Indonesian.

**Shipping:** "How much is shipping to Kaohsiung? Is it free if I buy 2 hoodies?" The agent finds the NT$100 fee, adds up NT$1,780, and confirms free shipping above NT$1,500.

![Shipping chat](images/chat-shipping.png)

**Refund:** a damaged item is escalated to staff, while a tote bag price question is answered directly.

![Refund chat](images/chat-refund.png)

![Escalation sheet](images/escalation-sheet.png)

**Categories in the log:** product, shipping, return and other.

![Log with categories](images/log-categories.png)

## How it works

1. **Telegram Trigger** receives a message.
2. **Filter** skips commands that start with `/`.
3. **AI Agent** (Gemini 3.1 Flash Lite, with memory) decides whether to use a tool:
   - `Cek Info Toko` reads the store information
   - `Catat Eskalasi` records a case for staff
4. The reply is sent on Telegram, and the conversation is added to the `Log CS` sheet.

The first line of the agent's output holds the category. The workflow saves it to the log and removes it before the customer sees the reply.

## Set it up

You need an n8n instance with a public HTTPS address, a Telegram bot token from @BotFather, a Gemini API key, and a Google Sheets credential.

1. Create a Google Sheet with three tabs named `Log CS`, `Info Toko` and `Eskalasi`. Import the matching file from [`sample-data`](sample-data) into each one.
2. In n8n, import [`workflow/bot-cs-agent.json`](workflow/bot-cs-agent.json).
3. In the three Google Sheets nodes, replace `YOUR_SPREADSHEET_ID` with your spreadsheet's ID.
4. Select your own credentials in the Telegram, Gemini and Google Sheets nodes.
5. Publish the workflow and send your bot a message.

No keys, tokens or spreadsheet IDs are included in this repository.

## Hosting

My copy runs on an Oracle Cloud Ubuntu server with Docker Compose. Caddy sits in front of n8n and provides HTTPS.

## Known limits

- Only I have tested it, with demo data. There are no accuracy or time-saving figures yet.
- The promotion and complaint categories are not tested yet.
- A repeated question can create a second escalation row.
- If the model leaves out the category line, logging fails for that message, and the first line of the reply is lost.
- Memory is kept inside n8n and is lost when n8n restarts.
