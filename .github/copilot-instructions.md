# GitHub Copilot Instructions — Golf Scoring Application

## 1. Project Overview

Build a modern, mobile-first golf event management and scoring application.

The application replaces an existing PHP, HTML, JavaScript, and MySQL application with a modern architecture built around:

- React
- TypeScript
- Firebase Authentication
- Google Cloud Firestore
- Firebase Cloud Functions
- Progressive Web App (PWA)
- pnpm monorepo

The application must support golfers entering scores during multi-day golf events, administrators managing events and courses, and real-time leaderboards.

The application must work on phones, tablets, and desktop browsers. Phones are the primary target.

The application should be designed for reliability on golf courses where cellular connectivity may be limited or unavailable.

### Primary architectural principles

1. Use TypeScript throughout the monorepo.
2. Use Firestore as the primary application database.
3. Use Firebase Authentication for individual user accounts.
4. Use Firestore real-time listeners for live application updates.
5. Use Firebase Cloud Functions for privileged business operations.
6. Design the scoring system around offline-first behavior.
7. Maintain strict authorization between golfers and their assigned tee-time groups.
8. Preserve an audit history of score changes.
9. Keep the application modular, maintainable, and testable.
10. Do not introduce unnecessary infrastructure or services.

---

## 2. Technology Stack

Use the following technology stack unless a documented technical reason requires a change.

### Frontend

- React
- TypeScript
- Vite
- React Router
- Firebase JavaScript SDK
- Firestore
- Firebase Authentication
- Responsive CSS or a component library
- PWA support using a maintained Vite PWA integration

The frontend must be mobile-first.

Use reusable components and separate presentation components from business logic.

### Backend

- Firebase Cloud Functions
- Node.js
- TypeScript
- Firebase Admin SDK
- Firestore transactions and batched writes

Use Cloud Functions for operations that require trusted server-side execution.

Examples include:

- Creating and managing events.
- Assigning golfers to groups.
- Processing score submissions.
- Detecting score conflicts.
- Resolving score conflicts.
- Finalizing rounds.
- Reopening finalized rounds.
- Calculating official leaderboard results.
- Managing administrative operations.

Never trust the frontend to enforce permissions or calculate authoritative results.

### Database

Google Cloud Firestore is the primary database.

Use Firestore collections and documents rather than attempting to recreate the existing MySQL relational schema directly.

Design the database around application access patterns.

### Authentication

Use Firebase Authentication.

Every golfer and administrator must have an individual authenticated account.

Associate Firebase Authentication UIDs with golfer records.

Do not use the previous system of selecting a golfer from a list and entering a shared PIN.

### Monorepo

Use pnpm workspaces.

Use Turborepo for coordinating builds, tests, and development tasks where appropriate.

Use shared TypeScript configurations and shared application types.

---

## 3. Monorepo Structure

Organize the repository as follows:

    golf-scoring/
    ├── apps/
    │   ├── web/
    │   │   ├── src/
    │   │   │   ├── app/
    │   │   │   ├── components/
    │   │   │   ├── features/
    │   │   │   │   ├── auth/
    │   │   │   │   ├── golfers/
    │   │   │   │   ├── courses/
    │   │   │   │   ├── events/
    │   │   │   │   ├── tee-times/
    │   │   │   │   ├── scoring/
    │   │   │   │   ├── leaderboard/
    │   │   │   │   └── administration/
    │   │   │   ├── hooks/
    │   │   │   ├── layouts/
    │   │   │   ├── services/
    │   │   │   ├── routes/
    │   │   │   ├── styles/
    │   │   │   └── main.tsx
    │   │   ├── public/
    │   │   ├── package.json
    │   │   └── vite.config.ts
    │   │
    │   └── functions/
    │       ├── src/
    │       │   ├── auth/
    │       │   ├── golfers/
    │       │   ├── courses/
    │       │   ├── events/
    │       │   ├── tee-times/
    │       │   ├── scoring/
    │       │   ├── leaderboard/
    │       │   ├── administration/
    │       │   ├── shared/
    │       │   └── index.ts
    │       └── package.json
    │
    ├── packages/
    │   ├── shared-types/
    │   ├── shared-validation/
    │   ├── shared-constants/
    │   └── shared-utils/
    │
    ├── firebase/
    │   ├── firestore.rules
    │   ├── firestore.indexes.json
    │   └── storage.rules
    │
    ├── .github/
    │   └── copilot-instructions.md
    │
    ├── firebase.json
    ├── pnpm-workspace.yaml
    ├── package.json
    ├── turbo.json
    ├── tsconfig.json
    ├── .gitignore
    └── README.md

