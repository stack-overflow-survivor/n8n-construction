# n8n Construction Agents

Automates OSHA reporting invoice reconciliation and material forecasting for construction with n8n and GPT 4o.

**Status:** Workflow summaries | **Stack:** n8n, GPT 4o, Gmail

[Core Capabilities](#core-capabilities) · [Agents](#agents) · [Setup](#setup) · [Project Structure](#project-structure)

## Core Capabilities

* **Safety reporting**: Reviews daily inspection reports against OSHA construction standards and routes reportable violations to filing and manager alerts.
* **Invoice reconciliation**: Checks subcontractor invoice lines against the contract schedule of values and flags missing compliance documents before payment.
* **Material forecasting**: Compares upcoming activity schedules with inventory and lead times, then raises purchase orders for shortages.
* **Recorded workflow links**: Each summary file records the trigger, node list, required credentials, and the n8n workflow link.

## Agents

### C 7 site safety and OSHA reporting

A daily schedule fetches inspection reports, batches them, and sends each batch to GPT 4o for classification against 29 CFR 1926. Reportable findings go to the OSHA filing step and a project manager alert with corrective actions. Minor findings are logged.

### C 8 invoice reconciliation and payment

A weekly schedule fetches pending subcontractor invoices and the contract schedule of values. GPT 4o reconciles each line, checks compliance documents such as lien waivers and certified payroll, and applies retainage. Approved invoices get a payment voucher in the ERP and a notice to the subcontractor. Flagged invoices go to review.

### C 9 material procurement and supply forecasting

A daily schedule fetches project schedules and inventory levels. GPT 4o compares material needs with stock and supplier lead times. Critical shortages trigger purchase orders and a manager alert. Other projects receive a daily summary.

## Setup

The JSON files in this repo are workflow summaries. They list triggers, nodes, and required credentials, but they are not importable n8n exports, so each flow must be rebuilt in n8n from the node list.

* **Accounts**: An n8n instance, an OpenAI key for GPT 4o, and Gmail OAuth2 credentials.
* **Service access**: Safety platform and OSHA reporting access for C 7, ERP access for C 8, and project, inventory, and procurement access for C 9.
* **Placeholders**: Point each fetch and filing node at your own service endpoints before activating a schedule.

## Project Structure

```text
C-7_site-safety-osha-reporting.json                    Safety and OSHA summary
C-8_subcontractor-invoice-reconciliation.json          Invoice summary
C-9_material-procurement-supply-forecasting.json       Material summary
README.md                                              This file
```

## Limits And Next Steps

* **Summaries only**: No node parameters, prompts, or connections ship in this repo, so outcomes depend on the rebuilt flow and the connected services.
* **Next step**: Commit full n8n exports with placeholder credentials so each agent can be imported and reviewed.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
