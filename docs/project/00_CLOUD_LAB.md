# Cloud Lab

## TL;DR

- Choose one provider, one region and a spending limit before creating resources.
- Start with one disposable environment that has a documented owner and expiry.
- Use the [Specs Hub](../SPECS.md) to find work once it has a written specification.

---

## What Lives Here

This lab owns cloud identity, networks, compute, storage, billing checks and teardown procedures. The [Home Lab](https://github.com/leo9iota/home-lab) owns the physical hosts and household services. Keep cloud experiments independent of the home network until a specific exercise needs connectivity.

## Current Baseline

This repository contains a design and learning plan. There is no provisioned environment recorded here. Provider selection, credentials, region and budget remain operator decisions.

## First Milestone

Create a costed plan for a small Linux guest with private access. A reviewer should be able to identify who can reach it, what it costs while idle and how to verify removal before anyone approves deployment.

## Reading Order

[Architecture](./01_ARCHITECTURE.md) · [Recommended stack](./02_TECH_STACK.md) · [Roadmap](./03_ROADMAP.md)

Return to the [Project Hub](../PROJECT.md).