Adjust the structure as the application grows, but preserve clear separation between frontend, backend, and shared packages.

### Package responsibilities

**apps/web**

Contains the React application, routing, user interface, Firebase client configuration, and frontend feature modules.

**apps/functions**

Contains Cloud Functions and all trusted server-side business logic.

**packages/shared-types**

Contains TypeScript interfaces and types shared between the frontend and backend.

**packages/shared-validation**

Contains reusable validation schemas and validation utilities.

**packages/shared-constants**

Contains shared constants, enums, and configuration values.

**packages/shared-utils**

Contains pure utility functions that do not depend on Firebase or browser-specific APIs.

Do not import frontend code into backend code.

Do not import backend implementation details into the frontend.

Avoid circular package dependencies.

---

## 4. Application User Roles

The application supports two primary roles.

### Administrator

Administrators can:

- Create, edit, and deactivate golfers.
- Manage golfer accounts.
- Create and edit courses.
- Manage course holes and tee information.
- Create and manage events.
- Assign courses to event days.
- Create tee times.
- Create and manage golfer groups.
- Assign golfers to tee-time groups.
- Monitor scores as they are entered.
- View live leaderboards.
- Finalize rounds.
- Reopen finalized rounds when authorized.
- Correct scores.
- Resolve score conflicts.
- Generate reports and exports.
- View historical event information available in the new system.

### Golfer

Authenticated golfers can:

- View events in which they participate.
- View their assigned event days.
- View their tee-time assignments.
- View their assigned group.
- View course and hole information.
- View their own scores.
- View scores for other golfers in their group.
- Enter scores for every golfer in their assigned group.
- Correct scores before round finalization.
- Review scores before submitting a round.
- View event leaderboards.
- Continue scoring when offline.

Any golfer assigned to a tee-time group can enter scores for all golfers in that group.

There is no designated scorekeeper.

A golfer must never be allowed to enter or modify scores for golfers outside their assigned group unless they have an administrator role.

---

## 5. Authentication and Authorization

Use Firebase Authentication for user identity.

Every authenticated user has a corresponding application user profile.

The application must distinguish between:

- Authentication identity.
- Golfer profile.
- Application role.
- Event participation.
- Daily tee-time assignment.

A golfer profile should reference the Firebase UID associated with the account.

Do not assume that a golfer's document ID and Firebase UID are interchangeable.

Use an explicit mapping.

### Authorization requirements

All authorization must be enforced by the backend and Firestore Security Rules.

The frontend may hide unavailable features, but hiding a button is not authorization.

Examples:

- Only administrators can create events.
- Only administrators can create courses.
- Only administrators can assign golfers to groups.
- Only administrators can finalize rounds.
- Golfers can only submit scores for their assigned groups.
- Golfers can only view event information they are authorized to access.
- Only administrators can reopen finalized rounds.
- Only authorized administrators can resolve score conflicts.

Use Firebase custom claims for application roles where appropriate.

Do not rely exclusively on custom claims for resource-level authorization.

Verify group membership against current Firestore data when processing score submissions.

---

## 6. Core Application Concepts

The application is organized around events.

An event can span multiple days.

Each event day has its own course, tee times, and golfer groups.

A golfer may participate in multiple events.

A golfer may participate in some event days without necessarily participating in every day.

The database must support this flexibility.

### Event

An event represents a complete golf competition or outing.

Example:

- Event name
- Start date
- End date
- Description
- Status
- Participating golfers
- Event scoring format
- Handicap configuration
- Event days

An event can have the following statuses:

- Draft
- Active
- Completed
- Cancelled

The application must enforce the business rule that only one event can be Active at a time.

Do not design the database in a way that prevents multiple historical or future events from existing.

Enforce the one-active-event rule through trusted backend operations and transactions.

### Event Day

An event day represents one day of an event.

Each event day:

- Belongs to an event.
- Has a date.
- References one course.
- Contains tee times.
- Contains golfer group assignments.
- Contains one or more rounds as appropriate.

Each day may use a different course.

### Tee Time

A tee time belongs to an event day.

It contains:

- Scheduled start time.
- Group assignments.
- Assigned golfers.
- Relevant course and tee information.

### Group

A group represents golfers playing together at a particular tee time.

The group is the authorization boundary for golfer score entry.

