# Waywise: Product Definition

## 1. Product Vision

Waywise helps travelers create realistic itineraries that account for
the time and uncertainty involved in traveling.

The application should help users enjoy their trips without unnecessary
rushing, missed reservations, or unrealistic expectations.

## 2. Problem Statement

Travelers often underestimate how long their planned activities will take.

Commonly overlooked factors include:

- Traveling between attractions
- Waiting in queues
- Attraction opening hours
- Fixed reservation times
- Unexpected delays
- Rest breaks
- Time needed to navigate unfamiliar places

Consequently, an itinerary that appears reasonable may be impossible
or uncomfortable to follow.

Existing planning habits often involve switching between maps,
travel websites, spreadsheets, notes, and AI assistants.

Waywise aims to make time-related constraints easier to understand.

## 3. Target Users

### Primary User

An experienced traveler who:

- Enjoys researching destinations
- Creates detailed itineraries
- Sometimes plans too many activities
- Values comfortable travel
- Dislikes rushing
- Wants to avoid missing reservations
- Frequently uses an iPhone
- Prefers straightforward interfaces

### Secondary Users

- Independent travelers
- Couples planning holidays
- Groups of friends
- Travelers with fixed reservations
- Tour guides planning daily schedules

## 4. Core Value Proposition

Waywise transforms an activity wishlist into a realistic daily timeline.

It answers:

1. Can these activities fit into one day?
2. How much time will they realistically require?
3. Will opening hours or reservations cause conflicts?
4. How much time should be reserved for travel and uncertainty?
5. What can be adjusted to make the day more comfortable?

## 5. Product Philosophy

### Realistic Over Optimistic

The calculator should not assume perfect conditions.

### Comfortable Over Maximum

Visiting more attractions is not always better.

### Transparent Over Magical

Users should understand where calculated time comes from.

### Flexible Over Restrictive

Users should be able to experiment with different plans.

### Simple Over Feature-Rich

The initial interface should focus on one primary workflow.

### User Control

The application must not silently modify fixed reservations
or remove activities.

## 6. Initial User Journey

### Step 1: Create Trip

The user creates a trip.

Example:

Italy Vacation

April 10–15

### Step 2: Add Days

The user creates individual daily plans.

Example:

- April 10: Arrival
- April 11: Historical Rome
- April 12: Vatican City
- April 13: Florence
- April 14: Free day
- April 15: Departure

Each day is calculated independently.

### Step 3: Add Activities

The user adds activities to a selected day.

Example:

- Colosseum
- Roman Forum
- Pantheon
- Lunch
- Trevi Fountain

Activities remain in the order selected by the user.

### Step 4: Configure Day

The user specifies:

- Available start time
- Available end time
- Comfort level
- Activity durations
- Travel estimates
- Queue allowances
- Relevant restrictions

### Step 5: Reality Check

The user presses Calculate.

The application produces:

- Proposed timeline
- Total activity time
- Total travel time
- Total queue time
- Waiting time
- Comfort buffer
- Remaining time or overrun
- Constraint warnings

### Step 6: Adjust

The user changes activities or settings.

The application recalculates.

### Step 7: Save

The trip is stored locally.

The user may export it as JSON.

## 7. Supported Trip Structure

A trip contains multiple days.

Each day has its own:
- Activities
- Available time window
- Comfort setting
- Calculation result

There is no automatic optimization across days in v0.1.

## 8. Comfort Levels

Initial planning heuristics:

| Level | Buffer |
|-------|--------|
| Packed | 10% |
| Balanced | 20% |
| Relaxed | 30% |

These percentages are configurable assumptions.

They are not scientifically validated travel-time estimates.

Buffers should be calculated separately from known queue,
travel, and waiting times.

## 9. Success Criteria

The prototype is successful if test users can:

1. Create a multi-day trip.
2. Add activities without assistance.
3. Calculate a daily itinerary.
4. Understand the resulting timeline.
5. Identify why a day is overbooked.
6. Adjust the plan.
7. Save and reopen the trip.
8. Explain whether the calculator improves their planning process.

Additional evidence of value:

- Users choose to plan a real trip.
- Users return to modify an itinerary.
- Users find previously overlooked time constraints.
- Users prefer the calculated timeline to their existing method.

Positive comments about visual design alone do not validate the concept.

## 10. Non-Goals

Version 0.1 will not attempt to:

- Replace ChatGPT
- Replace Booking.com
- Replace Skyscanner
- Book travel services
- Automatically discover attractions
- Predict live queues
- Monitor live traffic
- Track user location
- Send notifications
- Optimize entire multi-day routes
- Manage professional tour groups

## 11. Future Product Hypotheses

These ideas require validation before implementation.

### Adaptive Itineraries

Allow users to indicate:

- Running late
- Skipping an activity
- Finishing early
- Staying longer
- Attraction unavailable

The application could recalculate the remaining day.

### Automatic Routing

Use geographic coordinates and routing APIs to estimate
travel time between activities.

### Protected Travel Time

Calculate safe departure deadlines for fixed reservations.

### Nearby Alternatives

Suggest activities that fit into newly available time.

### Personal Knowledge Library

Store and search travel notes and documents.

### Native iOS Application

If the concept proves useful, consider rebuilding the
interface using SwiftUI.

## 12. Scope Rule

A new feature should not enter v0.1 unless it is necessary
to validate the Reality Calculator.

All other ideas belong in the backlog.