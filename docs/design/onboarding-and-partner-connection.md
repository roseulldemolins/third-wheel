Third Wheel

UI/UX Specification — Onboarding & Partner Connection

Version: 1.0
Design owner: Daisy — UI/UX Designer
Status: Approved design direction; ready for engineering handoff
Platform: React Native / Expo (iOS and Android)

1. Product experience

Third Wheel helps couples plan experiences, remember meaningful moments, organise shared life and enjoy activities together.

Design principles

* Playful but premium
* Minimal and welcoming
* Explore before creating an account
* One clear primary action per screen
* Private by default until users explicitly share
* Celebrate connection without creating pressure
* Accessible and comfortable on mobile devices

2. Visual design system

Colour palette

Token	Colour	Hex
Primary	Deep Teal	#004A50
Dark	Midnight	#222B45
Background	Warm Ivory	#FAF8F1
Secondary	Sage	#88A995
Accent	Coral	#FF7868
Warm Accent	Apricot	#F3B58C
Reward	Gold	#E8BA5E
Primary Text	Dark Forest	#203C39

Typography

* Display: Playfair Display
* Interface and body: Inter
* Minimum normal body size: 16px
* Clear heading hierarchy
* Support dynamic text scaling

Components

* Rounded cards (16–20px radius)
* Primary buttons in teal or contextually appropriate gold/coral
* Outlined secondary buttons
* Generous spacing using an 8px grid
* Minimal line icons
* Native bottom sheets and sharing interfaces where appropriate

Theme: Dark teal for welcome and celebrations; warm ivory for everyday use.

3. Screen specifications

ONB-01 — Welcome

Purpose: Communicate Third Wheel’s value immediately.

Content:

* Third Wheel wordmark
* Tagline: “Little things. Big moments.”
* Primary: Explore the app
* Secondary: I already have an account

No account required.

ONB-02 — Discover

Purpose: Explain the product quickly.

Show four benefits:

* Plan experiences together
* Capture memories
* Organise shared lists
* Enjoy challenges and rewards

Allow users to continue or skip.

ONB-03 — Interests

Purpose: Improve initial recommendations.

Optional interests include food, travel, outdoor activities, entertainment and at-home experiences.

Users may select multiple interests or skip.

No sensitive relationship questionnaire.

ONB-04 — Explore

Purpose: Demonstrate value before registration.

Users can browse example activities, see sample features and interact with previews.

Saving or inviting triggers account creation.

Clearly distinguish demonstrations from saved content.

AUTH-01 — Create Account

Purpose: Securely establish an identity.

Support an initial authentication method appropriate to the MVP, with Apple/Google options considered for later or included if configured.

Explain why an account is required.

After successful registration, return users to their intended action.

INV-01 — Invite Partner

Purpose: Initiate a secure connection.

* Primary: Share invite link
* Secondary: Maybe later
* Use native sharing
* Allow copying the link
* Explain that existing personal content remains private

INV-02 — Waiting for Partner

Purpose: Provide reassurance while an invitation is pending.

* Display pending status
* Allow resending/sharing the invitation
* Allow cancellation
* Permit continued solo exploration

INV-03 — Accept Invitation

Purpose: Let the invited person make an informed choice.

* Identify the inviting partner
* Explain the shared space
* Primary: Accept invitation
* Secondary: Decline
* Require authentication
* Do not connect automatically when a link opens

INV-04 — Connection Success

Purpose: Celebrate the creation of a shared space.

* Headline: “You’re connected!”
* Brief, subtle heart animation
* Explain that the shared space is ready
* Primary: Continue

INV-05 — First Shared Activity

Purpose: Help the couple experience immediate value.

* Headline: “Your first adventure together”
* Present one recommended activity
* Primary: Let’s do it
* Secondary: Show another
* Tertiary: Skip to our home

Suggestions should be simple, achievable and appropriate for new users.

HOME-01 — Shared Home

Purpose: Provide an actionable starting point.

Content hierarchy:

1. One Next Best Action, dismissible
2. Continue where you left off
3. Our progress
4. Relevant inspiration
5. Navigation to Adventure Book, Explore and Lists

Avoid duplicating the same activity in Next Best Action and Continue.

4. Privacy and connection rules

* Browsing previews requires no account.
* Saving persistent content requires authentication.
* Existing personal content is not automatically shared upon connection.
* Invitations expire, are revocable and can only be accepted once.
* Accepting an invitation requires explicit confirmation.
* Access to shared content is restricted to authorised couple members.
* Disconnection immediately revokes shared access.
* Retention and deletion behaviour must comply with the separate TW-001 policy.

5. Accessibility

* Touch targets at least 44 × 44 points
* Text contrast meeting WCAG AA where applicable
* Screen reader labels for interactive controls
* Support reduced-motion preferences
* Never rely on colour alone to convey meaning
* Visible loading, error, empty and success states

6. MVP acceptance criteria

The onboarding and connection flow is complete when:

1. A new user can explore without registering.
2. Saving an idea prompts account creation.
3. The user returns to their intended action after authentication.
4. An authenticated user can generate and share an invitation link.
5. The invited partner can authenticate and explicitly accept or decline.
6. Both users can access the same shared home after acceptance.
7. Previously private items remain private.
8. Both partners can see a suggested first activity and skip it.
9. Expired, cancelled and reused invitations cannot establish connections.
10. The flow works on supported iOS and Android devices.

7. Engineering handoff

Implementation stack: Expo, React Native, TypeScript, Expo Router and Supabase.

Suggested build sequence

1. Design tokens and reusable UI components
2. Welcome and discovery screens
3. Guest exploration
4. Authentication and return-to-action
5. Invitation creation and acceptance
6. Connection success
7. First shared activity
8. Shared home

Out of scope for this first flow: QR pairing, advanced AI recommendations, elaborate animations, complex gamification and full guest data synchronisation.

Open implementation decisions: Authentication provider selection, invitation expiry duration, retention/deletion policy, deep-link configuration and first-activity recommendation rules.