Any authenticated golfer assigned to the group can enter scores for all golfers in that group.

A golfer's membership in one group must not grant access to another group's scoring operations.

### Round

A round represents a golfer's scoring record for an event day.

A round should reference:

- Event.
- Event day.
- Golfer.
- Course.
- Tee box, when applicable.
- Tee-time group.
- Handicap snapshot, when applicable.
- Round status.
- Hole scores.

A round is not necessarily the same thing as an event.

An event can contain multiple rounds across multiple days.

---

## 7. Course Management

Administrators create and maintain courses manually.

Do not integrate with an external course database initially.

A course should support:

- Course name.
- Location.
- Description.
- Number of holes.
- Hole details.
- Par.
- Yardage.
- Handicap ranking.
- Tee box definitions, if enabled.

Support 9-hole and 18-hole courses.

The data model should not assume that every course contains exactly 18 holes.

### Tee boxes

The final tee-box requirement is still to be confirmed.

Design the course data model so multiple tee boxes can be supported without requiring a database redesign.

Do not assume that all golfers use the same tee box.

The eventual event configuration should determine which tee boxes are available and which golfers are assigned to them.

### Course holes

Each hole should contain:

- Hole number.
- Par.
- Yardage by tee box, when applicable.
- Handicap ranking.

Hole numbers must be unique within a course configuration.

Validate that par and yardage values are reasonable.

Do not hard-code course information into frontend components.

---

## 8. Golfer Management

Administrators manage golfer profiles.

A golfer profile should contain:

- First name.
- Last name.
- Display name.
- Email address, where applicable.
- Firebase Authentication UID.
- Active/inactive status.
- Default handicap.
- Created timestamp.
- Updated timestamp.

Avoid storing redundant information unless there is a clear reason.

A golfer can exist before receiving an authenticated account.

The system must support linking a golfer profile to an authenticated Firebase user.

Administrators must be able to deactivate golfers without deleting historical scoring records.

### Handicap management

Handicaps are manually entered.

There is no initial GHIN or USGA integration.

Each golfer has a default handicap.

Administrators can override a golfer's handicap for a specific event.

When an event's handicap configuration is established, store a snapshot of the handicap used for that event.

Changes to a golfer's default handicap must not change historical event results.

The exact handicap calculation method remains a configuration decision.

Do not assume that a handicap is always subtracted directly from total strokes.

Keep handicap calculation logic separate from the user interface.

---

## 9. Scoring Formats

Initially support two leaderboard formats:

1. Total strokes.
2. Score relative to par.

Do not implement Stableford or team scoring unless specifically requested later.

### Gross scores

Always retain the golfer's actual hole-by-hole gross scores.

Gross scores are the authoritative recorded scores.

### Net scores

Handicap scoring is optional per event.

When enabled, calculate net scores using the event's handicap configuration and the golfer's event handicap snapshot.

When disabled, use gross scores.

Keep the gross score and calculated net score conceptually separate.

Do not overwrite gross scores with adjusted scores.

### Score relative to par

Calculate relative-to-par results using the course's hole par values.

For example:

- Par 4, score 3 = -1.
- Par 4, score 4 = Even.
- Par 4, score 5 = +1.

The leaderboard must clearly identify whether it is displaying gross or net scoring.

### Leaderboard calculations

Keep leaderboard calculation logic in a reusable service.

Do not duplicate scoring calculations across multiple React components.

Leaderboard calculations must be testable independently of Firebase.

The backend must be able to calculate authoritative results.

---

## 10. Hole-by-Hole Scoring

Golfers enter scores one hole at a time.

The scoring interface must be designed primarily for phones.

Prioritize:

- Large touch-friendly controls.
- Minimal navigation.
- Clear hole numbers.
- Visible par and yardage.
- Easy golfer selection within the group.
- Clear score entry.
- Fast movement between holes.
- Visible synchronization status.

The scoring interface must allow a golfer to enter scores for every golfer in their assigned group.

A golfer should be able to move between holes without losing previously entered scores.

Scores should save automatically.

Do not require golfers to complete all 18 holes before saving.

### Score states

Support clear status indicators such as:

- Not entered.
- Saved locally.
- Synchronizing.
- Synchronized.
- Conflict detected.
- Submitted.
- Finalized.

The user interface must make it clear when a score has not yet reached the server.

---

## 11. Offline-First Scoring

The application must support offline viewing and scoring.

Use Firestore's supported offline persistence capabilities.

The PWA must be able to load relevant event data before golfers begin playing.

