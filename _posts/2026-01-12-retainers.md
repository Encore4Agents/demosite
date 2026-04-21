---
layout: post
title: "Why we built retainers as a first-class concept"
date: 2026-01-12 08:30:00 -0500
categories: engineering product
author: Léa Vidal, Product
---

Most agency tools treat retainers as an afterthought — a tag on a project,
or a clever use of recurring invoices. We think that's backwards.

## The problem with bolt-on retainers

When retainers are a tag, you end up doing retainer math in spreadsheets:

- How many hours did this retainer burn last month?
- How much rolled over?
- Are we on pace to blow through it?
- If the client upgraded mid-cycle, what's the prorated balance?

Every agency we talked to had a different spreadsheet for this, and every
spreadsheet had at least one bug.

## What "first-class" actually means

In Agencio, a retainer is its own object with its own contract, rollover
rules, and balance ledger. Time logged against a retainer project posts to
the retainer's ledger automatically. Rollovers run on contract anniversary,
not calendar month. Mid-cycle changes prorate without anyone having to do
the math.

That means:

- **Real-time balance.** Every retainer page shows burn against contracted
  hours, updated as time is logged.
- **Honest rollover.** You configure the rule (cap, decay, expiration) once.
  It just runs.
- **Clean handoff to finance.** When it's time to invoice, the retainer's
  ledger is the invoice — no CSV gymnastics.

## Why this matters for architecture

Retainers as first-class objects also let us build things that are
impossible otherwise: cross-client retainer reporting, contract-level
profitability, renewal forecasting based on historical burn patterns.

Those are shipping this year. The Spring release has the first piece
([retainer forecasting]({% post_url 2026-04-15-spring-release %})), and
renewal risk scoring is next.
