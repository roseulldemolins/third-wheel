TW-001 — Disconnection and Shared Data Retention Policy

Owner: Penny Product
Status: Proposed — awaiting founder approval and privacy review
Applies to: Couple Connection & Shared Bucket List

Purpose

Protect each partner’s privacy when a couple disconnects while allowing a limited, secure period before shared records are deleted.

Proposed rules

1. Either partner may disconnect without requiring the other’s permission.
2. Disconnection immediately revokes both partners’ access to the former couple’s shared data.
3. Both partners retain their individual accounts and personal profile information.
4. Shared bucket-list records enter a restricted retention state for 30 days.
5. Neither former partner may view, edit, export, restore, or otherwise access those records during retention.
6. Reconnecting does not automatically restore a previous couple’s data.
7. After 30 days, eligible shared records are deleted from the active application database through a scheduled deletion process.
8. Backups follow a documented expiration schedule. Deleted records must not become accessible again through routine restoration.
9. Any legally required retention, privacy requests, or exceptional holds must be handled under a documented, narrowly scoped process.
10. The app must explain the consequences of disconnection before the user confirms it.

Acceptance criteria

* A user can initiate disconnection from Couple Settings.
* A confirmation screen explains immediate access loss and the proposed 30-day deletion schedule.
* Disconnection is enforced server-side.
* Both former partners immediately lose access to all shared records, including through direct API requests.
* Previously issued invitations cannot be reused.
* Individual user accounts remain active.
* Retained data is inaccessible through ordinary app and API operations.
* A scheduled process deletes eligible records after the retention period.
* Deletion failures are logged and retried without exposing sensitive record contents.
* Automated tests verify authorization, retention and deletion behavior.

Privacy and legal review required

Before release, validate the retention purpose and duration, privacy notice, data subject rights, account deletion behavior, backup handling, and whether any exception to deletion is justified.

Deferred functionality

* Exporting shared memories
* Restoring a previous partnership
* Partner-specific ownership of shared records
* Disconnection notifications beyond essential account-status updates

Open implementation questions

* How will the database enforce access revocation immediately?
* How will scheduled deletion and retries work?
* How long will backup copies persist?
* What happens to active sessions and cached shared data?
* How will privacy and erasure requests override the default retention schedule?

Next: Daisy Design and Archie Architect review this policy before implementation.
