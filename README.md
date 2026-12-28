# SMTPfast Agent Skill

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that teaches Claude (and other skill-aware agents) how to use the [SMTPfast](https://smtpfa.st) email API correctly: sending transactional email (raw or from hosted templates), receiving inbound email, working an inbox with drafts for a person to approve, managing contacts and sending domains, running broadcasts, and wiring up webhooks.

The repo is also an [Agent Plugins Standard](https://agent-plugins.org/specification) plugin: `plugin.json` at the root, the skill under `plugins/smtpfast/skills/`, and `mcp.json` (and `.mcp.json`) pointing at the hosted SMTPfast MCP server at `https://smtpfa.st/api/mcp`, so agents that read that layout can install it too.

Drop it in and your agent knows the base URL, the auth model, the endpoints, and the right request shapes, so it integrates SMTPfast on the first try instead of guessing.

## What it covers

- **Send email** (single and batch) with copy-ready curl, Node, Python, and PHP examples
- **Auth** (Bearer API key) and the verified-domain requirement
- **Unsubscribe** handling (`{{unsubscribe_url}}` + RFC 8058 `List-Unsubscribe`)
- **Delivery status** via `GET /v1/emails/{id}` and webhooks
- **Inbound email**: enable receiving on a domain, list and read received mail and attachments, reply in-thread, the `email.received` webhook
- **Hosted templates**: send a published template by id or alias with variables, and manage templates
- **Inboxes**: threads, labels and drafts on your own domain, and the safe pattern for agents: write drafts with a key that cannot send, and let a person approve them
- **Contacts, segments, suppressions, broadcasts, domains, webhooks, API keys, analytics** (full endpoint map in the reference)
- **Error handling** and retry guidance (400 vs 429 vs 5xx)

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

## Install (Claude Code)

This repo is a Claude Code plugin marketplace, so installing is two commands:

```text
/plugin marketplace add smtpfast/smtpfast-skill
/plugin install smtpfast@smtpfast
```

The first time Claude uses the MCP server, it opens SMTPfast's sign-in page; no API key is needed. Code you write with the skill reads its key from your app's own secret store.

The skill is model-invoked, so you do not call it directly. Just ask, for example: *"send a welcome email to user@example.com with SMTPfast."* Claude loads the skill on its own.

To update later: `/plugin marketplace update smtpfast`. To remove: `/plugin uninstall smtpfast@smtpfast`.

### Manual install (no plugin system)

```bash
mkdir -p ~/.claude/skills
cp -r plugins/smtpfast/skills/smtpfast ~/.claude/skills/
```

See the [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) and [plugin](https://code.claude.com/docs/en/plugins) docs for the full mechanism and other agents.

## Layout

```
.claude-plugin/marketplace.json     # marketplace catalog
plugins/smtpfast/
  .claude-plugin/plugin.json        # plugin manifest
  skills/smtpfast/
    SKILL.md                        # the skill: essentials + send-email quickstart
    references/api-reference.md     # how to use each endpoint: fields, gotchas, error codes
    references/endpoints.md         # every operation, generated from the live spec
    examples/send-email.md          # curl / Node / Python / PHP
scripts/sync-endpoints.mjs          # regenerates endpoints.md, checks api-reference.md
```

## What it connects to

The MCP server and every API call the skill describes go only to `https://smtpfa.st`. The plugin has no hooks, scripts, packages or local servers, and the skill does not tell Claude to fetch instructions from the web or install packages. SMTPfast sends email through Amazon SES and checks links in email bodies with Google Safe Browsing. Privacy policy: https://smtpfa.st/privacy.

## Staying in sync with the API

A daily GitHub Actions workflow in this repo (`.github/workflows/spec-sync.yml`) downloads the OpenAPI spec, regenerates `references/endpoints.md` and commits it with a patch version bump when the API changed, so a plugin update picks it up. It also keeps one issue (label `spec-sync`) open while `api-reference.md` misses an operation or documents one that no longer exists. Run it by hand with `node scripts/sync-endpoints.mjs --report report.md`.

## Links

- SMTPfast: https://smtpfa.st (dashboard, docs, and the live API reference)
- Built with help from [DevOps Daily](https://devops-daily.com)

## License

[MIT](LICENSE) © SMTPfast
