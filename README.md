# Priority: update an order status and download the record

The [Priority ERP Integration](https://noca.ai/integrations/priority/) connects Noca to Priority records and workflows. This demo is a public page with a fictional order list. The same connection can be used from Claude or ChatGPT through the [Priority ERP MCP Server](https://noca.ai/mcp/priority/).

## What the demo does

The list has three fictional orders: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record. It does not sign in to a live Priority account.

Open the live page at https://app.noca.ai/s/mXKu64U.

## Flow

```mermaid
flowchart LR
  list[Sample order list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Open the live demo: https://app.noca.ai/s/mXKu64U
2. Change one status and download the record.
3. To rebuild it, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=priority-demo).

## The exact prompt

```text
Create a public page that shows a sample Priority order list. Prefill three fictional orders: Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live Priority account. No login.
```

## How it works

The prompt asks for the order list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Priority API. A real Priority connection can replace the sample orders after the page works. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live page linked in this repo. It shows the fictional Priority orders and does not connect to a live account.

### Does this demo connect to a live Priority account?

No. It uses three fictional orders so the demo does not need a paid Priority sandbox. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated order record. A dialog with only Done is not enough for this demo.

### Can I run Priority actions from Claude or ChatGPT?

Yes, through the Noca MCP Server Priority tools, once a real connection exists. Do not paste a workspace URL or a Priority token into this repo.

### Why is there no Priority API script?

A local script would not show the Noca Priority integration. The published page is the demo. A live account can replace the sample orders later.

### How is this different from the Salesforce demo?

The Salesforce demo shows CRM opportunities. This demo shows Priority ERP orders and statuses, using fictional data.

## Related Noca products

- [Priority ERP Integration](https://noca.ai/integrations/priority/)
- [Priority ERP MCP Server](https://noca.ai/mcp/priority/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- Solution: [Invoice automation](https://noca.ai/solutions/invoice-automation/)
- Customer story: [IFCJ](https://noca.ai/customers/ifcj/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
