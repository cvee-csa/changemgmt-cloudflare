# Cloudflare DNS API Token Rotation

Change-management process for rotating the Cloudflare DNS API token.

---

## Purpose

This document defines the controlled process for rotating the Cloudflare DNS API token used by CSA systems and scripts. Use this process for scheduled credential rotation, suspected exposure, ownership changes, or any permission or scope change affecting the token.

The goal is to rotate the token without interrupting DNS-dependent operations, while preserving approval records, rollback options, and validation evidence.

This process combines:

- Cloudflare-specific API token best practices
- general security credential-rotation practice
- CSA internal change-management expectations

---

## Systems In Scope

As of August 11, 2026, the current known Cloudflare token use cases are:

1. `it-service-inventory/verify/cloudflare_sync.py`
   Requires `CLOUDFLARE_TOKEN` for Cloudflare zone and DNS record reads. Existing script comments indicate `Zone:Read` is sufficient.
2. `it-service-inventory/verify/it_inventory_verify.py`
   Uses `CLOUDFLARE_TOKEN` for Cloudflare verification tasks and Cloudflare Registrar expiry checks. Existing code comments indicate `Zone:Read` plus `Registrar:Read` may be required for registrar lookups.

Before each rotation, confirm whether additional systems, automations, CI jobs, secrets managers, or local machines also use the token.

---

## Cloudflare Best-Practice Controls

The following controls are based on Cloudflare's documented API token model and should be treated as the default design standard unless there is a documented exception:

1. Use API tokens, not the Global API Key.
   Cloudflare recommends API tokens as the more secure authentication method whenever possible.
2. Apply least privilege.
   Grant only the minimum permission groups required for the exact workflow.
3. Scope access narrowly.
   Restrict the token to only the required account and or zone resources.
4. Prefer separate tokens for separate use cases.
   Do not keep one broad shared token if smaller-purpose tokens can be used instead.
5. Protect the secret value.
   The token secret must never be committed to the repo, placed in plaintext notes, or pasted into tickets.
6. Use runtime restrictions when operationally feasible.
   Apply IP restrictions and a token TTL or expiration window where the consuming system supports it.
7. Review who can use APIs.
   Cloudflare account and member API access should be reviewed alongside token rotation for high-impact credentials.

If any of these controls cannot be used, document the exception and business reason in the change ticket.

---

## Change Classification

Treat Cloudflare DNS API token rotation as a standard high-impact security change because an invalid token can break inventory checks, registrar visibility, or any automation that reads or updates Cloudflare DNS.

Use the following triggers:

- scheduled rotation
- emergency rotation
- scope-change rotation

### Scheduled Rotation

Planned recurring credential hygiene.

### Emergency Rotation

Suspected exposure, staff departure, or unauthorized use.

### Scope-Change Rotation

Token permissions need to be reduced, expanded, or split into separate tokens.

Emergency rotations may be executed immediately, but the ticket, evidence, and post-change review are still required.

---

## Roles And Approvals

### Requestor

The person opening the change and documenting the business reason.

### Implementer

The person creating the new token, updating secret storage, validating dependent systems, and retiring the old token.

### Approver

Use the current Cloudflare and infrastructure approval path. Existing CSA references identify Ryan Bergsma for Cloudflare write-access decisions and Kurt Seifried for security and infrastructure escalations. Verify current ownership before execution.

### Separation Of Duties

Whenever practical:

- requestor and approver should be different people
- implementer and approver should be different people
- emergency rotations may compress roles, but the exception must be documented in the ticket

---

## Required Records

All rotations must have a Zendesk IT ticket or equivalent tracked change record. The ticket should include:

- change reason
- systems using the token
- current token owner
- planned execution window
- approver name and date
- validation results
- rollback outcome if used
- old token revocation confirmation

Do not place the actual token value in the ticket, repo, screenshots, or notes.

---

## Pre-Change Checklist

- [ ] Open or confirm the change ticket
- [ ] Confirm the reason for rotation: scheduled, emergency, or scope change
- [ ] Identify every known consumer of `CLOUDFLARE_TOKEN`
- [ ] Confirm required Cloudflare API scopes for each consumer
- [ ] Confirm whether access can be limited to specific zones or accounts
- [ ] Decide whether one shared token is still appropriate or whether tokens should be split by use case
- [ ] Confirm where the token is stored today: local env file, CI secret, 1Password, secrets manager, or automation platform
- [ ] Confirm whether IP restrictions can be applied safely
- [ ] Confirm whether a TTL or expiration date should be applied
- [ ] Confirm who can create and revoke Cloudflare API tokens
- [ ] Choose a low-risk implementation window
- [ ] Prepare validation commands or test steps
- [ ] Confirm rollback plan before making changes

---

## Recommended Scope Design

Prefer least privilege:

- If only `cloudflare_sync.py` needs access, use a token limited to `Zone:Read`.
- If `it_inventory_verify.py` must check registrar expiry, add `Registrar:Read` only if that feature is still in use.
- If different automations need different permissions, create separate tokens instead of one broader shared token.
- If only a subset of zones is needed, scope the token to those zones rather than the full account where possible.

Prefer additional Cloudflare restrictions when they will not break operations:

- Apply client IP allowlisting if the token is used only from stable runner or office IPs.
- Apply a TTL or expiration date for tokens tied to temporary migrations, testing, or one-time operational work.
- For long-lived automation tokens, define a review cadence even if TTL is not practical.

If you keep a shared token, document why broader scope is still necessary.

---

## Exceptions

An exception must be documented if any of the following are true:

- a single token is kept for multiple unrelated workflows
- the token is scoped broader than the exact zones or accounts needed
- IP restrictions are not applied even though the token runs from stable infrastructure
- no TTL is used for a temporary or project-specific token
- registrar permissions are retained even though registrar checks are no longer required

