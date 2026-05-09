# System Architecture

Urbanova follows a client-server architecture.

## Backend
- Spring Boot REST API
- MySQL database
- Layered architecture:
  - Controller
  - Service
  - Repository
  - Entity
- Core responsibilities:
  - authentication and user management
  - hire-option and booking management
  - admin management APIs
  - payment, discount, and booking-state handling
  - scooter GPS, battery, and issue-report support

## Web Frontend
- Vue 3 SPA
- Vite development server
- Axios for API communication
- Element Plus for UI components
- Main areas:
  - customer booking pages
  - admin dashboard
  - scooter and hire-option management
  - analytics and issue-handling views

## Mobile Frontend
- Expo / React Native application
- Connects to backend APIs for booking and ride-related flows
- Main areas:
  - scooter selection and map interaction
  - QR-code scan and unlock workflow
  - GPS upload and location-related interaction
  - battery, return, and issue-report flow

## Database
- MySQL database storing:
  - users
  - hire options
  - scooters
  - bookings
  - payment-related status
  - issue / feedback-related records
  - telemetry-related scooter state where required

## Integration Flow

The system is organised around shared backend APIs:

1. web and mobile clients send booking, payment, GPS, QR, and reporting requests
2. backend validates business rules and updates system state
3. MySQL stores persistent booking, scooter, and user data
4. admin web reads management and reporting data from backend APIs

## Final Sprint Focus

By Sprint 4, the architecture focus shifted from isolated feature delivery to coordinated end-to-end integration:

- backend contract stability
- mobile to backend data flow
- admin visibility and monitoring
- release readiness
