# SMTPfast plugin

Teaches Claude to use the [SMTPfast](https://smtpfa.st) email API, and connects the hosted SMTPfast MCP server.

## Install

```text
/plugin install smtpfast --marketplace smtpfast/smtpfast-skill
```

## What it contains

- **Skill `smtpfast`** (`skills/smtpfast/SKILL.md`): how to send transactional email (raw content or hosted templates), receive inbound email, work an inbox with drafts that a person approves, manage contacts, segments, sending domains and suppressions, run broadcasts, and set up webhooks. `references/api-reference.md` explains each endpoint; `references/endpoints.md` lists every operation, generated from the OpenAPI spec. The skill is self-contained: it does not tell Claude to fetch instructions from the web or install packages.
- **MCP server `smtpfast`** (`.mcp.json`): the hosted server at `https://smtpfa.st/api/mcp`, over Streamable HTTP. If you already added this server with `claude mcp add`, remove one of the two: they share the name and each needs its own sign-in.

## What the MCP server's tools can do

The MCP server acts on one SMTPfast team. What it can reach depends on how you connect:

- **OAuth sign-in** (the plugin's default): you sign in, pick a team and allow the scopes your client asks for. A client that asks for none gets: send and read email, read domains, read and write contacts, read webhooks and logs, and read received mail. OAuth never grants key management, team management or billing scopes. Access lasts 8 hours and renews itself for up to 30 days; you can disconnect it under API keys in the dashboard.
- **API key**: the tools get the key's scopes, and the key's send limits and allowed recipients still apply. To limit what the tools can do, connect with a key that has only the scopes you want.

Besides reading data, its tools can:

- **Send email**: single, batch and template emails, inbox replies and forwards, broadcasts to your contacts, and automations that email contacts (activating one, enrolling a contact, or recording an event that starts one). A send goes out when the tool runs, or at the time you schedule.
- **Delete data**: contacts, segments, topics, templates, unsent broadcasts, forms, webhooks, received emails, inbox threads and drafts, link domains and sending domains.
- **Change access**: create, update, rotate and delete agent keys (API keys limited to one inbox). This needs an API key with the `apikey:manage` scope; an OAuth sign-in cannot do it. No tool creates other API keys, changes team members or roles, or changes billing.
- **Share an email**: `share_email` makes a link to one sent email that anyone with the link can open until it expires (7 days by default).
- **Change settings**: suppressions, webhooks, domain receiving and tracking, automations and contact data.
- **Use paid credits**: sends use your plan's monthly email allowance first, then any prepaid email credits your team has bought. `validate_emails` uses your plan's included mailbox checks first, then prepaid credits. No tool buys credits or changes your plan.

**Confirmations.** SMTPfast asks you to type a confirmation before `send_broadcast`, `delete_domain`, `delete_contacts` (10 or more contacts), `activate_automation`, `enroll_contact`, `validate_emails`, `create_agent`, `rotate_agent_key`, `delete_agent` and `update_agent` (when it loosens a limit, turns confirmations off or resumes the agent). It asks only when your MCP client supports form elicitation and the connection's API key does not have "Ask before broadcasts and bulk deletes" turned off. Otherwise, and for every other tool, the tool runs as soon as it is called; whether your client asks you first depends on the client and its settings.

## What it connects to and sends

- The MCP server and the API calls the skill describes go only to `https://smtpfa.st`. Your API key, if you use one, is sent only there.
- The plugin installs nothing and changes nothing on your machine: it has no hooks, scripts, packages or local servers. If you ask Claude to call the API directly, it may run the skill's `curl` examples, which call only `https://smtpfa.st`.
- The first time the MCP server is used, your client opens SMTPfast's OAuth page, where you sign in, pick a team and allow the scopes listed above.
- Requests carry what the task needs, such as recipients, subjects and message bodies, to SMTPfast. SMTPfast sends email through Amazon SES, and checks links in email bodies with Google Safe Browsing (in `check_before_send`, and at send time for senders that are not yet trusted). SMTPfast's privacy policy: https://smtpfa.st/privacy.

## Requirements

An SMTPfast account (the free plan includes 3,000 emails a month) and a verified sending domain for sending.

## Support

Docs: https://smtpfa.st/docs/mcp. Issues: https://github.com/smtpfast/smtpfast-skill/issues. License: MIT.
