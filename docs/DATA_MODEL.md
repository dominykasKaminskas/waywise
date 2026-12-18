# TripTempo: Data Model

## 1. Purpose

This document describes the conceptual data model for TripTempo v0.1.

The implementation will use TypeScript.

The model should remain independent of React components.

## 2. Core Entities

The application contains:

1. Trip
2. DayPlan
3. Activity
4. TravelEstimate
5. ScheduleResult

## 3. Trip

Represents a complete trip containing multiple days.

```typescript
interface Trip {
  id: string;
  name: string;
  description?: string;
  days: DayPlan[];
  createdAt: string;
  updatedAt: string;
}
```

Rules:
- IDs must be unique.
- A trip may contain multiple days.
- Trip deletion removes its associated days.
- Dates are stored independently from calculation results.

## 4. DayPlan

Represents one independently calculated day.

```typescript
type ComfortLevel = "packed" | "balanced" | "relaxed";

interface DayPlan {
  id: string;
  date: string;

  startTime: string;
  endTime: string;

  comfortLevel: ComfortLevel;

  startingLocation?: Location;

  activities: Activity[];
  travelEstimates: TravelEstimate[];
}
```

Rules:
- Dates use YYYY-MM-DD format.
- Times use HH:mm format.
- Times represent local wall-clock times.
- The initial version supports same-day time windows.
- Each day is calculated independently.
- Activity array order represents the user's selected order.

## 5. Location

Represents an optional geographic location.

```typescript
interface Location {
  name?: string;
  address?: string;
  latitude?: number;
  longitude?: number;
}
```

Rules:
- Coordinates are optional.
- The initial version does not require map integration.
- Coordinates must be validated when provided.
- Latitude must be between -90 and 90.
- Longitude must be between -180 and 180.

## 6. Activity

Represents something the user intends to do.

```typescript
type ActivityType =
  | "attraction"
  | "flexible"
  | "reservation"
  | "transport"
  | "break";

interface Activity {
  id: string;
  name: string;
  type: ActivityType;

  durationMinutes: number;
  queueMinutes: number;

  location?: Location;

  openingHours?: {
    opens: string;
    closes: string;
  };

  reservation?: {
    time: string;
    arrivalBufferMinutes: number;
  };

  notes?: string;
}
```

Rules:
- Name cannot be empty.
- Duration must be non-negative.
- Queue allowance must be non-negative.
- Reservation is optional.
- Opening hours are optional.
- Activity type and constraints are independent.
- Activities do not store calculated start/end times.

## 7. TravelEstimate

Represents travel to a destination activity.

```typescript
type TravelMode = "walking" | "driving" | "other";

type TravelSource = "manual" | "routing-api";

interface TravelEstimate {
  id: string;

  fromActivityId: string | null;
  toActivityId: string;

  durationMinutes: number;

  mode: TravelMode;
  source: TravelSource;
}
```

Rules:
- The destination must reference an existing activity.
- A non-null origin must reference an existing activity.
- Null origin represents the day's starting location.
- Travel estimates are directional.
- Estimates depend on the activity order.
- Reordering may invalidate estimates.
- The calculator must not reuse an invalid estimate silently.

For v0.1, only manually entered estimates are required.

## 8. ScheduleResult

Represents the output of the Reality Calculator.

It is derived from a DayPlan.

```typescript
type ScheduleBlockType =
  | "travel"
  | "queue"
  | "waiting"
  | "activity"
  | "buffer";

interface ScheduleBlock {
  id: string;
  activityId?: string;

  type: ScheduleBlockType;

  startMinute: number;
  endMinute: number;

  label: string;
}

type ConflictType =
  | "opening-hours"
  | "reservation"
  | "day-overrun"
  | "missing-travel"
  | "invalid-input";

interface ScheduleConflict {
  type: ConflictType;
  activityId?: string;
  message: string;
}

interface ScheduleResult {
  blocks: ScheduleBlock[];

  activityMinutes: number;
  travelMinutes: number;
  queueMinutes: number;
  waitingMinutes: number;
  bufferMinutes: number;

  totalMinutes: number;
  remainingMinutes: number;
  overrunMinutes: number;

  conflicts: ScheduleConflict[];
  warnings: string[];

  isFeasible: boolean;
}
```

## 9. Time Representation

For calculations, use integer minutes from midnight.

Examples:

09:00 = 540

14:30 = 870

19:00 = 1140

Conversion:

```typescript
function timeToMinutes(time: string): number {
  const [hours, minutes] = time.split(":").map(Number);
  return hours * 60 + minutes;
}
```

Production implementation must validate the input before conversion.

Using integer minutes avoids unnecessary Date object complexity
for same-day scheduling.

Time-zone-aware journeys are outside v0.1.

## 10. Scheduling Rules

The calculator receives one DayPlan.

```typescript
function calculateDay(day: DayPlan): ScheduleResult
```

The function must:

1. Validate the day.
2. Read activities in their existing order.
3. Start at the day's start time.
4. Add valid travel allowances.
5. Add queue allowances.
6. Respect opening hours.
7. Respect fixed reservations.
8. Add activity durations.
9. Apply comfort buffers.
10. Identify conflicts.
11. Return chronological schedule blocks.

The function must not modify its input.

## 11. Comfort Buffer

Initial percentages:

```typescript
const COMFORT_BUFFER = {
  packed: 0.10,
  balanced: 0.20,
  relaxed: 0.30,
} as const;
```

Initial calculation policy:

- Apply the percentage to activity, travel, and queue durations.
- Do not apply it to waiting caused by opening hours.
- Do not apply it repeatedly to existing buffer blocks.
- Round buffer durations to whole minutes.

For a chronological timeline, distribute the total buffer
across relevant activities or travel segments.

The exact distribution strategy must be documented and tested.

## 12. Missing Information

Missing values must not be silently replaced with fabricated data.

Examples:

- Missing opening hours: mark as unverified.
- Missing travel estimate: warn the user.
- Missing coordinates: manual travel estimate remains possible.
- Missing reservation: treat the activity as flexible within
  its other constraints.

The calculator may produce a provisional schedule.

A provisional schedule must not be described as fully verified.

## 13. Persistence

The initial storage format uses JSON.

Example envelope:

```typescript
interface TripTempoStorage {
  schemaVersion: 1;
  trips: Trip[];
}
```

Storage key:

```text
triptempo.data
```

The application must validate stored data before using it.

Future schema changes should increment schemaVersion.

## 14. Design Principles

- Keep input data separate from calculated results.
- Avoid storing redundant calculated values.
- Use stable unique IDs.
- Validate external data.
- Keep calculations deterministic.
- Keep the model independent of UI frameworks.
- Avoid unnecessary abstractions.