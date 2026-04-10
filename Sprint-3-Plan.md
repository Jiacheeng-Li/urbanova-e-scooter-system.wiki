# Sprint 3 Plan

## Sprint Duration

Proposed: 13 April - 26 April 2026

## Sprint Goal

Close the highest-value remaining backlog items by completing payment, analytics, discount handling, and issue feedback, while hardening the integration across backend, web admin, and mobile. If core work remains on schedule, add a GPS or telemetry-based extension to strengthen the final demo.

---

## Review of Current Progress

### Confirmed completed from earlier sprints

- ID1 - User accounts and login
- ID4 - View hire options and cost
- ID5 - Book an e-scooter
- ID8 - Booking confirmation display
- ID10 - Scooter availability update during booking
- ID11 - Extend or modify booking
- ID12 - Cancel booking
- ID16 - Configure scooter details and costs
- ID17 - Scooter availability list
- ID18 - Display scooter locations on a map

### Current system strengths

- Web booking flow is available end-to-end
- Admin pages and APIs now exist for fleet and hire-option management
- Mobile prototype is connected to live backend APIs
- Scooter map points and scooter type modelling support richer product presentation

### Current system gaps

- Payment remains incomplete
- Reporting / revenue statistics are not implemented
- Discount rules are not implemented
- Issue / fault feedback management is not implemented
- Formal testing evidence is not yet aligned with the newer admin and mobile features
- Accessibility and route-permission hardening are incomplete

---

## Selected Backlog Items (Sprint 3 Core)

### Must-complete backlog items

- ID6 - Handle card payment for booking (simulated)
- ID19 - View weekly income for rental options
- ID20 - View combined daily income over a week duration
- ID21 - Plot weekly income graphically
- ID22 - Discount applied for frequent users, students, and senior citizens
- ID13 - Send short feedback for issues / faults

### Should-complete backlog items

- ID14 - Prioritise feedback
- ID15 - View high priority issues
- ID23 - Support usage by multiple clients simultaneously
- ID25 - Accessibility improvements

---

## Sprint 3 Work Focus

### 1. Payment and booking completion

- implement a simulated payment step for booking confirmation
- surface payment status clearly in web and mobile flows
- ensure booking records reflect payment outcomes consistently

Backlog alignment:

- ID6

### 2. Management analytics and reporting

- compute weekly income by hire option
- compute combined daily income over a weekly range
- visualise statistics using charts in the management interface

Backlog alignment:

- ID19
- ID20
- ID21

### 3. Discount logic

- apply pricing discounts for frequent users
- support student and senior-citizen discount categories
- expose discount information in quotes, booking records, and admin reporting

Backlog alignment:

- ID22

### 4. Issue / fault feedback flow

- allow users to submit short issue or fault feedback
- add management-side handling and prioritisation
- provide a view of high-priority unresolved issues if time permits

Backlog alignment:

- ID13
- ID14
- ID15

### 5. Quality hardening

- strengthen manager-only frontend route checks
- verify admin access flow using a valid manager account
- improve accessibility and responsive behaviour where needed
- update formal test evidence to cover backend, web admin, and mobile
- collect evidence for multi-client or concurrent use

Backlog alignment:

- ID23
- ID25

---

## Additional Sprint 3 Extension

### Hardware / software interaction extension

If the core backlog remains on schedule, Sprint 3 will include a controlled GPS or telemetry extension:

- simulate or connect a real location-reporting device
- allow scooter location to be updated dynamically instead of remaining static seed data
- refresh map-based views from live telemetry updates
- improve the demo narrative by showing real or simulated hardware-to-software interaction

This extension is not part of the required assessed backlog and must not block completion of the core items above.

---

## Role Allocation

- Li - Scrum Master, sprint tracking, integration coordination, Sprint 3 documentation, telemetry extension coordination
- Hou - Backend APIs for payment, analytics, discounts, and issue handling
- Zhu - Web admin dashboards, charts, permission hardening, and management UI integration
- Yan - Mobile ride flow, booking integration, map polish, and telemetry demo support
- Cao - Test design, regression verification, bug tracking, and documentation updates

---

## Expected Outcome

By the end of Sprint 3, the team expects to deliver:

- a complete booking workflow with simulated payment
- a functional management analytics view with charts
- discount logic integrated into pricing and bookings
- a basic issue / fault reporting workflow
- improved quality evidence for admin, web, and mobile
- an optional GPS or telemetry-based demo extension if time allows

---

## Definition of Done

A Sprint 3 item is considered done when:

- the feature is implemented and integrated
- web or mobile UI is connected to the required backend API
- role and error handling are verified where relevant
- testing evidence is updated
- wiki and sprint documentation are updated

---

## Risks and Mitigation

### Risk 1: Sprint scope becomes too wide

Mitigation:

- prioritise must-complete backlog first
- defer telemetry extension if core items slip

### Risk 2: Integration issues across backend, web, and mobile

Mitigation:

- merge incrementally
- validate interfaces early
- keep demo scenarios simple and reliable

### Risk 3: Analytics and chart work delays core delivery

Mitigation:

- implement reporting API and raw tables first
- add chart rendering after data correctness is confirmed

### Risk 4: Hardware integration consumes too much time

Mitigation:

- use simulated telemetry if real hardware setup becomes unstable
- keep the extension isolated from the core assessed workflow
