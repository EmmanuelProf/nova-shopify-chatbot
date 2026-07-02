# Nova — AI Shopify Support Chatbot

Production AI customer support chatbot built for Shopify e-commerce stores, deployed via n8n.

## What it does
- Classifies customer intent across 6 categories: greeting, FAQ, order lookup, returns, complaints, cancellations
- Pulls live order data directly from the Shopify API
- Escalates to a human agent via Telegram when a query needs human judgment
- Human agent replies route back into the customer's live chat widget in real time, making the handoff invisible to the customer

## Architecture
Webhook → Extract message data → OpenAI intent classifier (GPT-4o-mini) → IF-chain routing by intent → Shopify API lookup (where relevant) → Response

Separate workflow handles the human escalation loop: Telegram Trigger → session-based static data store → poll webhook → widget displays agent reply.

## Stack
n8n, OpenAI (GPT-4o-mini), Shopify Admin API, Telegram Bot API, Docker

## Status
Actively running, tested end-to-end including human escalation handoff.
