# Testing Strategy

## Overview

Testing is performed throughout the project to ensure reliability, correctness, and integration stability across backend, web admin, customer web, and mobile workflows.

---

## Backend Testing

- Unit testing for service logic (JUnit)
- API testing using Postman
- Validation of edge cases
- Verification of booking, payment, discount, GPS, battery, and issue-report endpoints

## Web Testing

- Manual testing of customer booking flow
- Manual testing of admin management flow
- Form validation checks
- Error message display verification
- Route protection and role-based access verification
- Dashboard and reporting verification

## Mobile Testing

- Booking and return flow checks
- GPS and location-related interaction verification
- QR-code related flow verification
- Battery and issue-report interaction checks
- API response handling and error-state verification

---

## Sprint-Based Test Scope

### Sprint 1

- ID1: Register / Login
- ID4: Hire options
- ID5: Booking creation
- ID12: Booking cancellation

### Sprint 2

- ID16: Admin management basics
- ID18: Scooter map display
- ID24: Responsive behaviour
- ID25: Accessibility improvement baseline

### Sprint 3

- ID6: Simulated payment
- ID13 to ID15: Issue / fault reporting and prioritisation
- ID19 to ID21: Income statistics and visualisation
- ID22: Discount logic
- ID23: Multi-client / integration stability

### Sprint 4

- GPS-related integration
- battery-related integration
- QR-code workflow
- remaining issue / fault workflow completion
- final cross-surface integration and regression verification

---

## Integration and Regression Strategy

- verify backend, web, admin, and mobile changes together for shared workflows
- re-test core booking flow after major backend changes
- track unresolved defects through GitHub issues and meeting follow-up
- collect screenshots, API evidence, and flow records for review preparation

---

## Bug Tracking

All bugs must be:
- Reported as GitHub Issues
- Assigned to responsible developer
- Linked to fixing pull request

---

## Final Verification Focus

At the end of Sprint 4, the main testing focus shifts to:

- full workflow stability
- release readiness
- documentation evidence completeness
- confirmation that implemented features remain consistent across all clients
