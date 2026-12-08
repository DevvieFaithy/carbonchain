# CarbonChain Documentation

Complete documentation index for the CarbonChain Stellar/Soroban carbon credit registry, marketplace, API, and frontend.

## Core & Architecture

- [System Architecture](architecture.md) — End-to-end system design, smart contract interactions, and data flows
- [Quick Start Guide](../QUICK_START.md) — Fast local setup and usage examples
- [Windows Setup Guide](../WINDOWS_SETUP.md) — Windows-specific development instructions
- [Claims Audit](CLAIMS_AUDIT.md) — Evidence-backed audit of implemented features vs. roadmap items

## Smart Contracts (Soroban)

- [Contract Storage Layout](contracts/storage-layout.md) — On-chain storage keys, TTL policies, and schema design
- [Gas & Resource Benchmarks](contracts/gas-benchmarks.md) — Soroban CPU/memory footprint and optimization benchmarks

## Features & API Design

- [Error Codes Reference](features/ERROR_CODES_REFERENCE.md) — Stable error codes across contracts and API
- [SEP-10 Authentication](features/SEP10_AUTH.md) — Stellar Freighter wallet challenge/response authentication
- [Anchor Info Discovery](features/ANCHOR_INFO_DISCOVERY.md) — `stellar.toml` parsing and caching
- [Domain Validation](features/DOMAIN_VALIDATION.md) — Anchor domain verification
- [Metadata Cache](features/METADATA_CACHE.md) — TTL-based metadata caching strategy
- [Request ID Propagation](features/REQUEST_ID_PROPAGATION.md) — End-to-end UUID request tracing
- [Retry & Backoff](features/RETRY_BACKOFF.md) — Exponential backoff and fault tolerance
- [Routing Strategy](features/ROUTING_STRATEGY.md) — Marketplace and transaction routing
- [Status Monitor](features/STATUS_MONITOR.md) — Verifier node and service health monitoring
- [Transaction State Tracker](features/TRANSACTION_STATE_TRACKER.md) — Credit lifecycle state machine
- [Webhook Monitor](features/WEBHOOK_MONITOR.md) — MRV oracle & event webhook delivery monitoring
- [Logging](features/LOGGING.md) — Structured logging configuration
- [Accessibility (WCAG 2.1 AA)](features/ACCESSIBILITY.md) — Frontend accessibility standards and audit gates

## Developer & Operations Guides

- [Accessibility Developer Guide](guides/A11Y_DEVELOPER_GUIDE.md) — Writing accessible Angular templates and a11y tests
- [Redis High Availability](ops/redis-ha.md) — Production Redis clustering and failover
- [Secrets Management](ops/secrets-management.md) — Key management and environment hardening
- [Performance Baseline](performance/baseline.md) — API and contract load-testing baselines
- [Contributing Guidelines](../CONTRIBUTING.md) — Code style, commit conventions, and PR standards
- [Security Policy](../SECURITY.md) — Vulnerability reporting and security architecture
