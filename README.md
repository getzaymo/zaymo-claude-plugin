# Zaymo

Plan email tests, check interactive emails before sending, and investigate why two flows reach the same shopper. The five skills work in Claude and Codex with information you provide. Connect Zaymo to look up your own data and make changes.

## What the connector can do

Available actions depend on your role, the permissions you grant, your plan and the services connected to your Zaymo organization.

- **Read and analyze.** Query email performance, flows, experiments, orders, customer profiles, subscriptions and form responses. Inspect templates and preview emails.
- **Send and publish.** Send test emails, reports and webhook tests. Schedule reports, publish templates, forms and custom blocks, and change which flow messages are live. Editing a shared block can update every email that uses it. A live change can affect what customers receive.
- **Run experiments.** Build tests, adjust traffic and end tests. Creating a coupon for an experiment can make it redeemable before the test launches. Changing a live test can affect which offers shoppers see.
- **Edit and delete.** Edit Klaviyo profiles, audiences and campaign drafts. Delete lists, forms, individual submissions, saved blocks or dashboards. Manage Shopify discounts, order details and draft orders.
- **Change access.** Invite or remove members, change their roles, configure integrations and set webhook destinations.
- **Test custom blocks.** Building or testing a block can act on the test profile’s real subscription. A test can place an order or cause a charge that persists after the test. Use an authorized test profile.

Claude can also run a program on Zaymo’s servers to combine supported operations. A single program can make multiple changes. Some changes take effect immediately, without a separate preview or confirmation. For inspection only, specify the organization and ask your assistant to report findings without making changes.

## Skills

| Skill | Example request |
|---|---|
| `klaviyo-flow-audit` | Which live flows could send the same shopper two emails in an hour? |
| `email-split-test-design` | How should we compare 10% off, $10 off and no discount? |
| `read-test-results` | Variant B is up 12% after a week. How much uncertainty remains? |
| `email-qa-preflight` | Check this email for rendering issues before Thursday’s send. |
| `interactive-email` | What should shoppers see if their inbox cannot render a product picker? |

## Connect and disconnect

In Claude or Codex, connect Zaymo, sign in and choose your starting organization. Zaymo requires two-factor authentication. One connection can reach every organization you belong to, subject to your permissions in each. Specify which organization to use for each task. Connect the relevant service in Zaymo for live Klaviyo, Shopify or subscription data. Disconnect from Settings → Integrations in Zaymo or remove the connector in your assistant.

## Data and support

The five skills contain written instructions only. The connector sends tool requests to `https://app.zaymo.com/api/mcp`. A request can include the task, filters, identifiers, email content and changes you requested. Zaymo can contact your connected services, send data to configured destinations and return results to your assistant. Zaymo may retain connection records, tool inputs and outputs, reports and saved changes as described in the [privacy policy](https://www.zaymo.com/privacy).

[Documentation and support](https://help.zaymo.com) · [Terms](https://www.zaymo.com/terms) · support@zaymo.com

Zaymo is independent of Klaviyo, Shopify, Anthropic and OpenAI.
