## n8n Telegram AI Assistant (Template)

This repository contains a sanitized template for an n8n AI assistant workflow triggered by Telegram.

### Contents

- `workflow.template.json` contains the workflow with credentials removed.
- `.gitignore` excludes private and local files.

### Requirements

- n8n (1.50 or later recommended)
- Telegram, OpenAI (LangChain), Gmail Tool, Google Calendar Tool, Switch, and Set nodes

### Setup in n8n

1. Import `workflow.template.json`.
2. Create the following credentials in the n8n UI and assign them to the corresponding nodes.
   - Telegram API Bot Token
   - OpenAI API Key
   - Gmail OAuth2
   - Google Calendar OAuth2
3. Update the email address in the Google Calendar nodes to match your own calendar account.
4. Keep the Simple Memory `sessionKey` scoped to the Telegram chat. Use `={{ $('Telegram Trigger').item.json.message.chat.id }}`.

### Notes

- To transcribe voice messages, enable downloads in the Telegram **Get a file** node and select the downloaded file as the transcription node's binary input.
- Split long responses to stay within Telegram's character limit.
- Keep personal data and tokens out of the repository. The template ships without credentials.

### Security

Keep secret keys out of the repository. After publishing, consider rotating the n8n webhook and credentials.

### License

MIT
