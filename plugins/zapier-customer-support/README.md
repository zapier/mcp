# Zapier for Customer Support

Zapier for Customer Support helps a support team work the queue from Claude. It finds tickets and reads their history, drafts replies for agent approval, looks up the customer's subscription, shipment or account, escalates bugs to engineering, flags urgent tickets and sends a daily digest. Do any of it once from a chat, or have Claude set it up as an automation that runs for every new ticket.

## What you can ask

| Skill | Try asking |
|---|---|
| `ticket-lookup-reply` | "Find ticket 48213 in Zendesk and draft a reply that explains the refund timeline." |
| `customer-context` | "Before I reply, is this customer's Recharge subscription active, and where's their last ShipStation shipment?" |
| `escalate-to-engineering` | "Turn this ticket into a GitHub issue with the steps to reproduce, and note the link on the ticket." |
| `urgent-ticket-alerts` | "Tell me in Slack whenever a new Zendesk ticket mentions an outage or a refund." |
| `daily-ticket-digest` | "Every weekday at 8 AM, email me the open tickets and the five oldest." |
| `support-setup` | "Connect Zendesk and Slack and show me today's queue." |

## Works with

- **Help desks:** Zendesk, Freshdesk, Help Scout, Intercom, Front, Gorgias, Kustomer, ConnectWise Manage, Re:amaze, HappyFox, Groove
- **Live chat and shared inboxes:** Crisp, Tidio, LiveChat, Olark, Missive, LiveAgent
- **Customer context:** Recharge, ShipStation, Vitally, Shopify, Totango
- **Engineering and alerts:** GitHub, GitLab, Shortcut, Slack, PagerDuty
- **Feedback and help center:** Nicereply, Survicate, Qualtrics, Canny, Document360, Podium

Plus 10,000+ other apps on Zapier.

## Setup

1. Add Zapier for Customer Support from Claude's plugin directory, or in Claude Code run `/plugin marketplace add zapier/marketplace`, then `/plugin install customer-support@zapier`.
2. Sign in to Zapier when Claude asks, and connect the apps you use.
3. Say "Set up our support stack." Claude connects your help desk and Slack, then shows today's open queue.

## What it sends and where

This plugin is a set of skills (plain-text instructions) plus a connection to Zapier's hosted MCP server at `https://mcp.zapier.com/api/v1/connect/lob/support`. It runs no code on your computer. When you ask for something, Claude sends Zapier the details the request needs, such as a ticket number, a customer's email or the text of a reply, and Zapier passes them to the apps you connected. Zapier stores your app connections and any automations you turn on. The skills tell Claude to show you each message, record change or automation and wait for your approval before it runs.

## Privacy and support

Zapier's [privacy policy](https://zapier.com/privacy) applies. Questions: support@zapier.com.
