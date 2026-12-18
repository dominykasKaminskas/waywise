# TripTempo: Functional Requirements

## 1. Purpose

This document defines the functional requirements for TripTempo v0.1.

Requirements are identified using stable IDs.

Priority definitions:

- P0: Required for initial validation
- P1: Important before broader user testing
- P2: Future enhancement

## 2. Trip Management

### REQ-001: Create Trip

Priority: P0

The user must be able to create a trip.

Required fields:
- Trip name

Optional fields:
- Description

Acceptance criteria:
- A trip receives a unique ID.
- The trip appears in the trip list.
- The trip can contain multiple days.
- The trip is saved locally.

### REQ-002: Edit Trip

Priority: P0

The user can rename an existing trip.

Acceptance criteria:
- Changes persist after page reload.
- Existing days and activities remain unchanged.

### REQ-003: Delete Trip

Priority: P0

The user can delete a trip.

Acceptance criteria:
- Deletion requires confirmation.
- The interface clearly identifies the trip being deleted.
- Other trips remain unaffected.

## 3. Day Management

### REQ-004: Add Day

Priority: P0

The user can add multiple days to a trip.

Required fields:
- Date
- Available start time
- Available end time

Acceptance criteria:
- Each day belongs to one trip.
- Days can be selected independently.
- Each day contains its own activities.
- Days are displayed chronologically.

### REQ-005: Edit Day

Priority: P0

The user can modify:
- Date
- Start time
- End time
- Comfort level
- Optional starting location

Acceptance criteria:
- Changes persist locally.
- Existing activities remain associated with the day.
- Recalculation uses the updated settings.

### REQ-006: Delete Day

Priority: P0

The user can delete a day.

Acceptance criteria:
- Deletion requires confirmation.
- Only the selected day is removed.
- Other days remain unchanged.

## 4. Activity Management

### REQ-007: Add Activity

Priority: P0

The user can add an activity to a selected day.

Required fields:
- Name
- Activity type
- Estimated duration

Optional fields:
- Queue allowance
- Location
- Opening hours
- Reservation time
- Notes

Acceptance criteria:
- The activity receives a unique ID.
- The activity is added to the selected day.
- The activity can be edited later.
- The activity is included in calculations.

### REQ-008: Activity Types

Priority: P0

Supported types:

1. Attraction
2. Flexible
3. Reservation
4. Transport
5. Break

Activity type determines which additional fields
and validation rules are relevant.

Type does not replace scheduling constraints.

An attraction may also have a fixed reservation.

### REQ-009: Edit Activity

Priority: P0

The user can modify activity information.

Acceptance criteria:
- Changes persist locally.
- The calculator uses updated values.
- Existing activity identity is preserved.

### REQ-010: Remove Activity

Priority: P0

The user can remove an activity.

Acceptance criteria:
- The activity disappears from the active day.
- The action can be undone.
- Other activities remain unchanged.

### REQ-011: Reorder Activities

Priority: P0

The user can change activity order.

Acceptance criteria:
- The selected order is preserved.
- The calculator uses that order.
- Travel estimates are checked against the new order.
- Invalid travel estimates are not silently reused.

## 5. Travel Estimates

### REQ-012: Manual Travel Time

Priority: P0

The user can specify travel time to an activity.

Each estimate must identify:
- Origin activity or starting location
- Destination activity
- Duration

Acceptance criteria:
- Travel time is included in calculations.
- The estimate is associated with the correct origin.
- Reordering invalidates affected estimates.
- Missing estimates are clearly indicated.

### REQ-013: Optional Starting Location

Priority: P0

A day may have a starting location.

Acceptance criteria:
- Starting location is optional.
- The first activity can have travel time from that location.
- If no starting location exists, initial travel may be omitted.
- The calculator explains this assumption.

## 6. Reality Calculator

### REQ-014: Calculate Day

Priority: P0

The user can calculate a selected day.

The calculation must consider:
- Activity order
- Activity duration
- Queue allowance
- Travel allowance
- Opening hours
- Fixed reservations
- Comfort buffer
- Available time window

Acceptance criteria:
- Calculation does not mutate saved activities.
- Calculation returns a chronological timeline.
- Calculation returns total estimated duration.
- Calculation returns remaining time or overrun.
- Calculation returns warnings and conflicts.

### REQ-015: Opening Hours

Priority: P0

An activity may define an opening and closing time.

