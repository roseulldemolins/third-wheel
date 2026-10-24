# Third Wheel — Design System v2.0

**Status:** Approved design direction
**Design Lead:** Daisy
**Software Engineer:** James
**Platform:** React Native / Expo
**Last updated:** 24 October 2026

## 1. Product Vision

Third Wheel is a couples app that helps partners strengthen their relationship, plan activities, discover new experiences, remember important things, organise shared lists, create memories and enjoy gentle gamification.

Brand tagline: **More of you, together.**

The experience should combine:
- Monzo's clarity and navigation
- Moneybox's approachable dashboards and progress
- Headspace's warmth, education and playful personality
- Deliveroo's simple discovery patterns

The app must feel warm, modern, sophisticated, friendly and subtly quirky.

Avoid childish typography, excessive hearts, corporate dashboards, clutter and unnecessary complexity.

## 2. Approved Brand Identity

### Logo — Balanced

The approved concept is **Option 1 — Balanced** from Daisy's five-option speech-bubble/heart logo board.

Construction:
- Two overlapping speech bubbles.
- One dark sage/green and one terracotta.
- A heart formed naturally by the intersection of the two shapes.
- Balanced proportions and simple rounded outlines.
- Small expressive accent strokes above the symbol.
- Refine the linework to feel like one continuous hand-drawn doodle.
- The heart must NOT be a separate decorative symbol.

The original Balanced artwork is the visual source of truth.

Do not replace it with infinity loops, standalone hearts, compass symbols or alternative logo concepts.

**Production status:** Concept approved. Exact final vector geometry and continuous-line refinement require visual approval before production.

Required assets:
- Primary horizontal logo
- Stacked logo
- Symbol-only logo
- iOS and Android app icons
- Splash-screen logo
- Monochrome versions
- SVG master artwork

Do not recreate the approved logo from a written description alone if the reference artwork is available.

## 3. Colour System

| Token | Hex | Purpose |
|---|---|---|
| Terracotta | #D66B57 | Brand accent |
| Sage | #86A58F | Supporting colour |
| Cream | #F8F5EF | Main background |
| Blush | #F6D9D1 | Warm content surfaces |
| Lilac | #E6DDF6 | Delight and learning |
| Charcoal | #292624 | Primary text |
| Forest | #293E35 | Dark brand surfaces |

Rules:
- Cream is the default background.
- Charcoal is the default text colour.
- Terracotta provides visual emphasis.
- Sage, blush and lilac support different content categories.
- Use colour purposefully, not randomly.
- Ensure accessible contrast for text and controls.
- Validate interactive colour combinations before release.

## 4. Typography

### Approved direction

Friendly, contemporary sans-serif typography.

**Headings:** Plus Jakarta Sans is the preferred direction.

**Body:** Nunito Sans is the preferred companion font.

These font families are the implementation baseline, with final weights and device rendering to be validated.

Avoid Fredoka and Baloo 2 as primary heading fonts; they were considered too childish.

| Style | Size | Line height |
|---|---|---|
| Display | 36 | 42 |
| H1 | 28 | 34 |
| H2 | 22 | 28 |
| H3 | 18 | 24 |
| Body | 16 | 24 |
| Small | 14 | 20 |
| Caption | 12 | 16 |

Guidelines:
- Clear, prominent headlines.
- Sentence case rather than excessive capitals.
- Strong hierarchy and readable spacing.
- Support system text scaling.
- Avoid decorative scripts and serif headings.

## 5. Illustration System

Approved style: **Characterful hand-drawn outlines.**

Characteristics:
- Slightly imperfect, organic strokes.
- Rounded line endings.
- Approximately 2–3px strokes at a 100px reference size.
- Charcoal outlines with selective brand-colour fills.
- Quirky, expressive, but grown-up.
- Everyday subjects: coffee, adventures, maps, plants, conversations and shared experiences.
- Prefer SVG assets for scalability.

Use illustrations for:
- Onboarding
- Empty states
- Learning content
- Activity discovery
- Achievements and celebrations

Avoid:
- Childish cartoon characters
- Generic stock illustrations
- Excessive hearts
- Decorative clutter
- Replacing functional labels with drawings

Functional navigation icons should use a consistent icon library.

## 6. Layout and Components

Spacing scale: 4 / 8 / 12 / 16 / 24 / 32.

Cards:
- Corner radius: 16–20px.
- Clear title and purpose.
- Comfortable internal spacing.
- Subtle elevation only when useful.
- Tappable cards must look interactive.

Buttons:
- Height: 48–52px.
- Clear action labels.
- Rounded corners.
- Distinct primary, secondary and disabled states.
- Visible pressed and loading states.

Touch targets:
- Minimum 44×44pt on iOS.
- Follow Android accessibility sizing guidance.

Forms:
- Persistent labels.
- Clear validation messages.
- Appropriate keyboard types.
- Visible focus and error states.

