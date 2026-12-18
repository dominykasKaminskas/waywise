# TripTempo: Development Backlog

## Project Goal

Deliver a testable Reality Calculator that helps users create
realistic daily itineraries within multi-day trips.

## Milestone 0: Project Foundation

- [ ] Initialize React + TypeScript + Vite
- [ ] Initialize Git repository
- [ ] Connect GitHub repository
- [ ] Add project documentation
- [ ] Configure Vitest
- [ ] Confirm development server works
- [ ] Confirm production build succeeds

Definition of done:

The application runs locally and builds successfully.

## Milestone 1: Data Model

- [ ] Define Trip
- [ ] Define DayPlan
- [ ] Define Activity
- [ ] Define ActivityType
- [ ] Define TravelEstimate
- [ ] Define ScheduleResult
- [ ] Implement time conversion utilities
- [ ] Implement input validation

Definition of done:

The application has a consistent, tested data model.

## Milestone 2: Calculator Proof

- [ ] Create sample day
- [ ] Create sample activities
- [ ] Calculate activity durations
- [ ] Add travel allowances
- [ ] Add queue allowances
- [ ] Calculate comfort buffers
- [ ] Generate chronological schedule blocks
- [ ] Detect day overruns
- [ ] Calculate remaining time
- [ ] Display calculation results

Definition of done:

A sample itinerary produces a correct and understandable timeline.

## Milestone 3: Constraints

- [ ] Implement opening-hour validation
- [ ] Implement waiting for opening
- [ ] Detect closing-time conflicts
- [ ] Implement fixed reservations
- [ ] Detect late arrival
- [ ] Apply protected arrival buffers
- [ ] Validate travel estimate origins
- [ ] Handle missing information

Definition of done:

The calculator identifies hard scheduling conflicts
without silently changing reservations.

## Milestone 4: Activity Board

- [ ] Create activity form
- [ ] Select activity type
- [ ] Add activity
- [ ] Edit activity
- [ ] Remove activity
- [ ] Reorder activities
- [ ] Edit duration
- [ ] Edit queue allowance
- [ ] Edit travel estimate
- [ ] Edit opening hours
- [ ] Edit reservation
- [ ] Recalculate after changes

Definition of done:

Users can create and modify a realistic daily activity list.

## Milestone 5: Trip Management

- [ ] Create trip
- [ ] Rename trip
- [ ] Delete trip
- [ ] Add day
- [ ] Edit day
- [ ] Delete day
- [ ] Switch between days
- [ ] Configure comfort level
- [ ] Configure daily time window
- [ ] Add optional starting location

Definition of done:

Users can manage multi-day trips.

## Milestone 6: Persistence

- [ ] Save trips to localStorage
- [ ] Load trips from localStorage
- [ ] Handle invalid stored data
- [ ] Implement JSON export
- [ ] Implement JSON import
- [ ] Validate imported files
- [ ] Handle duplicate IDs
- [ ] Implement basic undo

Definition of done:

Trips survive reloads and can be backed up and restored.

## Milestone 7: User Experience

- [ ] Mobile-first layout
- [ ] Desktop layout
- [ ] Clear navigation
- [ ] Visual activity board
- [ ] Chronological timeline
- [ ] Time breakdown
- [ ] Conflict warnings
- [ ] Remaining-time display
- [ ] Overbooking display
- [ ] Clear empty states
- [ ] Accessible form controls

Definition of done:

The application is usable on both desktop and mobile.

## Milestone 8: Testing

### Unit Tests

- [ ] Empty day
- [ ] Single activity
- [ ] Multiple activities
- [ ] Exact time fit
- [ ] Overbooked day
- [ ] Remaining time
- [ ] Opening-hour wait
- [ ] Closing-time conflict
- [ ] Fixed reservation
- [ ] Late arrival
- [ ] Missing travel estimate
- [ ] Activity reordering
- [ ] Comfort buffer calculations
- [ ] Input immutability

### Integration Tests

- [ ] Create and save trip
- [ ] Add multiple days
- [ ] Edit activity
- [ ] Remove activity
- [ ] Reload saved data
- [ ] Export and import trip

Definition of done:

Critical calculations and persistence workflows pass tests.

## Milestone 9: Initial Validation

- [ ] Deploy application
- [ ] Test desktop browser
- [ ] Test iPhone Safari
- [ ] Test using a real itinerary
- [ ] Observe first-time user interaction
- [ ] Record usability problems
- [ ] Record calculation problems
- [ ] Evaluate whether the calculator provides value

Definition of done:

At least one real user completes the core workflow
and provides actionable feedback.

---

# Future Backlog

These features are intentionally excluded from v0.1.

## Planning Improvements

- [ ] Automatic activity ordering
- [ ] Move activities between days
- [ ] Suggested adjustments
- [ ] Protected free time
- [ ] Protected travel time improvements
- [ ] Activity templates
- [ ] Trip duplication
- [ ] Version history

## External Data

- [ ] Place search
- [ ] OpenStreetMap integration
- [ ] Routing API integration
- [ ] Automatic walking estimates
- [ ] Attraction opening-hour lookup
- [ ] Nearby alternatives

## During-Trip Features

- [ ] Change Plans workflow
- [ ] Running late
- [ ] Skip activity
- [ ] Finished early
- [ ] Stay longer
- [ ] Attraction unavailable
- [ ] Remaining-day recalculation
- [ ] Departure reminders

## Personalization

- [ ] Actual activity duration tracking
- [ ] Optional post-activity feedback
- [ ] Personalized duration estimates
- [ ] Preferred travel pace

## Infrastructure

- [ ] Authentication
- [ ] Cloud synchronization
- [ ] Server-side storage
- [ ] Full offline PWA support
- [ ] Native iOS application

## Additional Concepts

- [ ] Travel journal
- [ ] Interactive travel map
- [ ] Guide's knowledge library
- [ ] Virtual destination scouting
- [ ] Professional tour planning
- [ ] Coach-specific routing

---

# Backlog Rules

1. Only one task should be actively implemented at a time.
2. New ideas go into the Future Backlog.
3. Every completed feature should be tested.
4. Avoid adding dependencies without a clear need.
5. Prefer small, working increments.
6. Keep the initial prototype focused on validation.