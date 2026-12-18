# Waywise: GitHub Copilot Instructions

## Project Overview

Waywise is a mobile-first travel itinerary planning application.

Its primary feature is the Reality Calculator, which transforms
a list of activities into a realistic daily itinerary.

The calculator considers:

- Activity durations
- Travel allowances
- Queue allowances
- Opening hours
- Fixed reservations
- Comfort buffers
- Available daily time

The current goal is to validate the core concept with real users.

This is an experimental prototype, not a production-ready product.

## Project Documentation

Before making architectural decisions or implementing substantial
features, consult the relevant documentation:

- docs/PRODUCT.md
- docs/REQUIREMENTS.md
- docs/DATA_MODEL.md
- docs/ARCHITECTURE.md
- docs/DECISIONS.md
- docs/BACKLOG.md

Treat these documents as the source of truth for project scope.

If documentation conflicts with existing code or the user's
latest instructions, identify the conflict before proceeding.

Do not silently introduce new requirements.

## Technology Stack

The intended stack is:

- React
- TypeScript
- Vite
- CSS
- Vitest
- Browser localStorage
- GitHub
- Static hosting

Do not introduce additional frameworks or dependencies
without explaining why they are necessary.

Prefer existing project dependencies and conventions.

## Development Philosophy

Prioritize:

1. Correctness
2. Simplicity
3. Readability
4. Testability
5. Maintainability
6. User experience

Avoid premature optimization and unnecessary abstractions.

Implement the smallest complete solution that satisfies
the current requirement.

Do not implement unrelated features.

## Working With the Developer

The developer is learning the technologies used in this project.

When implementing changes:

- Explain important design decisions.
- Keep code concise and understandable.
- Prefer established language and framework conventions.
- Avoid overly clever implementations.
- Explain unfamiliar concepts when relevant.
- Identify assumptions.
- Highlight important trade-offs.
- Do not silently rewrite unrelated code.

For substantial changes, briefly explain the intended approach
before implementation.

Prefer incremental changes that can be tested independently.

## TypeScript

- Use strict TypeScript.
- Avoid `any` unless explicitly justified.
- Define clear types for domain entities.
- Validate untrusted runtime data.
- Prefer pure functions for business logic.
- Avoid unnecessary type assertions.
- Use descriptive names.
- Keep functions focused.

## React

- Use functional components.
- Prefer simple component composition.
- Keep business logic outside UI components.
- Avoid unnecessary global state.
- Do not introduce state-management libraries prematurely.
- Use accessible native HTML controls where practical.
- Keep components focused and readable.

## Scheduling Engine

The Reality Calculator is the most important part of Waywise.

It must be:

- Deterministic
- Testable
- Independent of React
- Independent of browser storage
- Independent of external APIs
- Non-mutating

The calculator receives a DayPlan and returns a ScheduleResult.

It must never silently modify the user's activities.

### Scheduling Rules

- Calculate each day independently.
- Respect user-defined activity order.
- Include activity durations.
- Include queue allowances.
- Include valid travel estimates.
- Apply comfort buffers.
- Respect opening hours when provided.
- Preserve fixed reservation times.
- Detect scheduling conflicts.
- Calculate remaining time and overruns.
- Return a chronological timeline.

Never silently fabricate missing travel times,
opening hours, or reservation information.

Missing information should produce appropriate warnings.

## Time Handling

For initial same-day calculations:

- Use integer minutes from midnight.
- Validate time inputs.
- Avoid unnecessary Date object manipulation.
- Do not assume support for overnight scheduling.
- Keep time conversion logic centralized.

## Activity Types

Supported activity types:

- Attraction
- Flexible
- Reservation
- Transport
- Break

Activity type and scheduling constraints are independent.

For example, an attraction may also have a fixed reservation.

## Travel Estimates

Travel time belongs to a specific origin-destination pair.

Do not assume a travel estimate remains valid after
activities are reordered.

If an estimate becomes invalid:

- Flag it.
- Request a replacement.
- Or recalculate when routing becomes available.

Never silently reuse an estimate for a different route.

## Data Persistence

Version 0.1 uses browser localStorage.

- Keep storage logic separate from UI components.
- Validate data loaded from storage.
- Handle corrupted data gracefully.
- Avoid silently deleting existing data.
- Include schema versioning for exported data.

JSON import/export should preserve complete trip information.

## Security

- Never expose secrets or private API keys.
- Never store passwords in localStorage.
- Validate imported JSON.
- Validate user input.
- Avoid unsafe HTML injection.
- Do not implement custom authentication.
- Do not introduce backend infrastructure without approval.

## Testing

Use Vitest for scheduling and validation logic.

Add tests for:

- Empty itineraries
- Exact time fits
- Overbooked days
- Remaining time
- Opening-hour restrictions
- Fixed reservation conflicts
- Missing travel estimates
- Comfort buffers
- Activity reordering
- Input immutability

When modifying scheduling logic, update relevant tests.

Do not claim tests pass unless they have actually been executed.

## User Experience

Waywise is primarily designed for mobile browsers.

The interface should be:

- Simple
- Responsive
- Touch-friendly
- Accessible
- Easy to understand
- Transparent about calculations

Avoid overwhelming users with unnecessary fields.

Distinguish between:

- Confirmed information
- Estimated information
- Missing information

The application must not claim that an itinerary
is guaranteed to succeed.

## Scope Control

The following features are excluded from v0.1:

- Authentication
- Cloud synchronization
- AI itinerary generation
- Automatic activity optimization
- Live GPS tracking
- Push notifications
- Hotel and flight booking
- Social features
- Professional tour management

Do not implement excluded features unless explicitly requested.

New ideas should be documented in the backlog.

## Definition of Done

A task is complete when:

1. The requested behavior is implemented.
2. Existing functionality remains intact.
3. Relevant tests are added or updated.
4. Tests pass, if they can be executed.
5. The application builds successfully, if build tools are available.
6. Important assumptions and limitations are documented.
7. No unrelated features have been introduced.

If verification cannot be performed, clearly state what remains unverified.