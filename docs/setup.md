# Setup Guide

## Requirements

- n8n
- Gmail Account
- OpenAI Account

---

## Import Workflow

1. Download the workflow JSON.

2. Open n8n.

3. Click Import Workflow.

4. Select:

```
FashionHub_AI_Customer_Support_Workflow.json
```

---

## Configure Gmail

Create Gmail OAuth credentials.

Connect them to:

- Gmail Trigger
- Gmail Reply Tool

---

## Configure OpenAI

Create an OpenAI credential.

Connect it to:

- GPT-4.1 Nano
- GPT-5 Mini

---

## Activate Workflow

Click:

```
Active
```

The workflow will now monitor Gmail automatically.

---

## Testing

Send a customer support email.

Examples:

```
My order arrived damaged.
```

```
I received the wrong size.
```

```
I'd like to return my order.
```

The workflow should:

1. Receive the email.

2. Classify it.

3. Generate a response.

4. Reply automatically.

---

## Troubleshooting

### Gmail Trigger does not fire

- Verify Gmail OAuth.
- Ensure workflow is Active.

---

### AI does not respond

- Verify OpenAI credentials.
- Check API usage.

---

### Gmail Reply Tool fails

- Verify Gmail permissions.
- Check Reply Tool configuration.

---

## Security

The exported workflow does not contain:

- Gmail passwords
- OAuth tokens
- OpenAI API keys

Credentials are referenced securely through n8n credential management.