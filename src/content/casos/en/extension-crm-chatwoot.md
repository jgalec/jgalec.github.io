---
title: CRM extension for Chatwoot
description: Pipelines, leads, and automations integrated into Chatwoot without modifying its core.
role: backend
order: 1
sector: Commercial distribution
technologies:
  - TypeScript
  - Node.js
  - Fastify
  - React
  - PostgreSQL
  - Docker
  - Playwright
---

## Problem

The team handled conversations in Chatwoot and needed to manage its leads from the same tool, without maintaining a modified version of the platform.

## Role and responsibility

- I developed the extension: interface, API, background processes, Chatwoot integration, and tests.
- I documented installation, upgrades, and rollback.

## What it adds to Chatwoot

- Configurable pipelines and stages, with a Kanban board and a list view.
- Leads linked to contacts and conversations, with owner, team, history, and lost reasons.
- Activities and pending tasks, filters, and bulk actions.
- A lead panel inside the conversation.
- Automations with triggers, conditions, and actions, with a record of each run and retries.
- Notifications and real-time board updates.
- Permissions based on each agent's role and visibility.
- Optional connector to link WhatsApp channels through QR codes.

## Architecture and integrations

- Fastify API on Node.js and TypeScript.
- Separate worker for automations.
- React interface, integrated into the Chatwoot dashboard and its conversations.
- PostgreSQL, with internal notifications for real-time events.
- Signed webhooks from Chatwoot.
- Containerized deployment with Docker.

## Technical decisions

- Keep the extension independent from the Chatwoot core.
- Reuse the Chatwoot session to authenticate and restrict access to each account.
- Run automations outside the interface requests.
- Avoid duplicate leads when creating them automatically.
- Test the integration against a real Chatwoot instance in an isolated environment.

## Result

The extension was deployed and adds sales management to the conversation tool. Generalizing it for other clients is still in progress.