Cache the information needed for the golfer's assigned event day.

This includes:

- Event details.
- Event day.
- Course details.
- Hole information.
- Tee times.
- Group membership.
- Golfer information.
- Existing scores.
- Relevant leaderboard information where practical.

When offline:

- Allow golfers to view previously loaded information.
- Allow golfers to enter scores.
- Allow golfers to edit eligible scores.
- Store pending changes locally.
- Clearly indicate that changes have not synchronized.
- Synchronize pending submissions when connectivity returns.

Do not assume that Firestore's default last-write-wins behavior is sufficient for scoring.

### Important: Score submission architecture

Because multiple golfers in the same group can score for everyone, simultaneous offline edits are possible.

Do not directly overwrite the authoritative score document from the client.

Use an append-only score submission model.

Each score submission must be a separate immutable record.

A submission should include:

- Event ID.
- Event day ID.
- Round ID.
- Golfer whose score is being recorded.
- Hole number.
- Submitted score.
- Authenticated user UID who entered the score.
- Submission ID.
- Expected score revision.
- Client submission timestamp.
- Server processing timestamp.
- Submission status.

The client creates a new score submission rather than replacing the existing authoritative score.

A Cloud Function processes each submission.

Processing must use Firestore transactions so simultaneous submissions cannot silently overwrite one another.

If a submission references an outdated score revision:

- Compare the proposed score to the current authoritative score.
- If it is identical, handle it as an idempotent update where appropriate.
- If it differs, preserve both submissions and flag a conflict.
- Do not silently discard either version.

Use immutable submission records to preserve the complete history of changes.

Do not depend on Cloud Function trigger delivery order.

Use transactions, revisions, and idempotent processing to handle retries and concurrent updates safely.

### Conflict resolution

If two golfers submit different scores for the same golfer and hole while offline:

1. Preserve both submissions.
2. Identify the current authoritative score.
3. Flag the score as having a conflict.
4. Make the conflict visible to authorized administrators.
5. Allow an administrator to review the competing values.
6. Require an explicit resolution.
7. Record the resolution and the administrator responsible.
8. Update the authoritative score through a trusted backend operation.

Do not delete the original submissions.

Maintain an audit trail even after a conflict has been resolved.

---

## 12. Round Submission and Finalization

Score saving, round submission, and round finalization are separate operations.

### Automatic saving

Every hole score should be saved automatically.

If offline, the submission remains pending locally until connectivity returns.

### Round review

After completing the round, a golfer can review all 18 holes.

The review screen should show:

- Hole number.
- Par.
- Score.
- Relative-to-par result.
- Total score.
- Missing scores.
- Synchronization status.

Allow the golfer to correct scores before submitting.

### Round submission

The golfer can submit the round for review.

Submission does not automatically finalize the round.

The application should indicate that the round has been submitted.

### Round finalization

Only administrators can finalize a round.

Once finalized:

- Normal golfer score edits are prohibited.
- The round becomes locked.
- Official results can be calculated.
- The finalization timestamp and administrator UID are recorded.

An administrator can reopen a finalized round through an explicit authorized operation.

Reopening must be audited.

All subsequent corrections must preserve the prior score history.

Never allow a normal client-side update to bypass finalization rules.

---

## 13. Real-Time Application Updates

Use Firestore real-time listeners.

Do not introduce a separate WebSocket server.

Relevant changes should appear automatically without requiring users to refresh the page.

Examples:

- A golfer enters a score; other authorized golfers see the update.
- An administrator sees score changes in the admin dashboard.
- Leaderboards update when scores change.
- A golfer sees updates to their group assignment.
- Event and course changes appear where relevant.

Subscribe only to data the current user is authorized to access.

Do not create one global listener that downloads every event and every golfer's scoring data.

Use appropriately scoped listeners.

Clean up listeners when components unmount or when users navigate away.

Avoid duplicate subscriptions.

Provide loading and error states for all real-time data views.

---

## 14. Leaderboard

The application must provide a live leaderboard.

Support:

- Total strokes.
- Relative to par.
- Gross scoring.
- Net scoring when handicaps are enabled.

The leaderboard should include:

- Position.
- Golfer name.
- Current total.
- Relative-to-par result.
- Completed holes.
- Round status.

The leaderboard must support incomplete rounds.

Do not treat an incomplete round as if it were a completed 18-hole round.

Define consistent sorting and tie handling.

Display ties clearly.

Use the same scoring calculation service throughout the application.

