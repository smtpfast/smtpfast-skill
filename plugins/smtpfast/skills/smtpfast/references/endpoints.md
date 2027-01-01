# SMTPfast endpoint index

Every operation in the SMTPfast API, generated from the SMTPfast OpenAPI spec by `scripts/sync-endpoints.mjs`. Do not edit by hand.

Base URL `https://smtpfa.st/api`, auth `Authorization: Bearer <API_KEY>`. For fields, examples and gotchas, read `api-reference.md`.

234 operations.

## Feedback

Product feedback from developers and agents

| Method | Path | Summary |
| --- | --- | --- |
| POST | `/v1/feedback` | Submit product feedback |

## Logs

The event log behind the Logs page

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/logs` | List email events |
| GET | `/v1/logs/requests` | List API requests |
| GET | `/v1/logs/requests/{id}` | Get an API request |

## Emails

Send and track transactional emails

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/emails` | List sent emails |
| POST | `/v1/emails` | Send an email |
| POST | `/v1/emails/batch` | Send a batch of emails |
| GET | `/v1/emails/{id}` | Get email details |
| PATCH | `/v1/emails/{id}` | Reschedule a scheduled email |
| POST | `/v1/emails/{id}/cancel` | Cancel a scheduled email |
| POST | `/v1/emails/{id}/share` | Create a share link for a sent email |
| GET | `/v1/emails/metrics` | Retrieve email metrics |
| GET | `/v1/emails/clicked-links` | List clicked links |
| POST | `/v1/emails/validate` | Validate an email address |
| POST | `/v1/emails/validate/batch` | Validate up to 100 addresses |
| POST | `/v1/emails/validate/estimate` | Estimate the cost of a validation batch |
| POST | `/v1/emails/review` | Review an email before you send it |

## Receiving

Inbound email: received messages and attachments

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/emails/receiving` | List received emails |
| PATCH | `/v1/emails/receiving` | Mark received emails read or unread |
| GET | `/v1/emails/receiving/{id}` | Get a received email |
| PATCH | `/v1/emails/receiving/{id}` | Mark a received email read or unread |
| DELETE | `/v1/emails/receiving/{id}` | Delete a received email |
| POST | `/v1/emails/receiving/{id}/reply` | Reply to a received email |
| GET | `/v1/emails/receiving/{id}/attachments` | List attachments of a received email |
| GET | `/v1/emails/receiving/{id}/attachments/{attachment_id}` | Get one attachment of a received email |
| GET | `/v1/emails/receiving/{id}/attachments/{attachment_id}/text` | Get the text of an attachment |

## Inboxes

Addresses on your own domains organised as mailboxes: threads, labels, folders and drafts

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/inboxes` | List inboxes |
| POST | `/v1/inboxes` | Create an inbox |
| GET | `/v1/inboxes/{inbox_id}` | Retrieve an inbox |
| PATCH | `/v1/inboxes/{inbox_id}` | Update an inbox |
| DELETE | `/v1/inboxes/{inbox_id}` | Delete an inbox |
| GET | `/v1/inboxes/{inbox_id}/threads` | List threads |
| GET | `/v1/inboxes/{inbox_id}/threads/{thread_id}` | Retrieve a thread |
| PATCH | `/v1/inboxes/{inbox_id}/threads/{thread_id}` | Update a thread |
| DELETE | `/v1/inboxes/{inbox_id}/threads/{thread_id}` | Delete a thread |
| GET | `/v1/inboxes/{inbox_id}/threads/{thread_id}/notes` | List thread notes |
| POST | `/v1/inboxes/{inbox_id}/threads/{thread_id}/notes` | Add a thread note |
| DELETE | `/v1/inboxes/{inbox_id}/threads/{thread_id}/notes/{note_id}` | Delete a thread note |
| GET | `/v1/inboxes/{inbox_id}/threads/{thread_id}/emails` | List thread emails |
| GET | `/v1/inboxes/{inbox_id}/threads/{thread_id}/emails/{email_id}` | Retrieve a thread email |
| POST | `/v1/inboxes/{inbox_id}/threads/{thread_id}/emails/{email_id}/reply` | Reply to a thread email |
| POST | `/v1/inboxes/{inbox_id}/threads/{thread_id}/emails/{email_id}/forward` | Forward a thread email |
| GET | `/v1/inboxes/{inbox_id}/labels` | List labels |
| POST | `/v1/inboxes/{inbox_id}/labels` | Create a label |
| GET | `/v1/inboxes/{inbox_id}/labels/{label_id}` | Retrieve a label |
| PATCH | `/v1/inboxes/{inbox_id}/labels/{label_id}` | Update a label |
| DELETE | `/v1/inboxes/{inbox_id}/labels/{label_id}` | Delete a label |
| GET | `/v1/inboxes/{inbox_id}/drafts` | List drafts |
| POST | `/v1/inboxes/{inbox_id}/drafts` | Create a draft |
| GET | `/v1/inboxes/{inbox_id}/drafts/{draft_id}` | Retrieve a draft |
| PATCH | `/v1/inboxes/{inbox_id}/drafts/{draft_id}` | Update a draft |
| DELETE | `/v1/inboxes/{inbox_id}/drafts/{draft_id}` | Delete a draft |
| GET | `/v1/inboxes/{inbox_id}/drafts/{draft_id}/attachments/{attachment_id}` | Retrieve a draft attachment |
| POST | `/v1/inboxes/{inbox_id}/drafts/{draft_id}/send` | Send a draft |

