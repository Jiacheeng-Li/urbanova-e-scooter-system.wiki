# Meetings & Attendance

## Meeting Record Template

| Date | Meeting Type | Attendees | Key Decisions | Action Items |
|------|--------------|-----------|---------------|--------------|
| 17 Feb 2026 | Sprint Planning | Li, Zhu, Hou, Yan, Cao | Confirmed tech stack (Spring Boot + MySQL + Vue3); Selected Sprint 1 backlog (ID1, ID4, ID5, ID12); Adopted feature branch workflow; Appointed Zhu as merge lead | Zhu: Setup project; Hou: Start ID1 API; Yan: Design UI; Cao: Draft testing strategy; Li: Create milestone & issues |
| 9 Mar 2026 | Sprint 1 Mid-Sprint Review | Li, Zhu, Hou, Yan, Cao | Core Sprint 1 features (ID1, ID4, ID5, ID12) largely completed; focus shifted to refining booking CRUD and backend–frontend integration; additional work identified for ID8, ID11, ID17 | Hou: implement booking query/update APIs & scooter query API; Yan: improve booking UI & dynamic scooter IDs; Cao: test bug fixes and new features; Zhu: review PRs & ensure integration stability; Li: update wiki & track sprint progress |
| 21 Mar 2026 | Sprint 1 Review | Li, Zhu, Hou, Yan, Cao | Core features largely completed; UI/UX and interaction flow require improvement; product direction clarified as Web (booking) + Mobile (future); focus remains on Web UI optimization; additional refinement tasks aligned with ID5, ID8, ID11, ID12, ID17 | Yan: Refactor UI/UX and booking flow; Hou: Adjust APIs if needed; Cao: Test UI/UX improvements; Zhu: Review and ensure integration stability; Li: Update documentation and track Sprint progress |
| 29 Mar 2026 | Sprint 2 Planning | Li, Zhu, Hou, Yan, Cao | Sprint 1 core features (ID1, ID4, ID5, ID8, ID11, ID12, ID17) confirmed completed; Sprint 2 focus defined as system enhancement and user experience improvement; prioritised map-based feature (ID18) and management functionality (ID16); mobile development introduced (scan-to-ride + map interaction); web direction updated to UI/UX redesign and admin interface; continued use of feature branch workflow and GitHub-based project management | Hou: implement map API & management logic; Yan: develop mobile UI and map interaction; Li: implement scan-to-ride & iOS compatibility; Zhu: redesign web UI & build admin management interface; Cao: test new features, track bugs & update documentation; Li: create Sprint 2 issues, update wiki and track sprint progress |
| 10 Apr 2026 | Sprint 2 Review & Sprint 3 Direction | Li, Zhu, Hou, Yan, Cao | Sprint 2 delivered meaningful progress on admin management, scooter type modelling, map-point APIs, and a mobile prototype with location support; however payment, analytics, discounts, issue handling, and formal quality hardening remain incomplete; Sprint 3 will focus on closing high-value backlog items first, then strengthening quality, with GPS hardware or telemetry integration treated as a stretch extension | Hou: implement payment, analytics, and feedback APIs; Zhu: complete web admin hardening and dashboard flows; Yan: continue mobile integration and map/ride polish; Li: define Sprint 3 scope, hardware telemetry extension, and wiki updates; Cao: expand test coverage and update test evidence for web, admin, and mobile |
---

# Sprint 1 – Planning Meeting

