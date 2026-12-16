# SentriSend

[![SentriSend Email Gateway MCP connector on Glama](https://glama.ai/mcp/connectors/com.sentrisend/email-gateway/badges/score.svg)](https://glama.ai/mcp/connectors/com.sentrisend/email-gateway) [![SentriSend Email Validation MCP connector on Glama](https://glama.ai/mcp/connectors/com.sentrisend/validation/badges/score.svg)](https://glama.ai/mcp/connectors/com.sentrisend/validation) [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/sentrisend/sentrisend)

SentriSend checks email addresses before AI agents and applications send, and can send through a governed gateway. 
It checks a recipient before a message is sent, applies your policy, and returns a signed receipt you can check without trusting us.

- Website: https://sentrisend.com
- MCP server (hosted): https://sentrisend.com/mcp

## Use SentriSend in ChatGPT and Claude

SentriSend is listed in both directories, so your AI assistant can check an email address before it writes to it. Sign in with your email; if you don't have a key yet, a free one (100 requests a month, no card) is created during sign-in.

- **ChatGPT:** [SentriSend in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0ae815ff1481919b7ac31c4a153f6f)
- **Claude:** [SentriSend](https://claude.ai/directory/connectors/sentrisend) (address checks) and [SentriSend Email Gateway](https://claude.ai/directory/connectors/sentrisend-email-gateway) (check and send, with a receipt)

To send email from ChatGPT, or to use Grok or a local model, see the guide: [Use SentriSend with any AI](https://dev.to/danby/use-sentrisend-with-any-ai-claude-grok-and-local-llama-3gd5).

## Email checks for AI agents (MCP)

Agents that can send email may use wrong or invalid addresses, cause bounces or be misused for subscription bombing. SentriSend puts an address check in front of the send, and returns a signed public receipt after a gateway send.

- Overview: [sentrisend.com/agents](https://sentrisend.com/agents)
- Claude: [SentriSend Email Gateway](https://claude.ai/directory/connectors/sentrisend-email-gateway) (check and send) and [SentriSend](https://claude.ai/directory/connectors/sentrisend) (checks only), in Claude's Connectors Directory
- ChatGPT: [SentriSend in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b0ae815ff1481919b7ac31c4a153f6f) (checks only)
- Official MCP Registry: `com.sentrisend/email-gateway` and `com.sentrisend/validation`

- **Meta Muse:** tested December 2026. In a Muse chat, type: *Create a Custom Connector named SentriSend for this remote MCP server: https://sentrisend.com/mcp*, then enter your SentriSend API key in Muse's own form when it asks. See [sentrisend.com/agents](https://sentrisend.com/agents).

| Server | URL | Tools |
| --- | --- | --- |
| Checks only | `https://sentrisend.com/mcp` | `validate_email` (never sends) |
| Check and send | `https://sentrisend.com/mcp/gateway` | `validate_email`, `send_email` (one recipient per call) |

Sign-in: OAuth in Claude and ChatGPT (a free key is created during sign-in if you don't have one), or 
`Authorization: Bearer YOUR_API_KEY` for Meta Muse, Grok, llama.cpp, LocalAI and other tools.
Free keys: 100 requests a month, no card, and sends only to your own confirmed address. Developer Pro ($29/month): 50,000 requests a month, shared between checks and sends, and sends to other recipients.

Completed sends return an Ed25519-signed public receipt. It records provider acceptance, not delivery. Check one at [sentrisend.com/receipts](https://sentrisend.com/receipts).

Setup guides: [checks only](https://sentrisend.com/mcp-setup.md) · [check and send](https://sentrisend.com/mcp-gateway-setup.md) · [Use SentriSend with any AI](https://dev.to/danby/use-sentrisend-with-any-ai-claude-grok-and-local-llama-3gd5)

## What it does

- Pre-send checks on the recipient and a global threat lookup.
- Policy checks before anything is sent.
- A public, signed receipt for each single send.
- A hosted MCP server so an agent can validate an email address before using it.

The hosted MCP server currently exposes one tool: `validate_email`.

## Public send receipts

Every successful single send returns a `publicReceipt`: a compact JWS signed with Ed25519 (header type `sentrisend-receipt+jws`).

The signed payload contains:

- `receiptId` and `issuedAt`
- `outcome`: `provider_accepted`
- `checks`: the results of the recipient preflight, global threat lookup and policy check
- `recipientCommitment` and `messageCommitment`: salted SHA-256 commitments. The recipient address, subject and body are not in the receipt.

The original send response also returns `receiptOpening`, which holds the two salts. SentriSend does not store the salts, so keep them if you want to prove later what was sent. Without them, nobody can check the commitments.

### What a receipt shows

- SentriSend issued it, and it has not been altered (signature).
- Which checks ran and their results.
- If you hold the salts, that a given recipient and message match the commitments.

### What a receipt does not show

- That the message was delivered or read. `provider_accepted` means the email provider accepted it for sending.
- Anything about the recipient's inbox, or the content of a message you cannot produce.

## Verify a receipt yourself

1. Fetch the public keys: `GET https://sentrisend.com/api/v1/receipts/keys`
2. Split the receipt at the dots. Read the `kid` in the first part and choose the key with that ID.
3. Check the Ed25519 signature over `header.payload` with that key.
4. To check the message, compute SHA-256 over:

```
sentrisend:public-send-receipt:v1:message\0<messageSalt>\0{"subject":...,"html":...,"text":...}
```

   and compare it to `messageCommitment`. `text` is left out if you did not supply it. The subject is trimmed by the server.

You can also paste a receipt and its opening into https://sentrisend.com/receipts. The comparison runs in your browser.

## Using the API

The API requires an `html` body on every send. The full request and response schema, authentication and error codes are in https://sentrisend.com/openapi.json.

Plans:

- Sandbox: free, no card, 100 requests per month. A Sandbox key sends only to its owner's verified address.
- Pro: $29 per month, 50,000 requests.

Both plans get receipts on single sends at no extra quota.

## Connecting an agent over MCP

Add the hosted server URL https://sentrisend.com/mcp to an MCP client that supports remote servers. It is also listed in the official MCP Registry as `com.sentrisend/validation`.

## Support

Contact details are on https://sentrisend.com.
