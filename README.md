# FashionHub AI Customer Support Agent

<p align="center">
An AI-powered customer support automation workflow built using <strong>n8n</strong>, <strong>OpenAI GPT Models</strong>, and <strong>Gmail API</strong>.
</p>

<p align="center">

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--5%20Mini-412991?style=for-the-badge)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

---

# Project Overview

FashionHub AI Customer Support Agent is an intelligent workflow automation system that automatically handles customer support emails for an e-commerce platform.

Instead of manually reading every incoming email, the workflow continuously monitors Gmail, classifies customer support requests using AI, generates professional responses using Large Language Models (LLMs), and replies directly within the original Gmail conversation.

The project demonstrates practical implementation of:

- AI Workflow Automation
- Prompt Engineering
- LLM Integration
- Email Automation
- Context Management
- Business Process Automation

---

# Architecture

<p align="center">

<img src="assets/architecture.png" width="900">

</p>

---

# Complete Workflow

<p align="center">

<img src="assets/workflow.png" width="1000">

</p>

---

# Features

- Automated Gmail monitoring
- AI-powered intent classification
- Automatic customer support filtering
- Context-aware AI responses
- Gmail thread memory
- Automatic email replies
- Professional response generation
- Human-like conversational tone
- Modular workflow architecture
- Low-cost AI inference

---

# Workflow Pipeline

```
Customer Email
        │
        ▼
 Gmail Trigger
        │
        ▼
 Intent Classifier
 (GPT-4.1 Nano)
        │
 ┌──────┴──────┐
 │             │
Not CS         CS
 │             │
 ▼             ▼
Stop       AI Agent
               │
      ┌────────┼────────┐
      ▼        ▼        ▼
 Memory   GPT-5 Mini   Gmail Reply
               │
               ▼
 Automated Customer Reply
```

---

# AI Components

## Intent Classifier

**Model**

GPT-4.1 Nano

Purpose

- Detect customer support emails
- Filter unrelated emails
- Reduce unnecessary AI costs
- Route only relevant emails to the AI Agent

### Node Preview

<p align="center">

<img src="assets/classifier-node.png" width="900">

</p>

---

## Customer Support AI Agent

**Model**

GPT-5 Mini

Responsibilities

- Understand customer intent
- Generate professional responses
- Ask for missing information
- Maintain conversational context
- Automatically send replies using Gmail Tool

### Node Preview

<p align="center">

<img src="assets/ai-agent-node.png" width="900">

</p>

---

# Successful Workflow Execution

The following execution demonstrates the complete automation pipeline from Gmail Trigger to automated customer response.

<p align="center">

<img src="assets/execution.png" width="950">

</p>

---

# Automated Gmail Reply

Example of an AI-generated customer support response sent automatically within the original Gmail thread.

<p align="center">

<img src="assets/gmail-reply.png" width="900">

</p>

---

# Supported Customer Support Scenarios

The workflow currently handles:

- Wrong Product Received
- Damaged Product
- Missing Item
- Return Requests
- Exchange Requests
- Refund Requests
- Delivery Tracking
- Delivery Delays
- Payment Issues
- Order Cancellation
- Address Changes
- Size Issues
- Colour Issues
- Product Quality Issues
- Account Issues
- Complaints
- Feedback
- General Customer Enquiries

---

# Technology Stack

| Category | Technology |
|-----------|------------|
| Workflow Automation | n8n |
| AI Models | OpenAI GPT-5 Mini |
| Intent Classification | GPT-4.1 Nano |
| Email Integration | Gmail API |
| Context Management | n8n Simple Memory |
| Automation | Gmail Trigger |
| AI Agent | n8n AI Agent |

---

# Project Structure

```
FashionHub-AI-Customer-Support-Agent
│
├── assets/
│   ├── workflow.png
│   ├── architecture.png
│   ├── classifier-node.png
│   ├── ai-agent-node.png
│   ├── execution.png
│   └── gmail-reply.png
│
├── docs/
│   ├── architecture.md
│   ├── prompts.md
│   └── setup.md
│
├── workflow/
│   └── FashionHub_AI_Customer_Support_Workflow.json
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# Documentation

Detailed documentation is available inside the **docs** directory.

| Document | Description |
|----------|-------------|
| architecture.md | Workflow architecture and design decisions |
| prompts.md | AI prompts used for both models |
| setup.md | Complete setup and deployment guide |

---

# Importing the Workflow

1. Clone this repository.

2. Import the workflow JSON into n8n.

3. Configure:

- Gmail OAuth Credentials
- OpenAI Credentials

4. Activate the workflow.

5. Send a test customer support email.

The workflow will automatically classify, generate, and send a response.

---

# Future Improvements

- CRM Integration
- Order Database Lookup
- Shipping API Integration
- Human Approval Workflow
- Multi-language Support
- Sentiment Analysis
- Knowledge Base Integration
- RAG-powered Company Policy Retrieval
- Analytics Dashboard

---

# Security

The exported workflow **does not expose**:

- OpenAI API Keys
- Gmail OAuth Tokens
- Gmail Passwords

All credentials are securely referenced through n8n Credential Management.

---

# License

This project is licensed under the MIT License.

---

# Author

**Fathima Yasha**

AI Workflow Automation • Prompt Engineering • LLM Applications • Business Process Automation

---