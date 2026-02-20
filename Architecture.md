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

## Frontend
- Vue 3 SPA
- Axios for API communication
- Element Plus for UI components

## Database
- MySQL running in Docker container
- Tables:
  - User
  - Booking
  - Scooter