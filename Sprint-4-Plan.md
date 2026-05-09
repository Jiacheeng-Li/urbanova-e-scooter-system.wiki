# Sprint 4 Plan

## Sprint Duration

Proposed: 27 April - 10 May 2026

## Sprint Goal

Complete the remaining unfinished integration work from Sprint 3, especially GPS, battery, QR-code unlock, issue / fault reporting, and the frontend-backend coordination needed to make these features fully demonstrable.

---

## Sprint 4 Background

Sprint 3 review confirmed that several planned functions were not fully completed, not because they were out of scope, but because they required tighter coordination between backend, mobile, and admin web.

The team identified the main process issue as insufficient communication between frontend and backend developers. Some features had already been discussed, but the team did not always confirm:

- which side should start first
- which fields and APIs were final
- which updates had already been completed
- which dependent tasks were blocked and why

Sprint 4 therefore focuses on closing these gaps and delivering the remaining assessed and demo-critical features in a coordinated order.

---

## Main Sprint 4 Priorities

### 1. GPS and telemetry completion

- complete scooter GPS positioning workflow
- support location update flow across backend, mobile, and admin
- make the feature usable in demonstration rather than remaining only at planning level

### 2. Battery logic and display

- complete battery status logic
- ensure battery data is transmitted, stored, and displayed consistently
- connect battery state with ride-related workflow where needed

### 3. QR-code scan and unlock workflow

- complete the QR-code scan entry
- connect scan result to scooter identification and unlock logic
- make the workflow clear between mobile interface and backend state update

### 4. Issue / fault reporting completion

- complete issue and fault submission from the user side
- complete admin-side issue handling and management display
- ensure reporting flow is integrated end-to-end

### 5. Remaining booking and payment integration

- close remaining booking-state and payment-related issues
- ensure mobile and admin views reflect consistent booking status

---

## Remaining Backlog Focus

Sprint 4 will mainly focus on remaining unfinished or not fully integrated work related to:

- ID13 - Send short feedback for issues / faults
- ID14 - Prioritise feedback
- ID15 - View high priority issues
- ID18 - Map / location-related completion and integration
- ID22 - Complete discount-related integration if still unfinished
- ID23 - Multi-client or concurrent-use stability where integration evidence is still weak

In addition, Sprint 4 will complete the practical integration work around GPS, battery, and QR-code interaction, which are important for the final demo.

---

## Collaboration Strategy

Sprint 4 will use a stricter dependency order for shared features:

1. backend defines API fields and response format first
2. mobile frontend implements interaction and submission flow
3. admin web implements management-side display and handling
4. testing verifies the full scenario
5. Scrum Master tracks blockers and unresolved dependencies

The team agreed that no shared feature should be left waiting without confirming:

- current API status
- required request fields
- expected response fields
- next owner of the task

---

## Role Allocation

Li - Scrum Master, progress tracking, dependency follow-up, wiki updates, and sprint coordination

Hou - Backend support for GPS, battery, QR unlock, issue reporting, booking-state updates, and shared API contracts

Yan - Mobile integration for GPS upload, QR-code workflow, booking / return / payment pages, and user-side reporting flow

Zhu - Admin-side issue management, English UI completion, GPS / battery monitoring display, and management integration

Cao - Integration testing, regression verification, bug tracking, and final documentation evidence

---

## Expected Outcome

By the end of Sprint 4, the team expects to deliver:

- completed GPS-related flow
- completed battery-related flow
- completed QR-code unlock interaction
- completed issue / fault reporting workflow
- improved coordination between backend and frontend work
- a more stable and complete final demonstration

---

## Sprint 4 Review Outcome

At Sprint 4 review, the team confirmed that the planned functional work had been completed.

The review conclusion was:

- GPS-related functionality was implemented
- battery-related functionality was implemented
- QR-code related workflow was implemented
- issue / fault reporting flow was implemented
- remaining shared frontend-backend integration gaps were resolved

The main remaining work after the review is no longer feature implementation, but release-related operation, packaging, publishing, and final delivery preparation.

---

## Definition of Done

A Sprint 4 item is considered done when:

- backend logic is implemented
- mobile or admin integration is completed where required
- request / response contract is confirmed
- the full workflow is tested end-to-end
- relevant documentation and wiki records are updated

---

## Risks and Mitigation

### Risk 1: Frontend and backend drift again during shared feature work

Mitigation:

- confirm API contract before frontend integration starts
- communicate field changes immediately
- check dependent tasks during short sync updates

### Risk 2: GPS / QR / battery features remain partially implemented

Mitigation:

- complete backend and mobile minimum viable workflow first
- add admin display only after the core flow works

### Risk 3: Too many unfinished items reduce final demo quality

Mitigation:

- prioritise integrated end-to-end completion over isolated UI polishing
- keep Sprint 4 focused on remaining required work only