For large events, consider materialized leaderboard summaries or backend-maintained aggregates rather than downloading every individual hole score for every leaderboard refresh.

Do not add aggregation infrastructure prematurely. Start with a correct, testable design and optimize based on actual data volume.

---

## 15. Firestore Data Model

Design Firestore around document access patterns.

Use stable IDs.

Avoid large unbounded arrays in documents.

Do not store an entire event, all golfers, and all scores in one Firestore document.

Use subcollections or top-level collections where they provide better query patterns and security boundaries.

The following is the initial logical model. Refine collection placement based on actual access patterns, but preserve the relationships and authorization requirements.

### users

Authenticated application users.

Example:

    users/{uid}

Fields:

- uid
- email
- displayName
- role
- golferId
- active
- createdAt
- updatedAt

### golfers

Golfer profiles.

    golfers/{golferId}

Fields:

- firstName
- lastName
- displayName
- email
- authUid
- defaultHandicap
- active
- createdAt
- updatedAt

### courses

    courses/{courseId}

Fields:

- name
- location
- description
- numberOfHoles
- active
- createdAt
- updatedAt

Course holes and tee boxes should be represented in a way that supports efficient course loading.

For example:

    courses/{courseId}/holes/{holeId}

    courses/{courseId}/teeBoxes/{teeBoxId}

### events

    events/{eventId}

Fields:

- name
- description
- startDate
- endDate
- status
- scoringFormat
- handicapEnabled
- createdAt
- updatedAt
- createdBy

### Event participants

    events/{eventId}/participants/{golferId}

Fields:

- golferId
- handicapSnapshot
- participationStatus
- createdAt

Do not assume every event participant plays every event day.

### Event days

    events/{eventId}/days/{dayId}

Fields:

- date
- courseId
- status
- createdAt
- updatedAt

### Tee times

    events/{eventId}/days/{dayId}/teeTimes/{teeTimeId}

Fields:

- startTime
- groupIds
- status
- createdAt
- updatedAt

### Groups

    events/{eventId}/days/{dayId}/groups/{groupId}

Fields:

- teeTimeId
- golferIds
- createdAt
- updatedAt

Group membership must be maintained consistently.

Avoid duplicating group membership in multiple places unless there is a clear reason and consistency is enforced by trusted backend operations.

### Rounds

    events/{eventId}/days/{dayId}/rounds/{roundId}

Fields:

- golferId
- groupId
- teeTimeId
- courseId
- teeBoxId
- handicapSnapshot
- status
- grossTotal
- netTotal
- relativeToPar
- submittedAt
- finalizedAt
- finalizedBy
- createdAt
- updatedAt

A round represents one golfer's score for a specific event day.

### Authoritative hole scores

    events/{eventId}/days/{dayId}/rounds/{roundId}/holeScores/{holeId}

Fields:

- holeNumber
- par
- grossScore
- netScore
- relativeToPar
- revision
- status
- lastSubmissionId
- updatedAt

The authoritative score is updated only through trusted backend processing.

### Score submissions

Use an append-only collection for score submissions.

A possible structure:

    events/{eventId}/days/{dayId}/scoreSubmissions/{submissionId}

Fields:

- roundId
- golferId
- holeNumber
- proposedScore
- submittedByUid
- expectedRevision
- clientSubmittedAt
- serverReceivedAt
- status
- processedAt

Submission records must not be overwritten or deleted by clients.

### Score conflicts

    events/{eventId}/days/{dayId}/scoreConflicts/{conflictId}

Fields:

- roundId
- golferId
- holeNumber
- existingScore
- proposedScore
- existingRevision
- submissionIds
- status
- resolvedBy
- resolvedAt
- resolution
- createdAt

Only authorized backend operations may resolve conflicts.

### Audit history

Maintain an audit history for important operations.

Audit records should identify:

- Action.
- Entity type.
- Entity ID.
- Authenticated user UID.
- Previous value, when applicable.
- New value, when applicable.
- Timestamp.
- Related event, day, round, or score.

The audit history must be append-only from the application's perspective.

At minimum, audit:

- Score changes.
- Conflict resolution.
- Round submission.
- Round finalization.
- Round reopening.
- Administrative corrections.
- Event status changes.
- Group membership changes.

Do not rely exclusively on a current score document to reconstruct the history of a round.

---

## 16. Firestore Security Rules

Security is a core requirement.

Create explicit Firestore Security Rules.

Default to denying access.

Never use permissive rules such as:

    allow read, write: if true;

