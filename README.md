# Waywise

**Plan realistically. Travel comfortably.**

Waywise is a mobile-first travel itinerary planner that helps travelers
turn a list of activities into a realistic daily schedule.

Instead of simply organizing attractions, Waywise considers activity
durations, travel time, queues, opening hours, reservations, and comfort
buffers to determine whether a planned day is feasible.

## Project Status

**Current phase:** Initial prototype (v0.1)

**Primary objective:** Validate whether the Reality Calculator provides
practical value to travelers.

This is an experimental project, not a production-ready application.

## Core Concept

Waywise follows three steps:

### 1. Plan

Create a trip, add days, and select activities.

Specify:
- Activity name and type
- Expected duration
- Queue allowance
- Travel time
- Opening hours, when applicable
- Fixed reservations, when applicable

### 2. Calculate

The Reality Calculator evaluates activities in the user's selected order.

It considers:
- Activity durations
- Travel allowances
- Queue allowances
- Opening-hour restrictions
- Fixed reservations
- Comfort buffers
- Available daily time

The result is a chronological itinerary with warnings and a breakdown
of how time is spent.

### 3. Adjust

Users can modify their plans and recalculate.

The application helps identify:
- Overbooked days
- Scheduling conflicts
- Insufficient travel time
- Missed opening-hour windows
- Remaining free time

Changes should be reversible whenever practical.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Frontend | React |
| Language | TypeScript |
| Build tool | Vite |
| Styling | CSS |
| Storage | Browser localStorage |
| Testing | Vitest |
| Hosting | Static hosting |
| Version control | Git + GitHub |

No backend or authentication is required for v0.1.

## Development

### Prerequisites

- Node.js LTS
- npm
- Git

### Installation

```bash
npm install
```

### Start development server

```bash
npm run dev
```

### Production build

```bash
npm run build
```

### Run tests

```bash
npm run test
```

The test command becomes available after Vitest is configured.

## Project Documentation

- [Product definition](docs/PRODUCT.md)
- [Requirements](docs/REQUIREMENTS.md)
- [Data model](docs/DATA_MODEL.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Technical decisions](docs/DECISIONS.md)
- [Development backlog](docs/BACKLOG.md)

## Development Principles

1. Build the smallest useful version first.
2. Prefer deterministic calculations over AI.
3. Keep scheduling logic independent of the interface.
4. Avoid unnecessary dependencies.
5. Make calculations transparent and explainable.
6. Preserve user data whenever possible.
7. Design primarily for mobile browsers.
8. Test calculations independently from UI components.
9. Keep the implementation readable and maintainable.
10. Validate the product with real users before expanding scope.

## Current Limitations

Waywise v0.1 does not provide:

- Automatic place search
- Live travel-time calculations
- Real-time traffic
- Automatic activity ordering
- Cloud synchronization
- User accounts
- Push notifications
- Location tracking
- AI-generated itineraries

Travel times and other estimates are entered manually.

## Data Storage

Trips are stored locally in the browser.

Data does not automatically synchronize between devices.

JSON import/export will allow users to:
- Create backups
- Transfer trips between devices
- Restore previously exported trips

Browser storage should not be considered a permanent backup.

## Future Development

Potential improvements include:
- Automatic place lookup
- Routing API integration
- Automatic activity ordering
- Adaptive itineraries
- Nearby alternatives
- Authentication and cloud synchronization
- Native iOS application
- Guide's knowledge library

These features are outside the initial prototype scope.

## License

No license has been selected.

All rights reserved unless a license is added.