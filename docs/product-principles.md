# ProjectSohbet Product Principles

This document describes the product principles that guide ProjectSohbet.

These principles focus on user experience, product quality and engineering direction. Internal implementation details and confidential operational decisions are intentionally excluded.

## 1. Fast Entry

Users should be able to enter the platform and begin participating with minimal friction.

ProjectSohbet prioritizes:

- Simple guest entry
- Clear nickname selection
- Immediate access to relevant community spaces
- Minimal unnecessary form fields
- Fast recovery from interrupted sessions
- Clear feedback when a nickname or room is unavailable

The system should not force users through unnecessary steps before they can begin chatting.

## 2. Chat First

The primary purpose of the product is real-time conversation.

The interface should keep the active conversation at the center of the experience.

Supporting features such as:

- Room switching
- User discovery
- Social relationships
- Private messages
- Notifications
- Profile actions

should remain accessible without removing the user from the active chat context whenever possible.

## 3. Simple but Not Empty

ProjectSohbet aims for a clean interface without becoming visually unfinished or overly minimal.

The product should feel:

- Modern
- Structured
- Comfortable
- Responsive
- Easy to understand
- Visually balanced

Each screen should provide enough visual hierarchy and context to help users understand where they are and what they can do next.

## 4. Clear User States

Users should always understand their current state.

Examples include:

- Connected as Guest or Member
- Joined to a room
- Not currently joined to any room
- Restricted from a Member-only room
- Waiting for an operation to complete
- Offline or reconnecting
- Unable to perform an action

Technical backend terminology should not appear in user-facing messages.

Error, empty, loading and restricted states should be written in clear product language.

## 5. Real-Time Confidence

Real-time behavior should feel stable and predictable.

The product should clearly reflect:

- Current room
- Online participants
- Participant counts
- Room changes
- New messages
- Connection state
- Presence updates

Real-time updates should not cause unnecessary visual jumping, duplicated data or confusing transitions.

## 6. Identity With Progressive Commitment

ProjectSohbet supports users who want to enter quickly as Guests and users who want a persistent Member identity.

Guest identity should provide low-friction access.

Member identity should provide:

- Protected nickname ownership
- Persistent account access
- Expanded profile capabilities
- Stable social relationships
- Additional room and platform permissions

Users should be able to move from Guest to Member without losing their active context unnecessarily.

## 7. Privacy by Default

Users should not receive access to information that predates or exceeds their allowed context.

Product behavior should respect:

- Room membership boundaries
- Message visibility rules
- Account ownership
- Social privacy settings
- Role-based directory access
- Session and device boundaries
- Restricted room policies

Privacy should be enforced by backend rules, not only by frontend presentation.

## 8. Role-Aware Experiences

Guest, Member, Moderator, Administrator and Owner experiences should not be identical.

Each user should see only the actions relevant to their role.

The interface should avoid:

- Disabled actions with no explanation
- Duplicate navigation
- Administrative controls shown to regular users
- Technical authorization messages
- Features that appear available but cannot be completed

Role-aware behavior should remain consistent across both frontend and backend.

## 9. Accessible Interaction

The product should remain usable through keyboard, mouse and touch interaction.

ProjectSohbet prioritizes:

- Keyboard-friendly forms
- Clear focus states
- Accessible labels
- Predictable Enter and Shift+Enter behavior
- Readable contrast
- Touch-friendly controls
- Responsive layouts
- Clear modal and overlay behavior

Accessibility should be considered during feature development rather than added only at the end.

## 10. Consistent Navigation

The same function should not be duplicated across multiple areas without a clear reason.

Navigation should remain:

- Predictable
- Contextual
- Easy to learn
- Visually consistent
- Free from unnecessary repetition

Primary navigation, room navigation and right-panel navigation should each have a clear responsibility.

## 11. Responsive by Design

Desktop and mobile experiences should be designed together.

The interface should adapt through:

- Flexible layouts
- Responsive panels
- Mobile bottom sheets
- Touch-friendly spacing
- Controlled overflow
- Readable typography
- Stable composer behavior

Mobile should not feel like a reduced or broken version of the desktop product.

## 12. Safe Failure

When an operation fails, the user should not lose context or input unnecessarily.

Examples:

- Failed messages should preserve their text
- Failed room actions should explain the outcome
- Interrupted sessions should recover safely
- Loading failures should provide retry options
- Invalid actions should not leave partial state
- Reconnection should not duplicate messages or memberships

Failures should be observable for the system while remaining understandable to the user.

## 13. Quality Before Expansion

New features should not be added at the cost of unstable core behavior.

The product should prioritize:

- Reliable identity flows
- Stable room membership
- Correct message visibility
- Predictable presence
- Secure authorization
- Responsive layouts
- Automated tests
- Controlled database migrations

Core chat behavior should be dependable before the product expands into additional social, media and monetization features.

## 14. Modern, Not Imitative

ProjectSohbet may learn from established social chat platforms, but it should not copy them directly.

The goal is to combine:

- Familiar interaction patterns
- Faster navigation
- Cleaner visual hierarchy
- More modern responsive behavior
- Stronger privacy and identity rules
- Better technical maintainability

The product should feel recognizable enough to learn quickly while maintaining its own visual and functional identity.

## 15. Continuous Improvement

ProjectSohbet is developed iteratively.

Product decisions are refined through:

- Real browser testing
- Responsive testing
- Automated verification
- User-focused review
- Security review
- Performance analysis
- Controlled sprint acceptance

Features are considered complete only when both their technical behavior and user experience are accepted.