All screens must support loading, empty, error and success states where relevant.

## 7. Navigation

Four primary bottom tabs:

1. Home
2. Discover
3. Our Lists
4. Us

Rules:
- Every tab has an icon and visible label.
- Active states must be obvious.
- Essential functionality must not be hidden behind unclear icons.
- Navigation must work on iOS, Android and Expo Web where supported.

## 8. Home Screen

Approved layout: **Hybrid dashboard + discovery.**

The home screen combines practical relationship organisation with engaging content.

Recommended hierarchy:
1. Friendly greeting and couple context.
2. Next upcoming plan or a clear invitation to make one.
3. Quick actions.
4. Daily conversation prompt or learning activity.
5. Shared progress or relationship milestone.
6. Suggested experiences.

Home screen principles:
- Useful within five seconds.
- Clear primary action.
- Prominent, readable headings.
- No overwhelming wall of cards.
- Show meaningful content before decorative content.
- Provide useful empty states for newly connected couples.

## 9. Screen Specifications

### Onboarding
- Introduce the product's value clearly.
- Use warm outline illustrations.
- One obvious primary action per step.
- Minimal text.
- Working forward and back navigation.

### Partner Connection
- Explain the connection process.
- Show a clear invite or join flow.
- Handle pending, connected and error states.
- Do not imply that a connection exists before confirmation.

### Home
- Hybrid dashboard and discovery layout.
- Working quick actions and navigation.
- Useful empty states.
- Responsive layouts.

### Discover
- Browse date ideas and activities.
- Clear categories and filters.
- Attractive, purposeful imagery.
- Obvious activity selection.

### Activity Details
- Activity description.
- Useful practical information.
- Clear save or plan action.
- Visible action feedback.

### Our Lists
- Shared wishlists, tasks and plans.
- Add, edit and complete actions.
- Clear list categories.
- Empty and populated states.

### Memories
- Browse saved experiences.
- Add memory flow.
- Optional photos and dates.
- Clear chronological organisation.

### Us
- Couple information.
- Relationship milestones and progress.
- Settings and preferences.
- Connection status and account controls.

## 10. Gamification

Gamification should feel encouraging rather than competitive.

Use:
- Gentle milestones
- Shared achievements
- Progress indicators
- Small celebrations
- Optional streaks where appropriate

Avoid:
- Guilt-driven messaging
- Punishment for inactivity
- Overly childish badges
- Manipulative engagement patterns

## 11. Accessibility

Requirements:
- Accessible colour contrast.
- Dynamic text scaling.
- Screen-reader labels.
- Appropriate touch-target sizes.
- Reduced-motion support.
- Clear error messages.
- Do not rely on colour alone to communicate status.
- Check layouts on different phone sizes.

## 12. Engineering Implementation

Framework: React Native with Expo.

James should:
1. Create centralised design tokens.
2. Configure fonts and fallback behaviour.
3. Build reusable typography, button, card and input components.
4. Implement navigation.
5. Build working onboarding and Home prototypes.
6. Add approved illustrations and brand assets.
7. Validate on iOS, Android and Expo Web.
8. Capture screenshots for Daisy's review.

Do not add Supabase, authentication or real partner pairing as part of the initial visual-foundation task.

Prototype interactions must work, even when using local mock data.

## 13. Acceptance Criteria

- Screens follow the approved visual direction.
- No dead buttons or misleading interactive elements.
- Navigation works.
- Typography and spacing are consistent.
- Colours use shared tokens.
- Components have appropriate states.
- Illustrations follow the approved style.
- Screens support relevant empty and error states.
- Layouts are usable on mobile devices.
- Accessibility checks are completed.
- Daisy reviews screenshots before visual sign-off.

## 14. Design Governance

**Daisy:** Owns design direction, specifications and visual review.

**James:** Owns engineering implementation, component quality and technical validation.

**Product Owner:** Approves material changes to the design direction and product experience.

Locked decisions must not be silently replaced.

### Locked
- Warm, sophisticated and subtly quirky personality
- Balanced logo concept
- Heart formed by overlapping speech bubbles
- Continuous-doodle refinement direction
- Characterful outline illustrations
- Warm brand palette
- Hybrid Home screen
- Four-tab navigation
- React Native / Expo

### Pending final production validation
- Exact logo vector artwork
- Final font weights
- Accessibility-adjusted colour tokens
- Production illustration assets
- Device-specific rendering

## 15. Immediate Next Task

**TW-DESIGN-001 — Implement the Third Wheel Visual Foundation**

Owner: James
Reviewer: Daisy

Deliver:
- Design token definitions
- Font configuration
- Reusable UI components
- Functional onboarding prototype
- Functional hybrid Home prototype
- Screenshots from supported devices

The goal is a visually faithful, interactive prototype that can be reviewed before expanding the feature set.

**Third Wheel Design System v2.0 — End of specification.**
