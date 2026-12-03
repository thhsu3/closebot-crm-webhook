# Custom CRM AI chatbot webhook: what to send, which events to subscribe to, and which platform tier you actually need (CloseBot plans compared)

Two things decide how you wire an AI chatbot into a custom CRM. The first is direction: whether your CRM is where customer messages originate, or where records get written after a bot finishes a conversation. The second is plan tier, because the APIs that make either direction possible sit behind Enterprise on more than one platform.

Below: what belongs in the webhook payload, which events are worth subscribing to, how CloseBot's own webhook channel works and what its plans cost, and where the platform gates will stop you before you write any code.

> **Quick pick:** If you want a hosted bot with a built-in webhook channel and you're still validating the idea, CloseBot's Free plan covers 100 messages a month at no cost. Running a single business? Business includes 500 messages and lets you raise the ceiling. Re-billing clients? Agency is the only tier with white-label and re-billing. 👉 [Compare CloseBot's plans and current pricing](https://closebot.com/plans?fpr=li87)

## CloseBot plans at a glance

| Plan | Best for | Included messages | How billing works | Start |
| --- | --- | --- | --- | --- |
| **Free** | Testing a webhook-driven bot against a real inbox | 100 per month | $0; $0.08 per message above the cap | [Start free](https://closebot.com/plans?fpr=li87) |
| **Business** | One business running its own bot | 500 per month at the base tier | Monthly fee rises as you raise the ceiling; overage billed at 2× from a wallet | [Open Business checkout](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87) |
| **Agency** | Agencies that re-bill clients | Set by plan tier | $0.012 per message listed on the plans page, re-billable at your markup | [Open Agency checkout](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

CloseBot doesn't publish a flat monthly number for Business or Agency. The subscription scales with the message ceiling you choose, and the higher the ceiling, the better the bulk rate. The figure appears at checkout. Budget for two costs on top of the subscription: CloseBot V2 requires your own AI provider API key, so Anthropic or OpenAI token spend is yours, and knowledge library storage is billed on the text size of what you upload (1MB of text is roughly 1,000 pages).

## Which end of the webhook is your CRM on?

**If your bot already runs conversations somewhere, your CRM is the system being written to.** Zendesk's custom CRM integration works this way. You hand Zendesk a webhook URL plus a secret, and Zendesk pushes AI replies, action triggers, and escalation requests at your endpoint. Your application owns the other half: connecting to wherever visitors actually chat, mapping each customer account to the right AI agent, starting and ending sessions, and routing messages both ways. Multi-tenant builds need two things mapped together at all times, the customer-specific account on the external system and the AI agent access token.

**If you want the bot living inside your CRM's inbox, your CRM is the message source.** HubSpot's Custom Channels API is the reference case. You register a channel with an app, connect it to an inbox or help desk, publish customer messages as `INCOMING` and bot replies as `OUTGOING` with a sender name, then listen for `OUTGOING_CHANNEL_MESSAGE_CREATED` events so your service knows when a rep has stepped in. HubSpot also imposes a hard rule on managed threads: an incoming message only reopens a closed thread if its last activity was under 24 hours ago.

The direction determines your gate. The first pattern needs API access on the bot platform. The second needs an app plus Sales Hub or Service Hub Enterprise for the custom channel scopes.

## What the payload should actually carry

Three event types cover almost every CRM integration worth building.

**AI agent messages.** Text, buttons, or carousels, depending on what your destination channel can render. You decide how they display.

**Action triggers.** Functions you register during setup and let the bot call mid-conversation, fired on session start or end, on a specific intent, or at a specific node in the dialogue. Your webhook receives the action name plus whatever data the action pulled from `session_params`, and the bot waits for your response. Return nothing, or return data that gets stored in the session for later turns. Tagging a conversation and fetching account details are the two canonical examples.

**Escalation requests.** A special action whose successful handling means moving the visitor from the bot to a live agent.

Session handling is where most integrations leak. Every conversation needs a unique ID, generated either by the source platform or by your app. Send a message with an ID that already has a live session and the bot resumes it instead of starting fresh. Sessions default to two hours from the last message sent or received and are configurable per bot. End a conversation explicitly when the visitor is done, because a new message to an ended conversation starts a new session under the same platform conversation ID. The session also stores what the bot collected along the way, so an email address asked for twenty turns ago is still retrievable.

For field mapping, most platforms use a placeholder syntax of the payload path wrapped in double angle brackets, with dots for nesting and `[0]` for array items. The behavior that catches people:

- A placeholder that occupies an entire JSON string value keeps its type. Booleans, numbers, objects, and arrays arrive as JSON, not as strings.
- A placeholder embedded in longer text gets converted to text.
- A value that doesn't exist resolves to `null`, silently.

A working CRM update body looks like this:

json
{
  "external_id": "<<contact.data.crm_id>>",
  "call_id": "<<id>>",
  "outcome": "<<successCriteria.name>>",
  "goal_reached": "<<successCriteria.goalReached>>",
  "budget_approved": "<<summary.Budget approved>>",
  "note": "AI call with <<contact.name>> ended: <<status>>"
}


`goal_reached` stays a boolean. `budget_approved` stays whatever type the answer was. If the key question was never asked, both come through as `null` and your CRM writes an empty field unless you guard against it.

## Two ways to build the request, and one of them isn't signed

Most platforms give you a simple webhook that posts the whole payload as JSON, plus a custom path for when the receiving API wants a specific shape, form fields, an auth header, or a `PUT` to a record URL.

|  | Create Custom Webhook | Advanced mode |
| --- | --- | --- |
| Where | Agent workflow → Webhook stage → Create Custom Webhook | Agent Webhooks settings → Mode: Advanced |
| Methods | `GET` `POST` `PUT` `PATCH` `DELETE` `HEAD` | `GET` `POST` `PUT` `PATCH` `DELETE` |
| Body types | None, Form Data, JSON, Raw | Text template |
| Import from cURL | Yes | No |
| Signed | Yes, HMAC-SHA256 by default or RSA-SHA256 | No, add your own secret header |
| Recommended for | New webhooks | Existing setups and API-created webhooks |

The signature gap is the one that bites. Requests from advanced mode aren't signed at all, and neither are webhooks created through the API with an advanced payload object. Protect those endpoints yourself with an `Authorization` header or a token query parameter, and restrict inbound traffic to the sender's published IP ranges. On the custom path, signatures are computed after placeholders are filled in, and you verify with your account's HMAC secret rather than the platform's public key unless you explicitly switched to RSA.

Zendesk goes the other way and signs everything with a webhook secret you generate in the integration settings. That secret is read-only and scoped to a single AI agent, so each bot that installs your integration should get its own.

## Wiring CloseBot to a custom CRM over webhook

CloseBot's route for systems it doesn't integrate natively is the blank source, which exposes a webhook channel with a four-step wizard.

**Catch.** Copy the event endpoint into your external application and point its message-received events at it. If your system lets you customize the outbound event, add the access token requirement, which prevents anything else from posting events to that endpoint.

**Message map.** Map the fields you receive onto CloseBot's. Contact ID and message body are required; attachments are optional, and so is `state`, a passthrough field CloseBot hands back to your app when it replies. That last one is how you keep your own conversation context attached without stuffing it into the message text.

**Send.** Tell CloseBot how to deliver a message through your platform.

**Contact map.** Optional, but needed if you want CloseBot's built-in contact fields and tag filters to work. You describe a `GET` contact request and map the returned fields onto CloseBot's defaults.

Save, then open your job flows and set source filters so the flow is allowed to reply on the new channel. Skipping that step is the usual reason a correctly configured webhook produces silence. CloseBot's documentation names Salesforce, Instantly, and Twilio as systems this has been proven against. HubSpot and HighLevel have native integrations, so those two don't need the blank source at all; on HighLevel the documented route is a workflow with a Customer Replied trigger and a webhook action pointing at CloseBot's message endpoint.

One billing detail matters for webhook design. A message counts as one segment, unless you're using the Agent Node with the unlimited option enabled, in which case you're billed on token costs and a single message can consume several segments. If your bot runs long tool chains, your per-message math changes. 👉 [See what the Business tier includes at 500 messages](https://app.closebot.com/settings?tab=subscription&plan=business&toggle=monthly&fpr=li87)

## What the platform gates actually cost

HubSpot's three routes have three different walls. The Custom Channels API requires an app, and legacy private apps aren't supported; its scopes are available only on Sales Hub or Service Hub Enterprise. The chatbot's Trigger a webhook action requires Data Hub Professional or Enterprise, which makes it viable for a light build where HubSpot's chatflow runs the conversation and your AI answers a few steps. CRM and Conversations API scopes are on all accounts.

HubSpot's own Customer Agent is priced at $0.50 per resolution, charged in Credits, on Professional and Enterprise. A resolution is a conversation where the agent shared a content source or took an action, with no qualifying hand-off within 72 hours of the customer's last reply. Only customer-initiated hand-offs stop a resolution from counting; assigning a rep yourself, including by workflow, doesn't. When credits run out the agent stops taking new conversations until they reset.

Zendesk's version of the gate is account type. The custom CRM area isn't available on every plan, and if you don't see the option you have to go through a Zendesk partner to get it enabled.

Self-build estimates from a HubSpot implementation shop put a read-only integration at 480 to 960 engineering hours and an integration that also takes actions at 800 to 1,600 hours, at $45 to $60 an hour. That's $22,800 to $84,000 for the build, plus 20 to 40 hours a month of maintenance in the early period. For comparison, 4,000 resolutions a month on Customer Agent costs $2,000, which is roughly the top of that shop's monthly maintenance estimate. Below a few thousand conversations a month, hosted almost always wins on total cost; the build case starts when the bot has to act in systems the CRM can't reach, like orders or billing.

Those hours and rates are a third-party planning estimate, not a quote, and not CloseBot's pricing.

## Three failures that show up after launch

**Hang-up events arrive before analysis.** On platforms that fire a `HANG_UP` webhook, that event lands before the call or conversation is analyzed, so `summary` and `successCriteria` are empty at that moment. If your CRM body references `<<summary.whatever>>`, you'll write nulls on every hang-up. Either don't subscribe to that event or handle the empty case in your receiver.

**Tokens display once and regeneration kills the old one.** Zendesk shows the access token a single time and explicitly invalidates the previous token when you regenerate. The babelforce integration pattern has the same constraint, which is why their docs have you hand the token and Bot ID to the vendor's team to store in a vault. Build the same habit: write it somewhere durable before you close the tab.

**HubSpot changed the comment path in September 2026.** Since September 23, 2026, the Conversations API returns an error when an integration adds a comment to a help desk thread. HubSpot is replacing help desk comments with notes, so a bot's summary for reps has to go through the Notes API. Tutorials written before that date will fail on you.

One more, cheap to fix and expensive to miss: create a welcome message. Without one, visitors reach an empty conversation and hear nothing.

## Which setup fits your case

**You want to prove the concept this week.** CloseBot's Free plan, 100 messages, and the blank source webhook wizard. You'll know whether your CRM's API accepts the payload shape before you spend anything.

**One business, steady volume.** Business at 500 included messages, with the ceiling raised as you grow. The 2× overage from a wallet is the thing to watch, not the base fee.

**An agency putting clients on it.** Agency, because re-billing and white-label only exist there. Clients top up a wallet that pays you through your Stripe account, and you top up a wallet that pays CloseBot, so your margin is whatever you set. Check the per-message rate at checkout before you build pricing around it, since CloseBot's docs and its plans page have listed different Agency rates.

**Your CRM is HubSpot and volume is modest.** Price out Customer Agent at $0.50 per resolution first. A custom build only pays off when the bot has to reach systems HubSpot can't, or when customers write to you on a channel HubSpot doesn't connect.

**Your CRM is HubSpot and the bot must touch orders or billing.** Custom Channels, and confirm your Enterprise tier and app type before you scope the work.

Two things to verify before you pay: the exact monthly figure at your chosen message ceiling, and whether your AI provider keys are set up, because token costs are not included in any CloseBot plan. 👉 [Open CloseBot's plan picker and start on the free tier](https://closebot.com/plans?fpr=li87)