## Agents

An inbox and an API key limited to it, made, suspended, rotated and deleted in one call

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/agents` | List agents |
| POST | `/v1/agents` | Create agent |
| GET | `/v1/agents/{id}` | Get agent |
| PATCH | `/v1/agents/{id}` | Update agent |
| DELETE | `/v1/agents/{id}` | Delete agent |
| POST | `/v1/agents/{id}/rotate-key` | Rotate agent key |

## Contacts

Manage subscribers, subscription status, and custom properties

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/contact-properties` | List contact properties |
| POST | `/v1/contact-properties` | Declare a contact property |
| GET | `/v1/contact-properties/{id}` | Get a contact property |
| PATCH | `/v1/contact-properties/{id}` | Update a contact property default |
| DELETE | `/v1/contact-properties/{id}` | Delete a contact property |
| GET | `/v1/contacts` | List contacts |
| POST | `/v1/contacts` | Create a contact |
| DELETE | `/v1/contacts` | Delete contacts in bulk |
| GET | `/v1/contacts/imports` | List contact imports |
| GET | `/v1/contacts/imports/{id}` | Get a contact import |
| POST | `/v1/contacts/imports/{id}/cancel` | Cancel a contact import |
| GET | `/v1/contacts/export` | Export contacts |
| GET | `/v1/segments` | List segments |
| POST | `/v1/segments` | Create a segment |
| GET | `/v1/segments/{id}` | Retrieve a segment |
| PATCH | `/v1/segments/{id}` | Update a segment |
| DELETE | `/v1/segments/{id}` | Delete a segment |
| GET | `/v1/segments/{id}/contacts` | List contacts in a segment |
| GET | `/v1/contacts/{id}` | Retrieve a contact |
| PATCH | `/v1/contacts/{id}` | Update a contact |
| DELETE | `/v1/contacts/{id}` | Delete a contact |
| POST | `/v1/segments/preview` | Preview segment rules |
| POST | `/v1/segments/{id}/refresh` | Refresh a dynamic segment |
| GET | `/v1/contacts/{id}/segments` | List a contact's segments |
| POST | `/v1/contacts/{id}/segments/{segment_id}` | Add a contact to a segment |
| DELETE | `/v1/contacts/{id}/segments/{segment_id}` | Remove a contact from a segment |
| GET | `/v1/contacts/{id}/topics` | List a contact's topics |
| PATCH | `/v1/contacts/{id}/topics` | Update a contact's topics |
| GET | `/v1/topics` | List topics |
| POST | `/v1/topics` | Create a topic |
| GET | `/v1/topics/{id}` | Retrieve a topic |
| PATCH | `/v1/topics/{id}` | Update a topic |
| DELETE | `/v1/topics/{id}` | Delete a topic |
| GET | `/v1/events` | List events |
| POST | `/v1/events` | Send an event |
| GET | `/v1/events/{id}` | Get an event |
| POST | `/v1/events/send` | Send an event (Resend path) |

