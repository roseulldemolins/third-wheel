TW-001 — Archie Architect Handoff

Role: Solution Architect
Status: Assigned — technical design pending

Objective

Design the secure technical implementation of individual accounts, couple connections, invitations, shared bucket-list records, and disconnection with restricted data retention.

Proposed stack

* React Native, Expo and TypeScript
* Supabase Authentication
* PostgreSQL
* Supabase Row Level Security
* Server-side functions for privileged operations
* Scheduled deletion process

Initial data model

Design the following entities:

* profiles — individual user profiles
* couples — couple identity, status and disconnection timestamp
* couple_members — membership records for the two partners
* partner_invitations — invitation tokens, expiration, status and inviter
* bucket_list_items — couple-owned activities and completion state

Critical security requirements

1. Each user authenticates with an individual account.
2. Active couple membership is required for every shared-data operation.
3. A disconnected couple’s data must be inaccessible through database policies and server APIs.
4. Invitation redemption must be atomic and prevent conflicting partnerships.
5. Invitation tokens must be unpredictable, single-use and time-limited.
6. Privileged credentials must never be embedded in the mobile application.
7. Disconnection must immediately invalidate shared-data authorization.
8. Retained records must remain inaccessible to former partners.
9. The deletion job must support retries, monitoring and audit evidence.
10. Cached data, active sessions, backups and restoration procedures must be considered.

Architecture decisions required

* Define the authorization and membership model.
* Define secure invitation creation and redemption.
* Define atomic disconnection behavior.
* Define how retention expiration triggers deletion.
* Define data subject deletion and export handling.
* Define backup retention and restoration safeguards.
* Define test cases for concurrent requests and unauthorized access.

Deliverables

* Architecture overview
* Database schema proposal
* Row Level Security design
* API and server-function contracts
* Security threat assessment
* Retention and deletion design
* Architecture decision records

Completion criteria

The proposed architecture must be reviewed before Cody Code begins implementing security-sensitive features.

Founder approval required

No production infrastructure, paid services or live-data migrations without authorization.