Acceptance criteria:
- Activities cannot be considered feasible outside opening hours.
- Early arrival may produce waiting time.
- Visits extending beyond closing are flagged.
- Missing opening hours are identified as unverified.
- Missing hours do not prevent brainstorming.

### REQ-016: Fixed Reservations

Priority: P0

An activity may have a fixed reservation time.

Acceptance criteria:
- Reservation time is not silently modified.
- Early arrival may produce waiting time.
- Late arrival produces a conflict.
- Protected arrival allowance is considered when provided.
- Conflicts are explained clearly.

### REQ-017: Comfort Buffer

Priority: P0

The user can choose:

- Packed: 10%
- Balanced: 20%
- Relaxed: 30%

Acceptance criteria:
- The selected level affects the calculation.
- Buffer time is shown separately.
- Known travel and queue time are not double-counted.
- The calculation method is consistent and documented.

### REQ-018: Overbooking Detection

Priority: P0

The calculator must detect when a day exceeds
its available time window.

Acceptance criteria:
- Overrun is displayed in minutes or hours.
- The result explains where time is spent.
- Other scheduling conflicts are displayed separately.

### REQ-019: Remaining Time

Priority: P0

The calculator must identify unused time.

Acceptance criteria:
- Remaining time is displayed.
- Free time is not automatically treated as a problem.
- The user may keep the free time.

### REQ-020: Timeline

Priority: P0

The calculator must produce a chronological itinerary.

The timeline should distinguish:
- Travel
- Queues
- Waiting
- Activities
- Buffers

Acceptance criteria:
- Every block has a start and end time.
- Blocks appear chronologically.
- The final estimated completion time is displayed.
- Conflicts are clearly visible.

## 7. Adjustments

### REQ-021: Recalculate

Priority: P0

The user can change activities or settings and recalculate.

Acceptance criteria:
- Updated results reflect current inputs.
- Previous calculation results do not overwrite input data.
- No activity is removed automatically.

### REQ-022: Undo

Priority: P1

The user can reverse recent editing actions.

Minimum supported actions:
- Remove activity
- Edit duration
- Reorder activities

Acceptance criteria:
- Undo restores the previous valid state.
- Undo does not affect unrelated trips.

## 8. Persistence

### REQ-023: Local Storage

Priority: P0

Trips are stored using browser localStorage.

Acceptance criteria:
- Data survives page reload.
- Data survives normal browser restart.
- Invalid stored data does not crash the application.
- Storage failures are handled visibly.

### REQ-024: JSON Export

Priority: P1

The user can export saved trips as JSON.

Acceptance criteria:
- Export contains complete trip information.
- Export includes a schema version.
- Export does not contain executable code.
- Export can be imported again.

### REQ-025: JSON Import

Priority: P1

The user can import previously exported trips.

Acceptance criteria:
- Input structure is validated.
- Unsupported schema versions are rejected clearly.
- Invalid files do not overwrite existing data.
- Duplicate IDs are handled safely.
- Existing trips are preserved unless the user explicitly replaces them.

## 9. Interface Requirements

### REQ-026: Responsive Layout

Priority: P0

The application must work on:
- Desktop browsers
- iPhone Safari
- iPad Safari
- Android browsers

### REQ-027: Simple Navigation

Priority: P0

Primary navigation:

Trips → Days → Activity Board → Reality Check

### REQ-028: Clear Feedback

Priority: P0

The application must distinguish:
- Valid calculations
- Overbooked schedules
- Hard conflicts
- Missing information
- Estimates and assumptions

## 10. Non-Functional Requirements

### NFR-001: Deterministic Results

Identical inputs must produce identical results.

### NFR-002: Testability

Scheduling logic must be testable without React.

### NFR-003: Data Integrity

Calculations must not modify source itineraries.

### NFR-004: Security

- No custom authentication in v0.1.
- No secrets in frontend code.
- Imported data must be validated.
- User-provided text must not be interpreted as HTML.
- Dependencies should be maintained.

### NFR-005: Accessibility

- Keyboard-accessible controls
- Visible focus indicators
- Readable text
- Adequate contrast
- Touch-friendly buttons
- Clear form labels

### NFR-006: Transparency

The application must identify estimates and assumptions.

It must not claim that an itinerary is guaranteed to succeed.

## 11. Excluded Requirements

Not included in v0.1:

- Authentication
- Cloud synchronization
- AI
- Automatic route optimization
- Live maps
- Push notifications
- Background GPS
- Hotel booking
- Flight booking
- Multi-day scheduling optimization