* Date: 17 February 2026
* Time: 15:00 – 16:00
* Location: Online
* Meeting Type: Sprint Planning Meeting

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer)
* Hou (Backend Developer)
* Yan (Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Confirm the overall technical architecture
2. Select backlog items for Sprint 1
3. Assign roles and responsibilities
4. Define version control workflow
5. Establish Sprint 1 timeline and deliverables

---

## 3. Technical Stack Confirmation

The team confirmed the following stack:

Backend:
- Spring Boot
- Maven
- MySQL (running via Docker)

Frontend:
- Vue 3
- Element Plus

Mobile Application:
- Capacitor (planned for Sprint 3 after web system stabilizes)

The team agreed that mobile packaging will not be included in Sprint 1 to avoid over-scoping.

---

## 4. Sprint 1 Scope Selection

The following backlog items were selected:

ID1 – User registration & login
ID4 – View hire options and cost
ID5 – Book an e-scooter
ID12 – Cancel booking

Sprint Goal:

Deliver a minimum viable booking workflow allowing users to complete the full booking cycle.

---

## 5. Role Allocation

Li (Scrum Master)
- Create milestones and issues
- Maintain wiki and documentation
- Track sprint progress
- Organize meetings

Zhu (Lead Developer)
- Initialize repository structure
- Manage pull requests
- Review and merge branches
- Ensure main branch stability

Hou (Backend Developer)
- Implement APIs for ID1, ID4, ID5, ID12
- Design database schema
- Provide API documentation

Yan (Frontend Developer)
- Implement login and booking UI
- Integrate backend APIs
- Ensure end-to-end workflow

Cao (Testing & Documentation)
- Define testing strategy
- Produce Sprint 1 checklist
- Log and track bugs
- Assist documentation updates

---

## 6. Version Control Strategy

The team agreed to follow a Feature Branch Workflow:

- The main branch must remain stable and runnable at all times.
- Direct pushes to main are prohibited.
- All changes must be made in feature branches.
- Pull requests are mandatory.
- At least one review is required before merging.
- Zhu is responsible for approving and merging pull requests.

Commit message format agreed:

type(scope): short description

Examples:
feat(auth): implement login API
fix(booking): prevent duplicate cancellation
docs(wiki): update sprint plan

---

## 7. Definition of Done (Sprint 1)

A backlog item is considered complete when:

- Feature is implemented
- Code is pushed via feature branch
- Pull request is reviewed and merged
- Basic functional testing is completed
- Relevant documentation is updated

---

## 8. Risks Identified

The team identified the following potential risks:

1. MySQL configuration inconsistencies across members
2. API integration delays between frontend and backend
3. Time management challenges

Mitigation strategies:

- Use Docker to standardize database setup
- Define API contract early
- Conduct short progress checks every 2–3 days

---

## 9. Action Items

Zhu – Initialize project structure and configure branch protection
Hou – Begin implementing ID1 backend API
Yan – Design login and booking UI structure
Cao – Draft testing strategy page
Li – Create milestone, issues, and wiki pages

---

## 10. Next Meeting

Date: 9 March 2026
Purpose: Progress review and integration discussion


---

# Sprint 1 – Mid-Sprint Progress Meeting

* Date: 9 March 2026
* Time: 15:00 – 16:00
* Location: Online
* Meeting Type: Sprint 1 Mid-Sprint Review

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer)
* Hou (Backend Developer)
* Yan (Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review the development progress of Sprint 1
2. Identify remaining tasks and improvements
3. Clarify responsibilities for the next development phase
4. Ensure all work continues to follow the Git workflow and backlog plan

---

## 3. Sprint 1 Development Progress

The acceptance deadline for Sprint 1 is **Week 5**.

The team confirmed that the four core features selected in the Sprint Planning Meeting have been **largely implemented**:

ID1 – User registration & login  
ID4 – View hire options and cost  
ID5 – Book an e-scooter  
ID12 – Cancel booking  

These features have established the **basic booking workflow of the system**.

At this stage, the focus of Sprint 1 has shifted from basic implementation to **refining and improving existing functionality**, fixing bugs, and improving system integration.

The remaining work in Sprint 1 mainly focuses on:

- improving booking-related CRUD functionality (**ID5, ID8, ID11, ID12**)
- fixing existing bugs
- improving frontend–backend interaction (**ID17**)

These improvements correspond mainly to backlog items **ID5, ID8, ID11, ID12 and ID17**.

---

## 4. Frontend Progress and Remaining Tasks

Yan reported that the frontend implementation is mostly complete for the basic workflow, and the next stage will focus on refinement and improvements.

Planned improvements include:

- Change the registration page field from **Name** to **Username**.
- Retrieve scooter IDs dynamically from the backend instead of using hardcoded values (**ID17**).
- Improve the **My Bookings** page so users can retrieve and manage their booking records (**ID5, ID8, ID11, ID12**).
- Add login verification for pages that require authentication.
- Prevent logged-in users from accessing the registration page again and redirect them to the homepage.
- Improve login error handling so incorrect passwords only clear the password field without refreshing the page.

---

## 5. Backend Progress and Remaining Tasks

Hou reported that the backend APIs for the basic booking workflow have been implemented.

The remaining backend tasks include:

- Implement an API to **retrieve user booking records** (**ID8**).
- Implement an API to **modify existing bookings** (**ID11**).
- Implement a **scooter controller** and an API to retrieve scooter IDs by status (**ID17**).

These APIs will support improved booking management and frontend integration.

---

## 6. Testing Progress

Cao reported that initial functional testing has begun.

Testing work will focus on:

- verifying that previously reported bugs have been fixed
- testing newly added APIs and frontend features
- ensuring the booking workflow works correctly end-to-end

Any newly discovered issues will be recorded using **GitHub Issues**.

---

## 7. Code Review and Integration

Zhu confirmed that the repository structure and development workflow are functioning as expected.

Responsibilities include:

- reviewing pull requests submitted by developers
- managing branch merges
- ensuring the **main branch remains stable and runnable**
- identifying potential problems or improvements in the implementation

All developers were reminded to continue using **feature branches and pull requests**.

---

## 8. Scrum Master Coordination

Li confirmed that the Sprint 1 workflow is being followed.

Responsibilities include:

- tracking Sprint progress
- updating wiki documentation
- ensuring tasks remain aligned with backlog items
- coordinating communication between frontend and backend development

---

## 9. Action Items

Hou – Implement booking query API, booking update API, and scooter query API  
Yan – Improve UI and integrate backend APIs  
Cao – Verify bug fixes and test newly added features  
Zhu – Review pull requests and ensure integration stability  
Li – Update wiki records and track sprint progress

---

## 10. Next Meeting

Date: 21 March 2026  

Purpose: Review Sprint 1 completion progress and prepare for Sprint 1 acceptance.

---

# Sprint 1 – Review and Refinement Meeting

* Date: 21 March 2026
* Time: 15:00 – 16:00
* Location: Online
* Meeting Type: Sprint 1 Review Meeting

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer)
* Hou (Backend Developer)
* Yan (Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review the current product implementation of Sprint 1
2. Identify usability and interaction issues
3. Propose UI/UX improvements
4. Define final adjustments before Sprint 1 completion

---

## 3. Sprint 1 Review Summary

The team reviewed the current system and confirmed:

- Core functionality (ID1, ID4, ID5, ID12) has been implemented
- Additional supporting features (ID8, ID11, ID17) are partially completed
- The system is functional but lacks **UI consistency and smooth interaction flow**

---

## 4. Key Findings

The Scrum Master identified several issues:

- UI design lacks consistency across pages
- User interaction flow is not intuitive
- Navigation and feedback mechanisms need improvement
- Some operations require unnecessary steps

---

## 5. Product Direction Adjustment

The team agreed on an improved product direction:

### Platform Strategy

- **Web Platform**
  - Focus on product introduction and booking services
  - Provide a clear and structured booking experience

- **Mobile Platform (future development)**
  - Focus on quick access and scan-to-ride functionality

For Sprint 1, the focus remains on:

 **Web UI/UX optimization only**

---

## 6. UI/UX Improvement Plan

The Scrum Master has prepared:

- UI structure framework
- Interaction flow design
- Initial design documentation

The improvements will focus on:

- Improving layout consistency
- Optimizing navigation flow
- Enhancing user feedback
- Simplifying booking interactions

---

## 7. Task Allocation for Final Improvements

### Frontend (Yan)

- Refactor UI based on new design framework
- Improve page layout and consistency
- Optimize booking interaction flow

### Backend (Hou)

- Adjust APIs if required to support improved interaction
- Ensure data consistency for frontend updates

### Testing (Cao)

- Verify UI/UX improvements
- Test updated interaction flow
- Ensure no regression issues

### Lead Developer (Zhu)

- Review integration changes
- Ensure system stability after UI updates
- Identify remaining technical issues

### Scrum Master (Li)

- Maintain documentation and design references
- Track final Sprint 1 progress
- Ensure alignment with updated product direction

---

## 8. Key Decisions

- UI/UX improvements are required before Sprint 1 completion
- Product direction is clarified as Web + Mobile (future)
- Current Sprint focuses on Web platform optimization only
- Improvements will be implemented within the current Sprint scope

---

## 9. Action Items

| Member | Task |
|------|------|
| Yan | Refactor UI and improve interaction flow |
| Hou | Adjust backend APIs if required |
| Cao | Test UI/UX improvements |
| Zhu | Review and merge improvements |
| Li | Update documentation and track progress |

---

## 10. Next Meeting

Date: 29 March 2026

Purpose:
- Final Sprint 1 review
- Confirm completion of improvements
- Prepare for Sprint 1 submission


# Sprint 2 Planning Meeting Minutes

## Meeting Overview

**Date:** 29 March 2026  
**Meeting Type:** Sprint 2 Planning  
**Attendees:** Li, Zhu, Hou, Yan, Cao  

---

## Meeting Objectives

- Review Sprint 1 outcomes  
- Define Sprint 2 goals and scope  
- Select backlog items for Sprint 2  
- Allocate tasks based on team roles  
- Plan development workflow and priorities  

---

## Sprint 1 Review Summary

The team confirmed that the following core functionalities were successfully completed in Sprint 1:

- ID1 – User accounts and login  
- ID4 – View hire options and cost  
- ID5 – Book an e-scooter  
- ID8 – Booking confirmation display  
- ID11 – Extend booking  
- ID12 – Cancel booking  
- ID17 – Scooter availability list  

The system now supports a complete web-based booking flow with integrated frontend and backend.

---

## Key Decisions

### 1. Sprint 2 Focus
- Shift from basic functionality to **system enhancement and user experience**
- Prioritise:
  - Map-based features (ID18)
  - Management system (ID16)
  - Web UI/UX improvement
  - Mobile prototype development  

---

### 2. Backlog Selection
Selected backlog items for Sprint 2:

- ID16 – Configure scooter details and costs (management)  
- ID18 – Map-based scooter display  
- ID24 – Responsive UI  
- ID25 – Accessibility  

---

### 3. Additional Features (Extension)
To improve product value and demo quality:

- Mobile scan-to-ride functionality (simulation)  
- Mobile map interaction  
- Web UI/UX redesign  
- Admin management interface  

---

### 4. Technical Direction
- Backend will support map data and management logic  
- Frontend will improve UI and integrate map features  
- Mobile app will demonstrate instant rental workflow  
- System integration across web, backend, and mobile is required  

---

### 5. Role Allocation (Roles unchanged, tasks extended)

- **Hou (Backend):** Map API, management logic  
- **Yan (Mobile Frontend):** Mobile UI and map interaction  
- **Li (iOS):** Scan-to-ride and iOS compatibility  
- **Zhu (Web Frontend):** UI optimisation and admin interface  
- **Cao (Testing & Docs):** Testing, bug tracking, documentation  

---

## Discussion Points

### UI/UX Improvement
- Current web UI is functional but not intuitive  
- Need clearer booking flow and better visual hierarchy  

---

### Mobile Development Risk
- iOS development identified as a potential challenge  
- Decision: prioritise **demo feasibility over full functionality**  

---

### Map Integration
- Map feature considered critical for user experience  
- Must ensure consistency between backend data and frontend/mobile display  

---

### Management System
- Basic admin functionality required for marking criteria  
- Focus on essential CRUD operations  

---

## Action Items

- Create Sprint 2 GitHub issues  
- Begin backend development for map and management APIs  
- Start mobile project setup (iOS + UI)  
- Redesign web UI/UX  
- Implement map-based features  
- Update wiki with Sprint 2 plan and records  

---

## Next Steps

- Start development immediately after issue creation  
- Conduct Mid-Sprint Review next week  
- Prepare demo video before Sprint presentation  

---

# Sprint 2 Review & Sprint 3 Direction Meeting

* Date: 10 April 2026
* Time: 15:00 - 16:00
* Location: Online
* Meeting Type: Sprint Review / Sprint 3 Direction Meeting

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer)
* Hou (Backend Developer)
* Yan (Frontend / Mobile Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review the actual delivery status of Sprint 2
2. Distinguish completed work from partial or unfinished backlog items
3. Confirm the strategic direction of Sprint 3
4. Select the remaining high-value backlog items for the next sprint
5. Align the team on quality, testing, and demonstration priorities

---

## 3. Sprint 2 Review Summary

The team reviewed the current repository, wiki, and implemented features. The conclusion was that Sprint 2 produced substantial technical progress, but not all planned backlog items are fully complete at delivery standard.

### Work confirmed as delivered in Sprint 2

- Management-side CRUD foundations for scooters and hire options were implemented
- Scooter type modelling was introduced to support richer fleet data
- Public scooter map-point API was added
- Web admin pages were created for dashboard, scooter management, and hire-option management
- A mobile frontend prototype was created and connected to authentication, booking, and scooter map-point APIs
- Mobile location support was added using device GPS permissions

### Work assessed as partial or not yet fully hardened

- Responsive UI improvements have progressed, but a full cross-device review is still needed
- Accessibility improvements are not yet systematically evidenced
- Manager-only frontend access control still needs stronger route guarding and verification
- Admin and mobile features are not yet covered by updated formal test evidence
- Some existing web booking issues recorded in earlier test documents still need re-validation

---

## 4. Backlog Status After Sprint 2

### Backlog items considered completed or near-complete

- ID1 - Support user accounts and user login
- ID4 - View hire options and cost
- ID5 - Book an e-scooter
- ID8 - Store booking confirmation and display on demand
- ID10 - Update e-scooter status from available to unavailable
- ID11 - Option to extend current booking
- ID12 - Cancel booking
- ID16 - Configure e-scooter details and costs
- ID17 - Display scooter availability list
- ID18 - Display scooter locations on a map

### Backlog items still outstanding or incomplete

- ID2 - Store customer card details
- ID3 - Security for stored card details
- ID6 - Simulated payment workflow
- ID7 - Email booking confirmation
- ID9 - Staff booking for unregistered users
- ID13 - User issue / fault feedback
- ID14 - Prioritise feedback
- ID15 - View high-priority issues
- ID19 - Weekly income by rental option
- ID20 - Combined daily income over a week
- ID21 - Graphical income view
- ID22 - Discount logic
- ID23 - Evidence for simultaneous multi-client usage
- ID24 - Responsive UI hardening
- ID25 - Accessibility hardening

---

## 5. Sprint 3 Direction

The team agreed that Sprint 3 must prioritise completion and integration of the highest-value remaining backlog items rather than introducing too many unrelated new features.

### Main Sprint 3 direction

- complete the booking-to-payment-to-management workflow
- add analytics and reporting required for the management side
- implement discount handling and issue reporting
- strengthen testing, permission handling, and demo stability

### Agreed principle

High-value backlog items must be completed first. Hardware or GPS interaction is valuable, but it should be treated as a stretch extension after the core assessed backlog is secure.

---

## 6. Sprint 3 Priority Selection

### Must-complete items

- ID6 - Handle card payment for booking (simulated)
- ID19 - View weekly income for rental options
- ID20 - View combined daily income over a week duration
- ID21 - Plot weekly income graphically
- ID22 - Discount applied for frequent users, students, and senior citizens
- ID13 - Send short feedback for issues / faults

### Should-complete items

- ID14 - Prioritise feedback
- ID15 - View high priority issues
- ID23 - Support usage by multiple clients simultaneously, with evidence
- ID25 - Accessibility improvements

### Quality and integration tasks

- strengthen manager-only route protection on the web frontend
- add or document a manager test account / seed flow for demos
- refresh web, admin, and mobile test evidence
- reduce demo risk by stabilising integration across backend, web, and mobile

### Stretch extension

- GPS hardware or telemetry integration for real-time scooter location updates

The team agreed this extension is useful for demo impact, but only after the assessed backlog work is under control.

---

## 7. Role Allocation for Sprint 3

Li (Scrum Master / Integration)
- update Sprint 3 documentation and wiki
- track Sprint 3 scope and backlog progress
- coordinate telemetry / hardware extension direction

Hou (Backend)
- implement payment workflow
- implement analytics / reporting APIs
- implement issue feedback APIs
- support discount logic and permission hardening

Zhu (Web Frontend)
- complete admin-side user flows
- implement analytics dashboards and charts
- improve role-protected navigation and web integration quality

Yan (Mobile Frontend)
- continue mobile map and booking integration
- improve ride flow and mobile UX
- support telemetry / GPS-based interaction if time allows

Cao (Testing & Documentation)
- update test cases for admin, map, and mobile features
- verify regressions in booking and login flows
- prepare test evidence and bug tracking for Sprint 3 review

---

## 8. Key Decisions

The team agreed on the following decisions:

1. Sprint 3 will focus on backlog completion and system hardening, not uncontrolled scope expansion.
2. Payment, analytics, discount logic, and issue feedback are the main delivery targets.
3. Web admin, backend, and mobile must be presented as one integrated product.
4. GPS hardware or telemetry will be included only as a controlled extension if the main backlog remains on track.

---

## 9. Action Items

Li - Create Sprint 3 wiki plan and track Sprint 3 issues
Hou - Design payment, reporting, discount, and feedback APIs
Zhu - Review and complete web admin routes and dashboard implementation
Yan - Continue mobile map / ride integration and review GPS-related demo options
Cao - Update test documents and prepare Sprint 3 validation checklist

---

## 10. Next Meeting

Date: 17 April 2026
Purpose: Sprint 3 Mid-Sprint Review

---
