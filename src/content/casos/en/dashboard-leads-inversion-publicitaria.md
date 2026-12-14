---
title: Lead and ad spend dashboard with Kommo and Meta Ads
description: Sales reporting that brings together the CRM funnel and Meta Ads spend.
role: backend
sector: Real estate
technologies:
  - TypeScript
  - Node.js
  - Hono
  - React
  - PostgreSQL
  - Drizzle ORM
  - Better Auth
  - Docker
---

## Problem

The client needed to know which funnel stage their leads were in, which ads and audiences they came from, and how much was spent to get them, with data split between their CRM and Meta.

## Role and responsibility

- I developed the backend, data synchronization, dashboard, and tests.
- I migrated persistence to PostgreSQL and prepared the production deployment.

## Users

- The client's sales and marketing team.
- Administrators who manage access and synchronization.

## Delivered solution

Authenticated dashboard with:

- Cohorts by current stage and activity by event date.
- Period comparison and a cumulative funnel.
- Matrices by ad and audience, plus a report by lead form.
- Meta spend, results, and cost per lead.
- On-demand and optionally scheduled synchronization.

## Architecture and integrations

- Hono API on Node.js and strict TypeScript.
- React and Vite interface.
- Private PostgreSQL with Drizzle ORM and versioned migrations.
- Kommo through OAuth and the Meta Marketing API, both read-only.
- Sessions and users with Better Auth, with no public sign-up.
- Containerized deployment with Dokploy.

## Technical decisions

- Keep Kommo and Meta metrics separate, never mixing them as numerator and denominator.
- Show missing data as unavailable instead of replacing it with zero.
- Keep the last valid synchronization when a source fails.
- Encrypt the CRM connection credentials in the database.
- State the source, date basis, and calculation limits in each report.

## Result

The dashboard was deployed to production and brings sales tracking and ad spend together in one place. Specific metrics remain confidential.
