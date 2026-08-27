# Content Generation Pipeline

A multi-channel n8n content generation and approval pipeline. Drafts content
with an LLM (Gemini-style function calling, with Google Search / file-search
grounding) and routes it through Telegram groups for human review before
publishing.

## How it works

- LLM step generates content using function calling, with optional grounding
  via Google Search context and file-search context (retrieval over
  reference documents).
- Draft content is sent to specific Telegram chats for approval/review
  (multiple `chatId` destinations for different content types or channels).
- Safety settings (harm category thresholds) are configured on the LLM calls.
- Reply-markup / inline buttons are used in Telegram messages for
  approve/reject-style interaction.

## Stack
n8n · LLM w/ function calling (Gemini-style) · Google Search grounding ·
File search / retrieval context · Telegram Bot API

## Setup

1. Import `Content_Generation_Pipeline.json` into n8n.
2. Create a Telegram Bot credential and re-link it on the Telegram nodes.
3. Replace the `YOUR_TELEGRAM_CHAT_ID_*` placeholders with your own group/
   channel chat IDs.
4. Add your LLM provider credential/API key for the generation nodes.
5. If using file-search/grounding context, connect your own reference
   document store.

## Notes
Built as a personal automation project exploring multi-step LLM content
generation with function calling and human-in-the-loop review via chat.
