# SentriSend

Email address checks before you send: syntax, disposable domains and DNS/MX.

SentriSend doesn't probe mailboxes, so an allowed result doesn't mean the mailbox exists.

Free: 1,000 address checks a month, no card. Sending on the free plan goes to your own address only. Pro: $29/month for 50,000 requests.

## Quick start

Get a free API key at [sentrisend.com](https://sentrisend.com/#sandbox-generator), then set it in `SENTRISEND_API_KEY`:

```sh
curl --request POST 'https://sentrisend.com/api/v1/validate' \
  --header "Authorization: Bearer ${SENTRISEND_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{"email":"person@example.com"}'
```

For the Node.js package:

```sh
npm install sentrisend
```

## Integration guides

- [Supabase Auth](https://sentrisend.com/supabase)
- [Resend](https://sentrisend.com/resend)
- [SendGrid](https://sentrisend.com/sendgrid)
- [AWS SES](https://sentrisend.com/aws-ses)

## Hosted MCP endpoints

- Address checks: <https://sentrisend.com/mcp>
- Address checks and email sending: <https://sentrisend.com/mcp/gateway>

## Use with ChatGPT

- [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0ae815ff1481919b7ac31c4a153f6f)
- [Claude directory listing](https://claude.ai/directory/connectors/sentrisend)