Do not assume that authenticated users are administrators.

Rules must enforce:

- Authenticated access.
- Active user status.
- Administrator permissions.
- Golfer group membership.
- Event participation.
- Appropriate read permissions.
- Appropriate write permissions.
- Restrictions on finalized rounds.
- Immutable score submissions.
- Restricted audit access.

Clients should not be able to modify authoritative scores directly.

Clients should only create valid score submissions.

Only trusted backend functions should update authoritative score documents and resolve conflicts.

Test Security Rules using the Firebase Emulator Suite.

Include tests for both authorized and unauthorized users.

---

## 17. Cloud Functions Design

Keep Cloud Functions small and focused.

Separate business logic from trigger definitions.

Use reusable service modules.

Use callable functions or authenticated API-style functions where an explicit request-response operation is needed.

Use Firestore triggers for asynchronous processing where appropriate.

Potential operations include:

- createGolfer
- updateGolfer
- deactivateGolfer
- createCourse
- updateCourse
- createEvent
- updateEvent
- activateEvent
- completeEvent
- addEventParticipant
- removeEventParticipant
- createEventDay
- assignCourseToEventDay
- createTeeTime
- assignGolferToGroup
- removeGolferFromGroup
- processScoreSubmission
- resolveScoreConflict
- submitRound
- finalizeRound
- reopenRound
- calculateLeaderboard

Do not expose administrative operations directly through unrestricted client writes.

Validate all inputs.

Verify the caller's identity and permissions.

Use Firestore transactions for operations that require atomic changes.

Make operations idempotent where retries are possible.

Do not assume that Cloud Function triggers execute exactly once or in a predictable order.

---

## 18. Frontend Architecture

Organize the React application by feature.

Each feature should contain its own related components, hooks, services, and types where appropriate.

Avoid building one enormous component for an entire application screen.

Avoid putting Firestore queries directly inside presentation components.

Use dedicated service and repository modules for data access.

Use custom hooks for reusable application behavior.

Examples:

- useCurrentUser
- useCurrentEvent
- useEventDays
- useGolfer
- useGroup
- useRound
- useHoleScores
- useLeaderboard
- useScoreSyncStatus

Use a consistent approach to loading, errors, empty states, and subscriptions.

### Routing

Provide distinct application areas for:

- Authentication.
- Golfer dashboard.
- Event details.
- Daily event information.
- Tee-time and group details.
- Scoring.
- Round review.
- Leaderboard.
- Golfer administration.
- Course administration.
- Event administration.
- Tee-time administration.
- Reports.

Protect routes based on authentication and application role.

Do not rely on routing restrictions as the only security mechanism.

### UI requirements

The golfer experience must be optimized for phones.

The administrator experience must work well on tablets and desktops.

Use accessible controls.

Use clear confirmation for destructive or irreversible actions.

Do not use alerts as the primary user interface.

Provide appropriate loading indicators and feedback.

---

## 19. PWA Requirements

The application must be installable as a Progressive Web App.

Provide:

- Web app manifest.
- Application icons.
- Appropriate theme colors.
- Service worker.
- HTTPS deployment.
- Offline application shell.
- Firestore offline persistence.
- Clear connection status.

The PWA must distinguish between:

- Application assets available offline.
- Cached Firestore data.
- Pending local score submissions.
- Server-confirmed score submissions.

Do not imply that a score is synchronized simply because it has been saved locally.

Test offline behavior on supported mobile browsers.

Document browser limitations, particularly around persistence, multiple tabs, and background synchronization.

Do not promise that the browser can synchronize while completely closed. The application must recover and synchronize when reopened and connectivity returns.

---

## 20. Data Validation and Type Safety

Use shared TypeScript types.

Use runtime validation for data received from clients and external sources.

Consider Zod or an equivalent validation library.

Never assume Firestore documents contain valid data just because TypeScript interfaces describe their expected structure.

Validate:

- IDs.
- Dates.
- Scores.
- Hole numbers.
- Par values.
- Handicap values.
- Event status transitions.
- Group membership.
- User permissions.

Use explicit enums or string unions for status values.

Avoid using arbitrary strings for important application states.

Use server-generated timestamps for authoritative audit information.

Treat client timestamps as informational only.

---

## 21. Testing Strategy

Testing is required.

### Frontend tests

Test:

- Authentication flows.
- Role-based navigation.
- Golfer scoring interface.
- Hole navigation.
- Round review.
- Leaderboard presentation.
- Offline status indicators.