## Account

The calling key or connection: scopes, team and plan usage, and activating a new account

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/me` | What this API key can do |
| GET | `/v1/usage` | Usage against the plan |
| GET | `/v1/account/activation` | Whether the account is active |
| POST | `/v1/account/activation/free-trial` | Ask for the free plan |
| POST | `/v1/account/activation/invite` | Activate with an invite code |
| POST | `/v1/account/activation/checkout` | Activate with a paid plan |

## Team

Members and invitations

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/team/members` | List team members |
| PATCH | `/v1/team/members/{id}` | Change a member's role or billing access |
| DELETE | `/v1/team/members/{id}` | Remove a member |
| GET | `/v1/team/invites` | List pending invitations |
| POST | `/v1/team/invites` | Invite someone to the team |
| GET | `/v1/team/invites/{id}` | Retrieve a pending invitation |
| DELETE | `/v1/team/invites/{id}` | Revoke an invitation |
| GET | `/v1/security-checks` | Get security checks |
| POST | `/v1/security-checks/run` | Run security checks |

## Billing

The plan, usage against its limits, invoices, and Checkout and billing portal links

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/billing` | Get the plan and usage |
| POST | `/v1/billing/checkout` | Get a link to start or change a plan |
| POST | `/v1/billing/portal` | Get a link to the billing portal |
| GET | `/v1/billing/invoices` | List invoices |

## Automations

Flows each contact goes through on their own: a trigger, then emails, waits and conditions, in Resend-compatible steps and connections

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/automations` | List automations |
| POST | `/v1/automations` | Create an automation |
| GET | `/v1/automations/{id}` | Get an automation |
| PATCH | `/v1/automations/{id}` | Update an automation |
| DELETE | `/v1/automations/{id}` | Delete an automation |
| POST | `/v1/automations/{id}/publish` | Publish an automation |
| POST | `/v1/automations/{id}/activate` | Activate an automation |
| POST | `/v1/automations/{id}/pause` | Pause an automation |
| POST | `/v1/automations/{id}/resume` | Resume an automation |
| POST | `/v1/automations/{id}/archive` | Archive an automation |
| POST | `/v1/automations/{id}/duplicate` | Duplicate an automation |
| POST | `/v1/automations/{id}/steps/{key}/test` | Send a test of an automation email step |
| GET | `/v1/automations/{id}/metrics` | Get automation metrics |
| GET | `/v1/automations/{id}/runs` | List automation runs |
| POST | `/v1/automations/{id}/runs` | Start an automation run |
| GET | `/v1/automations/{id}/runs/{runId}` | Get an automation run |
| POST | `/v1/automations/{id}/runs/{runId}/cancel` | Cancel an automation run |

## Suppressions

Addresses SMTPfast will not send to

| Method | Path | Summary |
| --- | --- | --- |
| POST | `/v1/suppressions/batch/add` | Suppress addresses in bulk |
| POST | `/v1/suppressions/batch/remove` | Remove suppressions in bulk |
| GET | `/v1/suppressions` | List suppressions |
| POST | `/v1/suppressions` | Create a manual suppression |
| GET | `/v1/suppressions/{id}` | Retrieve a suppression |
| DELETE | `/v1/suppressions/{id}` | Delete a suppression |

## Broadcasts

