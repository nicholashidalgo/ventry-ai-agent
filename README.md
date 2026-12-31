# Ventry – Your AI Front Desk

**Ventry** is an AI-powered assistant that automates front desk tasks for appointment-heavy businesses like clinics, salons, wellness practices, and more.

Built using **OpenAI Custom GPT Actions** and **Make.com**, Ventry can send SMS reminders, create calendar events in Google or Outlook, and reduce no-shows — all without writing code.

---

## Features

- Schedule Appointments  
  Create Google or Outlook calendar events using natural language

- Send SMS Reminders  
  Automatically send appointment confirmations, follow-ups, and reschedule notices via SMS

- Integrate with Make.com  
  Use Make scenarios to connect Twilio, Google Calendar, Microsoft 365, Airtable, and more

- Modular GPT Actions  
  Extendable using OpenAPI 3.1 actions connected to low-code backends

---

## Tech Stack

- [x] OpenAI GPT Actions (via `openapi.yaml`)
- [x] Make.com Webhooks (for SMS + Calendar logic)
- [x] Twilio (for sending SMS)
- [x] Google Calendar / Outlook (for event creation)
- [x] Optional: Airtable, Stripe, Slack, etc.

---

## Getting Started

### 1. Clone the Repo

```bash
git clone https://github.com/nicholashidalgo/ventry-ai-agent.git
cd ventry-ai-agent