### Backend tests

Test:

- Event creation.
- Event activation.
- Event participation.
- Group assignments.
- Score submission processing.
- Concurrent score submissions.
- Conflict detection.
- Conflict resolution.
- Round submission.
- Round finalization.
- Round reopening.
- Leaderboard calculations.

### Security tests

Test that:

- An unauthenticated user cannot access protected data.
- A golfer cannot score for another group.
- A golfer cannot finalize a round.
- A golfer cannot edit a finalized round.
- An administrator can perform authorized administrative operations.
- A client cannot modify authoritative scores.
- A client cannot modify audit records.
- A score submission cannot be changed or deleted after creation.

### Offline tests

Test:

- Loading an event before going offline.
- Entering scores offline.
- Reopening the application.
- Restoring connectivity.
- Synchronizing pending submissions.
- Two golfers submitting different scores for the same hole.
- Conflict resolution after synchronization.

Use the Firebase Emulator Suite for local development and automated tests.

---

## 22. Development and Configuration

Use separate Firebase projects or environments for:

- Development.
- Staging.
- Production.

Do not hard-code Firebase configuration or credentials into source code.

Use environment variables for environment-specific configuration.

Never commit service account keys or private credentials.

The frontend must use only the Firebase client configuration intended for that environment.

The Firebase Admin SDK must only be used in trusted backend code.

Provide clear local development instructions.

The local development environment should support:

- Running the React application.
- Running Firebase emulators.
- Running Cloud Functions locally.
- Running automated tests.
- Building all packages.

Include appropriate scripts in the root package.json.

---

## 23. Existing MySQL Application

The existing application uses:

- PHP.
- HTML.
- JavaScript.
- MySQL hosted on AWS RDS.

The new application will not use MySQL as its operational database.

Retain the existing MySQL database as a historical archive.

Do not implement ongoing synchronization between MySQL and Firestore.

Do not migrate historical data initially.

Start the new Firestore application with fresh golfer, course, and event data.

Design the new data model so historical results can potentially be imported or exposed through a future read-only historical feature.

Do not introduce dependencies on the old PHP application into the new architecture.

Do not delete or modify the existing MySQL archive.

---

## 24. Reports and Exports

Administrators must eventually be able to generate:

- Event results.
- Golfer results.
- Daily round results.
- Leaderboards.
- Historical event reports.
- Score summaries.
- Exportable data.

Support CSV export initially.

Keep report generation separate from the core scoring workflow.

Ensure reports distinguish gross and net results when handicaps are enabled.

Only expose reports to authorized users.

---

## 25. Coding Standards

Follow these conventions throughout the repository.

- Use TypeScript strict mode.
- Avoid `any`.
- Prefer explicit types.
- Use descriptive names.
- Keep functions focused.
- Keep components reasonably small.
- Avoid duplicated business logic.
- Separate UI logic from data access.
- Separate business rules from Firebase implementation.
- Use asynchronous operations correctly.
- Handle errors explicitly.
- Avoid swallowing exceptions.
- Avoid unnecessary abstractions.
- Avoid premature optimization.
- Add comments when explaining non-obvious decisions.
- Do not add comments that simply restate the code.
- Do not introduce dependencies without a clear reason.

Use consistent formatting and linting across the monorepo.

Use shared TypeScript configuration where possible.

---

## 26. Important Business Rules

These rules must remain consistent throughout the application.

1. Only one event can be Active at a time.
2. Multiple future and historical events can exist.
3. Events can span multiple days.
4. Each event day has one assigned course.
5. Each event day can have multiple tee times.
6. Each tee time can have multiple groups if the application configuration requires it.
7. Each group contains assigned golfers.
8. Golfers can participate in multiple events.
9. Golfers do not have to participate on every event day.
10. Any authenticated golfer assigned to a group can enter scores for every golfer in that group.
11. Golfers cannot enter scores for other groups.
12. Scores save automatically.
13. Offline scoring is supported.
14. Conflicting offline score submissions must be preserved and flagged.
15. Conflicts require explicit resolution.
16. Golfers can review and submit their rounds.
17. Submitting a round does not finalize it.
18. Only administrators can finalize rounds.
19. Finalized rounds cannot be edited through normal golfer workflows.
20. Administrators can explicitly reopen rounds.
21. Gross hole scores must always be preserved.
22. Handicap scoring is optional per event.
23. Handicaps are manually managed.
24. Golfer default handicaps can be overridden per event.
25. Event handicap snapshots preserve historical calculations.
26. Initially support total-stroke and relative-to-par leaderboards.
27. Courses are created and maintained manually.
28. Historical MySQL data remains archived outside the new application.