Each exception should state:

- what control is being bypassed
- why it is operationally necessary
- who approved the exception
- when it will be reviewed again

---

## Rotation Procedure

### Phase 1: Prepare

1. Create or update the change ticket and record the reason for rotation.
2. Inventory all consumers of the existing token.
3. Confirm the minimum required scopes and account or zone access.
4. Confirm the storage locations that must be updated.
5. Notify affected stakeholders if the rotation could affect scheduled jobs or verification runs.

### Phase 2: Create The Replacement Token

1. In Cloudflare, create a new API token with the approved minimum permissions.
2. Name the token so its purpose is obvious, for example `CSA DNS Inventory Read` or `CSA Cloudflare Registrar Verification`.
3. Set any available metadata such as owner, purpose, and review date.
4. If operationally feasible, apply Cloudflare token restrictions:
   - allowed source IP ranges
   - token start and end validity dates
5. Scope the token only to the required resources.
6. Copy the token directly into the approved secret store. Do not paste it into notes or the repo.

### Phase 3: Update Secret Storage

Update the new token everywhere the old token is consumed.

Typical locations to verify:

- local shell environment or `.env` file used for manual runs
- CI or CD secret variables
- 1Password secure note or vault item
- automation platforms such as Zapier or other job runners
- internal server or cron environment variables

If more than one environment uses the token, update non-production or low-risk consumers first when possible.

### Phase 4: Validate Before Revoking The Old Token

Validate every known use case while the old token still exists.

Minimum validation for the currently observed scripts:

1. Run the Cloudflare zone sync workflow and confirm it can list zones and DNS records.
2. Run the Cloudflare inventory verification workflow and confirm it authenticates successfully.
3. If registrar expiry checks are expected, confirm registrar domain queries still succeed.
4. If IP restrictions were added, validate from the real execution environment rather than only from a local shell.
5. If a TTL or validity window was added, confirm the token is active for the intended dates.
6. Review logs or console output for `401`, `403`, scope, zone, account-access, or restriction-related errors.

If any consumer fails, stop and correct scope or secret placement before revoking the old token.

### Phase 5: Revoke The Old Token

1. Reconfirm that all validations passed.
2. Revoke or delete the old Cloudflare API token.
3. Confirm no automation still depends on it.
4. Record the revocation date and person who performed it.

### Phase 6: Close And Audit

1. Add validation evidence to the change ticket.
2. Record the final token name, scope summary, storage locations updated, and revocation confirmation.
3. Note any follow-up actions, such as splitting shared tokens or reducing scopes.
4. Close the ticket after the change is verified stable.

---

## Validation Evidence

Capture evidence that proves the rotation worked without exposing the token itself:

- date and time of rotation
- name of implementer
- token purpose and scope summary
- whether Cloudflare IP restrictions were applied
- whether TTL or expiration was applied
- successful script run or job run after update
- confirmation that the old token was revoked
- any exceptions, failures, or temporary workarounds

Acceptable evidence examples:

- redacted terminal output
- screenshot of successful job status without secret values
- ticket note summarizing successful validation
- secret manager audit trail showing update time

---

## Rollback Plan

If validation fails and the issue cannot be corrected quickly:

1. Re-enable service by restoring the previous known-good token only if it has not yet been revoked.
2. If the old token was already revoked, create a replacement token matching the previously working scope.
3. Update all affected secret stores.
4. Re-run validation.
5. Document the rollback in the ticket and schedule a new rotation attempt.

Do not leave both old and new tokens active longer than necessary.

---

## Emergency Rotation Notes

Use emergency handling when exposure is suspected or a privileged staff transition requires immediate action.

In an emergency:

1. Create the replacement token first.
2. Update the highest-risk or most critical consumers immediately.
3. Validate essential operations.
4. Revoke the old token as soon as minimum service continuity is confirmed.
5. Backfill documentation and approval notes in the ticket the same day.

If compromise is suspected, review Cloudflare audit logs and related systems for unauthorized activity.

---

## Ticket Template

Use the following structure in Zendesk or the change record:

**Subject:** Cloudflare DNS API token rotation

**Reason for change:**
- Scheduled rotation / suspected exposure / scope reduction / owner change

**Systems using token:**
- `it-service-inventory/verify/cloudflare_sync.py`
- `it-service-inventory/verify/it_inventory_verify.py`
- Other confirmed consumers:

**Required scopes:**
- `Zone:Read`
- `Registrar:Read` if registrar checks are required

**Cloudflare restrictions:**
- Zone or account scope:
- IP restrictions:
- TTL or expiration:

**Exceptions approved:**
- None / describe exception

**Execution window:**
- Date:
- Time:

**Approver:**
- Name:
- Approval date:

**Validation performed:**
- Zone sync:
- Inventory verification:
- Registrar lookup:

**Old token revoked:**
- Yes / No
- Revoked by:
- Date:

**Follow-up actions:**
- Split token by use case / reduce scopes / update documentation / none

---

## Review Cadence

Review this process whenever:

- Cloudflare token consumers change
- token scopes change
- secret storage locations change
- ownership of Cloudflare administration changes
- an incident reveals a gap in the process

At minimum, review it during the next scheduled token rotation cycle.

---

## Source Alignment

The Cloudflare-specific controls in this document are intended to align with Cloudflare's published guidance on:

- preferring API tokens over global API keys
- applying least-privilege permission groups
- restricting tokens by resource scope
- using IP restrictions and TTL where feasible
- controlling who has API access

The ticket workflow, approval path, and audit format are CSA internal process choices layered on top of those platform controls.
