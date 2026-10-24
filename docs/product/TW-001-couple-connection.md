TW-001 — Couple Connection & Shared Bucket List

Product: Third Wheel
Owner: Penny Product — AI Product Owner
Sprint: 1
Status: Draft — awaiting founder approval
Priority: High

1. Feature objective

Enable two people to create individual Third Wheel accounts, securely connect as a couple using an invitation link or code, and maintain a shared bucket list of activities they want to experience together.

This is the foundation for future features including date planning, shared memories, relationship milestones, and gamification.

2. User stories

TW-001.1 — Create an account

As a new user,
I want to create my own Third Wheel account,
So that I have a personal identity within the app.

Acceptance criteria

* Users can register using email and password.
* Users can securely sign in and sign out.
* Users can reset a forgotten password.
* Users can set a display name.
* Users must verify their email before linking with a partner.
* Passwords are handled by the authentication provider, not stored in application tables.

TW-001.2 — Invite a partner

As a registered user,
I want to invite my partner using a link or code,
So that we can connect our accounts.

Acceptance criteria

* A user can generate a unique invitation code and shareable link.
* The invitation expires after 48 hours.
* The invitation can only be redeemed once.
* A user can revoke a pending invitation.
* The recipient must authenticate before accepting.
* The recipient sees the inviter’s display name and must explicitly accept.
* Both users receive confirmation when their accounts are linked.
* An invitation cannot be used to link an account to itself.
* Users already in a couple cannot accept another invitation.

TW-001.3 — Shared bucket list

As a connected partner,
I want to create a shared bucket list,
So that we can plan experiences together.

Acceptance criteria

* Either partner can create an activity.
* Each activity has a title and optional description.
* Both partners can view the same activities.
* Either partner can edit an activity.
* Either partner can mark an activity as completed or incomplete.
* Activities show whether they are planned or completed.
* Activities are ordered by newest first by default.
* Changes become visible to the other partner after refreshing or reopening the list.
* Activities cannot be viewed or modified by users outside the couple.

TW-001.4 — Couple management

As a connected user,
I want to view my connection status and manage my partnership,
So that I understand who can access my shared information.

Acceptance criteria

* Users can see their partner’s display name.
* Users can see whether they are connected or awaiting an invitation response.
* Users can revoke pending invitations.
* Users can disconnect from a partner after a confirmation step.
* After disconnection, neither user can access the former couple’s shared list through the app or API.
* Shared records are retained or deleted according to an explicitly defined data-retention policy; the technical team must resolve this before implementation.

3. MVP screens

1. Welcome / Sign In
2. Create Account
3. Email Verification / Password Reset
4. Connect With Partner
5. Accept Partner Invitation
6. Shared Bucket List
7. Add / Edit Activity
8. Couple Settings

4. Security and privacy requirements

* Each person has their own authenticated account.
* Every shared activity belongs to a couple, not to an individual login.
* Database-level access controls must prevent access by nonmembers.
* Invitations must be random, difficult to guess, and validated server-side.
* Invitation acceptance must be atomic to prevent duplicate or conflicting connections.
* Invitation links must not contain passwords or authentication credentials.
* Sensitive data must not be exposed through application logs.
* Account deletion and disconnection must be designed with privacy obligations in mind.

5. Out of scope for Sprint 1

* AI-generated date recommendations
* Photos and shared memory albums
* Push notifications
* Points, badges, and achievements
* Calendar integrations
* Paid subscriptions
* Multiple partners per account
* Offline editing and conflict resolution

6. Definition of Done

A feature is ready for founder review when:

* The approved acceptance criteria are implemented.
* Relevant automated tests pass.
* Bobby Bugs has independently reviewed the results.
* Archie Architect has reviewed authentication and access controls.
* Derek Deploy has confirmed the development build and CI checks.
* Known limitations and unresolved risks are documented.
* Miles Manager has prepared a demo and approval summary.

7. Open product decisions

* Should activity deletion be available in the MVP?
* Should the invitation expire after 48 hours or another duration?
* What happens to shared data when partners disconnect?
* Should completed activities record the completion date and person?
* Should users be able to change their display names?

Next handoff: Founder approval, followed by Daisy Design and Archie Architect.