Create, test, schedule, cancel, and measure broadcast campaigns

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/broadcasts` | List broadcasts |
| POST | `/v1/broadcasts` | Create a broadcast draft |
| GET | `/v1/broadcasts/{id}` | Get broadcast details |
| PATCH | `/v1/broadcasts/{id}` | Update a draft or scheduled broadcast |
| DELETE | `/v1/broadcasts/{id}` | Delete a draft broadcast |
| GET | `/v1/broadcasts/audience` | Preview a broadcast audience |
| GET | `/v1/broadcasts/{id}/recipients` | List broadcast recipients |
| GET | `/v1/broadcasts/{id}/clicked-links` | List clicked links |
| POST | `/v1/broadcasts/{id}/duplicate` | Duplicate broadcast |
| POST | `/v1/broadcasts/{id}/send` | Send or schedule a broadcast |
| POST | `/v1/broadcasts/{id}/cancel` | Cancel a scheduled broadcast |
| POST | `/v1/broadcasts/{id}/archive` | Archive a broadcast |
| POST | `/v1/broadcasts/{id}/unarchive` | Unarchive a broadcast |
| POST | `/v1/broadcasts/{id}/test` | Send a test broadcast email |

## Templates

Reusable emails with variables, Resend-compatible: draft, publish, then send by id or alias

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/templates` | List templates |
| POST | `/v1/templates` | Create a template |
| GET | `/v1/templates/{id}` | Get a template |
| PATCH | `/v1/templates/{id}` | Update a template |
| DELETE | `/v1/templates/{id}` | Delete a template |
| POST | `/v1/templates/{id}/publish` | Publish a template |
| POST | `/v1/templates/{id}/duplicate` | Duplicate a template |
| GET | `/v1/template-folders` | List template folders |
| POST | `/v1/template-folders` | Create a template folder |
| GET | `/v1/template-folders/{id}` | Get a template folder |
| PATCH | `/v1/template-folders/{id}` | Rename a template folder |
| DELETE | `/v1/template-folders/{id}` | Remove a template folder |

## Domains

Manage and verify sending domains, and the custom link domains under them

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/domains` | List domains |
| POST | `/v1/domains` | Add a domain |
| GET | `/v1/domains/{id}` | Get domain details |
| PATCH | `/v1/domains/{id}` | Update domain settings |
| DELETE | `/v1/domains/{id}` | Delete a domain |
| GET | `/v1/domains/claim` | Get the claim record for a domain |
| POST | `/v1/domains/claim` | Claim a domain held by another account |
| POST | `/v1/domains/{id}/verify` | Verify a domain |
| GET | `/v1/domains/{id}/forwarding-rules` | List forwarding rules |
| POST | `/v1/domains/{id}/forwarding-rules` | Create a forwarding rule |
| GET | `/v1/domains/{id}/forwarding-rules/{rule_id}` | Get a forwarding rule |
| PATCH | `/v1/domains/{id}/forwarding-rules/{rule_id}` | Update a forwarding rule |
| DELETE | `/v1/domains/{id}/forwarding-rules/{rule_id}` | Delete a forwarding rule |
| POST | `/v1/domains/{id}/forwarding-rules/{rule_id}/resend-confirmation` | Resend forwarding confirmation links |
| POST | `/v1/domains/{id}/domain-connect/cloudflare` | Set up sending DNS on Cloudflare in one click |
| POST | `/v1/domains/{id}/domain-connect/cloudflare-inbound` | Set up receiving DNS on Cloudflare in one click |
| GET | `/v1/link-domains` | List link domains |
| POST | `/v1/link-domains` | Add a link domain |
| GET | `/v1/link-domains/{id}` | Get a link domain |
| DELETE | `/v1/link-domains/{id}` | Delete a link domain |
| GET | `/v1/link-domains/{id}/domain-connect` | Check one-click DNS setup for a link domain |
| POST | `/v1/link-domains/{id}/domain-connect` | Set up a link domain's DNS in one click |
| POST | `/v1/link-domains/{id}/refresh` | Refresh a link domain's status |
| GET | `/v1/dedicated-ips` | List dedicated IPs |
| GET | `/v1/dmarc/domains` | List DMARC monitored domains |
| POST | `/v1/dmarc/domains` | Monitor a domain's DMARC reports |
| GET | `/v1/dmarc/domains/{id}` | Get a DMARC monitored domain |
| DELETE | `/v1/dmarc/domains/{id}` | Stop monitoring a domain |
| GET | `/v1/dmarc/domains/{id}/sources` | List who sends as a domain |

## API Keys

Create, list, and revoke API keys

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/api-keys` | List API keys |
| POST | `/v1/api-keys` | Create API key |
| PATCH | `/v1/api-keys/{id}` | Update API key |
| DELETE | `/v1/api-keys/{id}` | Revoke API key |

