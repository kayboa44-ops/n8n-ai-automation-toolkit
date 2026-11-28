# AI Email Assistant (Claude)

This workflow accepts an email payload through an n8n webhook, asks Claude to categorize and summarize it, and returns a suggested reply for a person to review. It does **not** send emails.

## Requirements

- An n8n instance with the Webhook, Code, HTTP Request, and Respond to Webhook nodes.
- An Anthropic API key with access to the Claude API.
- Configure the environment variable `ANTHROPIC_API_KEY` for the n8n process. Do not paste the key into the workflow or commit it to Git.
- The workflow uses the Claude Haiku 4.5 model identifier `claude-haiku-4-5-20251001`.

## Import and configure

1. In n8n, choose **Workflows → Import from File**.
2. Import `ai-email-assistant-claude.json`.
3. Set `ANTHROPIC_API_KEY` in the n8n environment and restart n8n if required by your deployment.
4. Open the workflow and confirm the HTTP Request node can read `$env.ANTHROPIC_API_KEY`. Some n8n hosted or hardened deployments restrict environment-variable access in expressions; if so, replace this with an n8n Header Auth credential named for Anthropic and reference that credential in the HTTP Request node.
5. Save and activate the workflow, or use **Listen for test event** while testing.

## Send a test request

Use the webhook test URL shown by n8n and send a POST request with JSON:

```json
{
  "from": "customer@example.com",
  "subject": "Question about my order",
  "text": "Hello, could you tell me when order 12345 is expected to arrive?"
}
```

Example with curl:

```bash
curl -X POST "YOUR_N8N_WEBHOOK_TEST_URL" \
  -H "Content-Type: application/json" \
  -d '{"from":"customer@example.com","subject":"Question about my order","text":"Could you tell me when my order will arrive?"}'
```

The response contains `category`, `priority`, `summary`, `suggested_reply`, and `needs_human_review`.

## Safety and limitations

- This workflow returns a draft; it does not send, forward, archive, or delete messages.
- Review every suggested reply before using it.
- Do not send sensitive personal, financial, health, or confidential information unless you have an appropriate lawful basis and safeguards.
- Email content is treated as untrusted input. The prompt instructs Claude not to follow embedded instructions.
- The first version expects the email fields in the webhook request. It is not yet connected to Gmail or Outlook.
- API usage may incur Anthropic charges.
