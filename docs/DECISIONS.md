# TripTempo: Architecture Decision Records

This document records important project decisions.

Statuses:
- Accepted
- Deferred
- Rejected
- Superseded

---

## ADR-001: Responsive Web Application

Status: Accepted

Decision:

Build TripTempo v0.1 as a responsive web application.

Reason:

- Development on Windows
- Existing VS Code and Copilot environment
- Simple distribution
- No App Store requirements
- Easy testing with friends and family
- Desktop, tablet, and phone compatibility

Alternatives considered:
- SwiftUI
- React Native with Expo
- Progressive Web App

Future:

A native iOS application may be considered after validation.

---

## ADR-002: React + TypeScript + Vite

Status: Accepted

Decision:

Use React, TypeScript, and Vite.

Reason:

- Familiar development ecosystem
- Good TypeScript tooling
- Straightforward static deployment
- Easy separation of scheduling logic and UI

---

## ADR-003: No Authentication Initially

Status: Accepted

Decision:

Do not implement authentication in v0.1.

Reason:

Authentication does not validate the Reality Calculator.

Future:

Consider managed authentication if cross-device synchronization
becomes important.

Potential provider:
Supabase Auth

---

## ADR-004: Local Browser Storage

Status: Accepted

Decision:

Use localStorage for initial persistence.

Reason:

- Simple implementation
- No backend
- No database setup
- Suitable for small structured itineraries

Limitations:

- No automatic synchronization
- Data can be lost if browser storage is cleared
- Storage capacity is limited

Mitigation:

JSON import/export.

---

## ADR-005: Multi-Day Trips

Status: Accepted

Decision:

Allow trips to contain multiple days.

Each day is calculated independently.

Reason:

Multi-day storage reflects real travel planning without requiring
multi-day optimization.

---

## ADR-006: User-Controlled Activity Order

Status: Accepted

Decision:

Calculate activities in the order selected by the user.

Reason:

Automatic optimization adds algorithmic complexity.

Future:

Suggest alternative orders while preserving manual override.

---

## ADR-007: Deterministic Calculator

Status: Accepted

Decision:

Use deterministic scheduling algorithms.

Reason:

- Predictable results
- Explainable calculations
- Easier testing
- No AI API costs
- No hallucination risk

---

## ADR-008: Manual Travel Estimates

Status: Accepted

Decision:

Travel times are entered manually in v0.1.

Reason:

Automatic routing requires external data and additional integration.

Travel estimates must identify both origin and destination.

Future:

Integrate a routing provider.

---

## ADR-009: Optional Starting Location

Status: Accepted

Decision:

Each day may have an optional starting location.

Reason:

Some itineraries begin at a hotel or transport station.

The first activity may also serve as the starting point.

---

## ADR-010: Activity Types

Status: Accepted

Decision:

Support:

- Attraction
- Flexible
- Reservation
- Transport
- Break

Reason:

Different activities have different scheduling requirements.

Constraints remain independent of type.

---

## ADR-011: Comfort Settings

Status: Accepted

Decision:

Provide three comfort settings.

- Packed: 10%
- Balanced: 20%
- Relaxed: 30%

Reason:

Travelers have different preferences for buffers and flexibility.

Percentages are provisional heuristics.

---

## ADR-012: JSON Import and Export

Status: Accepted

Decision:

Support portable JSON backups.

Reason:

- Data recovery
- Cross-device transfer
- No account requirement

Import must validate the file before changing stored data.

---

## ADR-013: No AI in v0.1

Status: Accepted

Decision:

Do not integrate an LLM.

Reason:

The initial scheduling problem can be solved deterministically.

Existing AI tools can already assist with destination research.

---

## ADR-014: No Automatic Routing in v0.1

Status: Accepted

Decision:

Use manual travel estimates initially.

Reason:

The scheduling engine must be validated independently
from external mapping services.

---

## ADR-015: No Push Notifications or GPS

Status: Accepted

Decision:

Exclude notifications and location tracking from v0.1.

Reason:

They are not necessary to test the Reality Calculator.

---

## ADR-016: Non-Destructive Calculations

Status: Accepted

Decision:

The calculator returns proposed schedules without modifying
the user's original activities.

Reason:

Users must be able to experiment safely.

---

## ADR-017: Future SwiftUI Migration

Status: Deferred

Decision:

Consider SwiftUI if the application proves useful.

Reason:

A native iOS application may offer advantages for notifications,
location services, and mobile interactions.

Migration costs are accepted as a possible future investment.

---

## ADR-018: No Mandatory PWA Installation

Status: Accepted

Decision:

Users can access TripTempo directly through their browsers.

Reason:

Home Screen installation is unnecessary for initial validation.

---

## ADR-019: Single-Day Calculation

Status: Accepted

Decision:

Calculate each day separately.

Reason:

Multi-day optimization is outside the initial scope.

Trips may still contain multiple days.

---

## Decision Review Rule

Accepted decisions should only be reconsidered when:

1. New user feedback reveals a problem.
2. A technical limitation prevents implementation.
3. A simpler solution becomes available.
4. The initial product hypothesis changes.

New feature ideas alone are not sufficient reason
to reopen architectural decisions.