---

## 27. Unresolved Requirements

Do not invent decisions for the following items.

Keep the architecture flexible and ask for clarification when implementation depends on them.

- Whether multiple tee boxes will be enabled in the first release.
- How event handicap values are applied to individual holes.
- Whether the application uses gross, net, or both leaderboard views when handicaps are enabled.
- The exact authentication provider configuration and account invitation workflow.
- Whether a golfer can belong to multiple groups on the same event day.
- Whether a round always consists of 18 holes or can consist of 9 holes.
- Whether administrators can enter scores for golfers directly through the same scoring workflow.
- Whether event registration and invitations require email notifications.
- Specific hosting and production deployment configuration.
- Detailed report and export formats.

When a decision affects the database model, security rules, or scoring calculations, document the assumption before implementing it.

Do not silently choose a business rule.

---

## 28. Copilot Development Workflow

Do not attempt to generate the entire application in one step.

Build the application incrementally.

Before implementing a major feature:

1. Review the existing repository structure.
2. Review the relevant shared types.
3. Identify the affected Firestore collections.
4. Identify the required security rules.
5. Identify the required Cloud Functions.
6. Identify the frontend components and services.
7. Identify the required tests.
8. Explain the proposed implementation.
9. Implement the feature in manageable steps.
10. Run relevant tests and builds.
11. Update documentation.

### Recommended implementation phases

**Phase 1 — Repository foundation**

- Create pnpm monorepo.
- Configure Turborepo.
- Configure TypeScript.
- Create React/Vite application.
- Create Firebase Functions application.
- Configure Firebase project environments.
- Configure Firebase Emulator Suite.
- Establish linting and formatting.
- Create shared packages.

**Phase 2 — Authentication and authorization**

- Firebase Authentication.
- User profiles.
- Golfer profiles.
- Administrator roles.
- Protected routes.
- Firestore Security Rules.
- Authentication tests.

**Phase 3 — Courses and golfer administration**

- Golfer CRUD.
- Account linking.
- Handicap management.
- Course CRUD.
- Hole management.
- Tee-box support when confirmed.

**Phase 4 — Events and scheduling**

- Event CRUD.
- Event lifecycle.
- One-active-event enforcement.
- Event participants.
- Event days.
- Course assignment.
- Tee times.
- Groups.
- Golfer assignments.

**Phase 5 — Scoring**

- Round creation.
- Hole-by-hole score entry.
- Automatic saving.
- Score submissions.
- Authoritative score processing.
- Revision tracking.
- Audit history.
- Conflict detection.
- Conflict resolution.

**Phase 6 — Offline and synchronization**

- PWA installation.
- Firestore offline persistence.
- Cached event information.
- Pending submission indicators.
- Reconnection handling.
- Conflict testing.

**Phase 7 — Leaderboards**

- Total strokes.
- Relative to par.
- Gross scoring.
- Optional net scoring.
- Real-time updates.
- Tie handling.

**Phase 8 — Round administration**

- Round review.
- Round submission.
- Administrative monitoring.
- Finalization.
- Reopening.
- Administrative corrections.

**Phase 9 — Reports and production readiness**

- CSV exports.
- Administrative reports.
- Security review.
- Performance testing.
- Production deployment.
- Monitoring and logging.
- Backup and recovery planning.

---

## 29. Instructions for Future Copilot Sessions

When asked to implement a feature:

- Follow these instructions as the source of truth for application architecture and business rules.
- Inspect the existing code before making changes.
- Reuse existing abstractions when appropriate.
- Do not create duplicate services or types.
- Do not bypass Firestore Security Rules.
- Do not implement trusted business operations exclusively in the frontend.
- Do not directly overwrite authoritative scores from client code.
- Preserve immutable score submissions and audit history.
- Do not introduce MySQL as a new operational dependency.
- Do not add unnecessary third-party services.
- Keep the code understandable for future developers.

When requirements are unclear, ask a focused question before making an architectural decision.

When implementing a feature, provide a short explanation of:

1. What is being implemented.
2. Which packages or files are affected.
3. Any Firestore schema changes.
4. Any security-rule changes.
5. Any Cloud Function changes.
6. How the implementation is tested.

The goal is a maintainable, reliable golf scoring platform, not simply a conversion of the old PHP application into React.