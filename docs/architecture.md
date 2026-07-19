# Architecture

## Overview

FashionHub AI Customer Support Agent is an AI-powered workflow automation built using **n8n**, **OpenAI GPT Models**, and **Gmail API**.

The workflow automatically monitors incoming Gmail messages, classifies customer support requests, generates professional responses using AI, and replies within the original email thread.

---

## Workflow

```
Incoming Email
      │
      ▼
 Gmail Trigger
      │
      ▼
Intent Classifier
(GPT-4.1 Nano)
      │
 ┌────┴────┐
 │         │
Not CS     CS
 │         │
 ▼         ▼
Stop    AI Agent
            │
      ┌─────┼──────┐
      │     │      │
 GPT-5   Memory Gmail Tool
 Mini
      │
      ▼
Automatic Reply
```

---

## Components

### Gmail Trigger

Continuously monitors incoming Gmail messages and initiates the workflow whenever a new email is received.

---

### Intent Classifier

Model:

```
GPT-4.1 Nano
```

Responsibilities:

- Classify incoming emails
- Identify customer support requests
- Ignore unrelated emails
- Reduce AI inference cost

---

### Decision Node

Determines whether the email is related to customer support.

If:

```
CS
```

The workflow continues.

Otherwise, it stops.

---

### AI Customer Support Agent

Model:

```
GPT-5 Mini
```

Responsibilities:

- Understand customer intent
- Generate natural responses
- Maintain professional tone
- Request missing information
- Use Gmail Reply Tool

---

### Memory

Conversation memory is maintained using Gmail Thread ID.

This ensures replies remain contextual across multiple emails.

---

### Gmail Reply Tool

Automatically sends the generated response within the original email thread.

---

## Design Decisions

### GPT-4.1 Nano

Used because:

- Fast
- Low cost
- Excellent for binary classification

---

### GPT-5 Mini

Used because:

- Better reasoning
- Better writing quality
- More natural customer support responses

---

## Future Improvements

- CRM Integration
- Order Database Lookup
- Shipping API
- Human Approval Workflow
- Multi-language Support
- Analytics Dashboard
- Knowledge Base Integration