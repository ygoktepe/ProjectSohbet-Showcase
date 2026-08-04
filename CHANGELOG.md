# ProjectSohbet Changelog

This changelog presents selected product milestones from the private development repository.

Technical implementation details, source code, infrastructure secrets and security-sensitive information are intentionally excluded.

## August 2026

### Sprint 13 — Room and Guest Experience

- Completed the guest nickname lifecycle with sequential alias handling
- Added protected Member nickname behavior
- Improved guest return and session continuity rules
- Added backend-enforced room message visibility boundaries
- Prevented newly joined users from seeing messages sent before their membership began
- Added automatic entry into the configured default room
- Improved room switching, joining and departure flows
- Added Enter-to-send and Shift+Enter multi-line behavior
- Introduced a 200-character message limit across frontend and backend
- Improved real-time room presence synchronization
- Refined participant, social, notification and profile panels
- Improved desktop and mobile typography density
- Added device and gender icons to participant rows
- Removed redundant participant action menus
- Improved responsive behavior for desktop and Pixel 7 layouts
- Expanded backend integration and frontend component coverage

### Guest Identity Experience

- Introduced a streamlined guest entry flow based on nickname selection
- Added gender profile selection for guest users
- Improved nickname availability and alias handling
- Added guest-to-member account upgrade without requiring an email address
- Preserved nickname, session and room membership during account upgrade
- Improved validation and user-facing error states

### Room Discovery and Entry

- Added automatic entry into the configured default community room
- Introduced a compact room switcher without leaving the active chat screen
- Added support for public and member-only rooms
- Improved room membership, joining and departure flows
- Added a clear empty state for users who are not connected to a room
- Improved desktop and mobile room selection experiences

### Real-Time Presence

- Added real-time room participant information
- Improved participant counters and room context updates
- Added room-aware user panels
- Improved presence synchronization during room changes
- Added stable empty states for social and participant panels

### Social and User Panels

- Introduced icon-based panel navigation
- Added room participants, social, private messages, notifications and profile panels
- Added Friends, Following and Everyone social views
- Added Notifications, Calls and Requests sections
- Simplified guest profile actions
- Improved long nickname handling and responsive panel layouts

### Messaging Experience

- Added Enter-to-send behavior
- Added Shift+Enter support for multi-line messages
- Introduced a 200-character message limit
- Added matching frontend and backend message validation
- Improved message composer states and counters
- Preserved user input when message delivery fails

### Interface and Accessibility

- Added responsive desktop and mobile layouts
- Improved modal and overlay interactions
- Added keyboard-accessible controls
- Added clearer loading, empty, error and restricted-access states
- Improved visual consistency across forms, panels and room navigation

### Infrastructure and Quality

- Added Docker-based local infrastructure
- Expanded backend integration tests
- Expanded Angular component and authentication tests
- Added automated linting, formatting and build validation
- Improved migration and database policy controls
- Continued security and dependency baseline validation

## Development Status

ProjectSohbet is actively under development.

Current priorities include:

- Modernizing the core chat interface
- Improving message presentation and grouping
- Refining guest nickname lifecycle rules
- Strengthening message history privacy
- Improving dark theme design
- Expanding moderation and operational tools
- Preparing additional responsive interface previews
