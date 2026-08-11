# Cloudflare Change Management

Change-management documentation for Cloudflare administrative and credential changes, with an initial focus on DNS API token rotation.

## Documents

- [Cloudflare DNS API Token Rotation](docs/cloudflare-dns-api-token-rotation.md)

## Purpose

This repo is intended to hold Cloudflare-specific operational change procedures that are:

- easy to review and approve
- aligned with Cloudflare API token best practices
- usable as working runbooks during execution
- suitable for audit and post-change evidence capture

## Current Scope

As of August 11, 2026, this repo includes:

- a change-management runbook for rotating the Cloudflare DNS API token

## Notes

The runbook combines:

- Cloudflare-specific API token guidance such as least privilege, narrow scoping, and token restrictions
- general change-management controls such as approvals, rollback, validation, and evidence capture
- CSA-style operational documentation structure
