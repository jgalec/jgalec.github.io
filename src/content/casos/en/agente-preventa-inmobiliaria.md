---
title: AI agent for a pre-sale real estate project
description: WhatsApp support with form context, media by unit type, and handoff to human advisors.
role: automation
sector: Real estate
technologies:
  - n8n
  - Kommo
  - Google Calendar
  - Google Docs
---

## Problem

The sales team needed to handle initial WhatsApp inquiries about a pre-sale project with consistent, approved information, without asking again what a prospect had already answered in a form.

## Role and responsibility

- I was the technical lead for the design, implementation, and testing of the n8n workflow and the agent instructions.
- I documented updates and their validation in client reports.

## Users

- The project's sales team and advisors.
- Prospects asking about apartments and looking to visit the project.

## Delivered solution

Sales agent able to:

- Process text, audio, and image messages.
- Answer questions about the project, unit types, and units using an approved catalog and document base.
- Share the image for the requested unit type without repeating it in the conversation.
- Record in the CRM the commercial information a prospect states and update stages when appropriate.
- Use form context for leads coming from Facebook to avoid repeated questions.
- Hand off to a person when the prospect asks for an advisor or no verified answer exists.

## Core workflow

1. A prospect writes on WhatsApp and the message reaches the CRM.
2. The workflow looks up the lead and selects the instructions according to its source.
3. The agent queries the catalog and document base before stating facts.
4. When appropriate, it sends media and records the stated information.
5. On handoff, it disables AI for that lead, changes its stage, and creates a task with the reason.

## Architecture and integrations

- Orchestration: n8n, with sub-workflows for sales classification, media, appointments, and human support.
- CRM and channel: Kommo and WhatsApp.
- Agent instructions: Google Docs.
- Scheduling: Google Calendar.

## Technical decisions

- Separate instructions depending on whether form context is available.
- Query different sources for general information and inventory.
- Communicate a scheduling result only when the operation is confirmed.
- Before changing a stage automatically, check that the lead has not moved to human support.

## Guardrails and limits

- It does not assess credit or guarantee returns, availability, reservations, or approvals.
- It does not request documents or sensitive financial information in the chat.
- Inquiries without approved information are handed off to a person.

## Scheduling evolution

The first version checked availability and created, rescheduled, and canceled visits in Google Calendar. Later, at the client's request, the agent stopped scheduling and began handing visits off to an advisor, who confirms the date and time.

## Result

A sales support agent integrated with the CRM was delivered, with customer support, media, and appointment management validated. Specific metrics remain confidential.
