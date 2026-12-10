# Zapier for Real Estate

Zapier for Real Estate runs the lead and deal work of a real estate agent, team or brokerage from Claude. It finds and updates contacts in your CRM, answers new leads within minutes, ranks who to call first, promotes new listings and opens the transaction when a deal goes under contract. Do any of it once from a chat, or have Claude set it up as an automation that keeps running after the chat ends.

## What you can ask

| Skill | Try asking |
|---|---|
| `lead-lookup` | "Find Jane Doe in Follow Up Boss and add a note that she wants a 3-bedroom under $600K." |
| `new-lead-roundup` | "Who are my new leads from this week, and who should I call first?" |
| `speed-to-lead` | "Whenever a new lead comes into Follow Up Boss, text them within five minutes." |
| `listing-promo` | "Post my new listing at 412 Elm Street to Instagram, Facebook and Google Business Profile." |
| `under-contract` | "The Patel deal just went under contract. Open the loop in Dotloop and set up my closing checklist." |
| `real-estate-setup` | "I'm a realtor. What can you do with my Follow Up Boss and Dotloop?" |

## Works with

- **Real estate CRMs:** Follow Up Boss, Lofty, kvCORE, Sierra Interactive, Wise Agent, Keller Williams Command, BoomTown, Brivity, Rex, LionDesk, Realvolve
- **Lead sources:** Zillow Tech Connect, CINC, Real Geeks, Luxury Presence, RealScout, Facebook Lead Ads
- **Past clients and homeowners:** Homebot, Fello
- **Calls and texts:** Mojo, Bonzo, Twilio, RingCentral, Quo
- **Transactions:** Dotloop, Paperless Pipeline
- **Listings and marketing:** Aryeo, Instagram, Facebook Pages, Google Business Profile, Mailchimp, Flodesk, Constant Contact

Plus 10,000+ other apps on Zapier.

## Setup

1. Add Zapier for Real Estate from Claude's plugin directory, or in Claude Code run `/plugin marketplace add zapier/marketplace`, then `/plugin install real-estate@zapier`.
2. Sign in to Zapier when Claude asks, and connect the apps you use.
3. Say "Set me up for real estate." Claude connects your CRM and a lead source, then shows your newest leads.

## What it sends and where

This plugin is a set of skills (plain-text instructions) plus a connection to Zapier's hosted MCP server at `https://mcp.zapier.com/api/v1/connect/lob/real_estate`. It runs no code on your computer. When you ask for something, Claude sends Zapier the details the request needs, such as a client's name, a property address or the text of a message, and Zapier passes them to the apps you connected. Zapier stores your app connections and any automations you turn on. The skills tell Claude to show you each message, record change or automation and wait for your approval before it runs.

## Privacy and support

Zapier's [privacy policy](https://zapier.com/privacy) applies. Questions: support@zapier.com.
