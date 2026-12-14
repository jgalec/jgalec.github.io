---
title: Sales dashboard integrated with Sperant
description: Work in progress to adapt a sales dashboard to a new real estate CRM.
role: backend
order: 4
sector: Real estate
technologies:
  - TypeScript
  - Node.js
  - Hono
  - React
  - PostgreSQL
  - Drizzle ORM
  - Vitest
---

## Problem

The real estate company needs sales reporting on top of Sperant. The starting point is a dashboard base built for another CRM, whose metrics and rules cannot be carried over without checking what each data point represents.

## Role and responsibility

- I adapt the existing base and develop the read integration, data model, views, and tests.
- I document the handover, the limits of each data point, and pending decisions.

## Users

- The real estate company's team. The final scope is still being defined.

## Built so far

- Read-only adapter for the Sperant API in a test environment.
- Aggregate captures of quotes, customer interactions, and units by project, month, or status.
- Summary, lead acquisition, and table views over test data.
- Retention policy, verifiable backups, and a script to create a least-privilege database role.

## Architecture and technologies

- Hono API on Node.js and TypeScript.
- React and Vite interface.
- PostgreSQL with Drizzle ORM and versioned migrations.
- Vitest tests with made-up data.

## Technical decisions

- Respect API rate limits and simulate by default before reading.
- Save a complete capture or nothing at all.
- Store counts instead of raw responses or personal data.
- Do not treat a customer as a lead or a quote as a sale without an approved definition.

## Project status

In development. It works only with test data, is not deployed, and does not represent the client's business metrics.