## CLI Login

The device login behind smtpfast login and the emailed-code signup behind smtpfast signup

| Method | Path | Summary |
| --- | --- | --- |
| POST | `/v1/cli/device` | Start a CLI login |
| POST | `/v1/cli/token` | Collect the CLI login key |
| POST | `/v1/cli/signup` | Start a signup from the CLI |
| POST | `/v1/cli/signup/verify` | Finish a CLI signup with the emailed code |

## Webhooks

Configure webhook endpoints for delivery events

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/webhooks` | List webhooks |
| POST | `/v1/webhooks` | Create webhook |
| GET | `/v1/webhooks/{id}` | Get webhook |
| PUT | `/v1/webhooks/{id}` | Update webhook |
| PATCH | `/v1/webhooks/{id}` | Update webhook |
| DELETE | `/v1/webhooks/{id}` | Delete webhook |
| POST | `/v1/webhooks/{id}/test` | Test webhook |
| GET | `/v1/webhooks/{id}/deliveries` | List webhook deliveries |
| GET | `/v1/webhooks/{id}/deliveries/{delivery_id}` | Get a webhook delivery |
| POST | `/v1/webhooks/{id}/deliveries/{delivery_id}/retry` | Retry a webhook delivery |
| GET | `/v1/webhooks/{id}/events` | List webhook events |
| GET | `/v1/webhooks/{id}/events/{event_id}` | Retrieve a webhook event |
| GET | `/v1/webhooks/{id}/events/{event_id}/attempts` | List the attempts of a webhook event |
| POST | `/v1/webhooks/{id}/events/{event_id}/replay` | Replay a webhook event |
| POST | `/v1/webhooks/{id}/signing-secret/rotate` | Rotate a webhook signing secret |

## Forms

Hosted signup forms that add contacts

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/forms` | List signup forms |
| POST | `/v1/forms` | Create a signup form |
| POST | `/v1/forms/{id}/welcome-preview` | Preview a form's welcome email |
| GET | `/v1/forms/{id}` | Retrieve a signup form |
| PATCH | `/v1/forms/{id}` | Update a signup form |
| DELETE | `/v1/forms/{id}` | Delete a signup form |
| GET | `/v1/forms/{id}/submissions` | List form submissions |
| GET | `/v1/forms/{id}/pending` | List pending signups |
| POST | `/v1/forms/{id}/pending/approve-all` | Approve all pending signups |
| DELETE | `/v1/forms/{id}/pending/{pendingId}` | Remove a pending signup |
| POST | `/v1/forms/{id}/pending/{pendingId}/approve` | Approve a pending signup |

## Analytics

Email sending analytics and metrics

| Method | Path | Summary |
| --- | --- | --- |
| GET | `/v1/analytics` | Get analytics |
| GET | `/v1/deliverability` | Get deliverability insights |
| GET | `/v1/deliverability/placement-tests` | List inbox placement tests |
| POST | `/v1/deliverability/placement-tests` | Run an inbox placement test |
| GET | `/v1/deliverability/placement-tests/{id}` | Get an inbox placement test |
| GET | `/v1/reports/deliverability` | Get the monthly deliverability report |
