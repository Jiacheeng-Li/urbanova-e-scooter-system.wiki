# Meetings & Attendance

## Meeting Record Template

| Date | Meeting Type | Attendees | Key Decisions | Action Items |
|------|--------------|-----------|---------------|--------------|
| 17 Feb 2026 | Sprint Planning | Li, Zhu, Hou, Yan, Cao | Confirmed tech stack (Spring Boot + MySQL + Vue3); Selected Sprint 1 backlog (ID1, ID4, ID5, ID12); Adopted feature branch workflow; Appointed Zhu as merge lead | Zhu: Setup project; Hou: Start ID1 API; Yan: Design UI; Cao: Draft testing strategy; Li: Create milestone & issues |
| 9 Mar 2026 | Sprint 1 Mid-Sprint Review | Li, Zhu, Hou, Yan, Cao | Core Sprint 1 features (ID1, ID4, ID5, ID12) largely completed; focus shifted to refining booking CRUD and backend–frontend integration; additional work identified for ID8, ID11, ID17 | Hou: implement booking query/update APIs & scooter query API; Yan: improve booking UI & dynamic scooter IDs; Cao: test bug fixes and new features; Zhu: review PRs & ensure integration stability; Li: update wiki & track sprint progress |
| 21 Mar 2026 | Sprint 1 Review | Li, Zhu, Hou, Yan, Cao | Core features largely completed; UI/UX and interaction flow require improvement; product direction clarified as Web (booking) + Mobile (future); focus remains on Web UI optimization; additional refinement tasks aligned with ID5, ID8, ID11, ID12, ID17 | Yan: Refactor UI/UX and booking flow; Hou: Adjust APIs if needed; Cao: Test UI/UX improvements; Zhu: Review and ensure integration stability; Li: Update documentation and track Sprint progress |
| 29 Mar 2026 | Sprint 2 Planning | Li, Zhu, Hou, Yan, Cao | Sprint 1 core features (ID1, ID4, ID5, ID8, ID11, ID12, ID17) confirmed completed; Sprint 2 focus defined as system enhancement and user experience improvement; prioritised map-based feature (ID18) and management functionality (ID16); mobile development introduced (scan-to-ride + map interaction); web direction updated to UI/UX redesign and admin interface; continued use of feature branch workflow and GitHub-based project management | Hou: implement map API & management logic; Yan: develop mobile UI and map interaction; Li: implement scan-to-ride & iOS compatibility; Zhu: redesign web UI & build admin management interface; Cao: test new features, track bugs & update documentation; Li: create Sprint 2 issues, update wiki and track sprint progress |
| 13 Apr 2026 | Sprint 2 Review & Sprint 3 Planning | Li, Zhu, Hou, Yan, Cao | Sprint 2 outcomes reviewed; Sprint 3 direction confirmed based on teacher feedback and remaining backlog; focus set on admin completion, payment, analytics, issue handling, mobile booking flow, and quality hardening before any stretch extension | Zhu: plan admin UI, issue handling, and dashboard visualisation work; Yan: plan mobile payment, booking, return, and accessibility work; Hou: plan backend payment, GPS, battery, and discount logic; Cao: prepare Sprint 3 testing scope; Li: update wiki and track Sprint 3 issues |
| 20 Apr 2026 | Sprint 3 Mid-Sprint Review | Li, Zhu, Hou, Yan, Cao | Sprint 3 issue breakdown refined into clearer work packages; team agreed to prioritise assessed backlog items over experimental features; GPS / telemetry interaction retained as an extension only if core functionality remains on schedule | Zhu: continue admin-side delivery and English UI update; Yan: continue mobile workflow and account improvements; Hou: continue backend integration for payment, discount, and device logic; Cao: update test evidence and regression checks; Li: monitor progress and prepare review materials |
| 26 Apr 2026 | Sprint 3 Review & Sprint 4 Planning | Li, Zhu, Hou, Yan, Cao | Sprint 3 reviewed; key unfinished items identified; main conflict confirmed as insufficient frontend-backend communication; Sprint 4 will prioritise unfinished integration work including GPS, battery, QR-code flow, and issue reporting | Hou: publish backend contracts and complete shared APIs first; Yan: complete mobile integration after backend contract confirmation; Zhu: complete admin integration and management-side views; Cao: verify end-to-end flows; Li: organise more frequent syncs and update wiki |
| 9 May 2026 | Sprint 4 Review | Li, Zhu, Hou, Yan, Cao | Sprint 4 reviewed; all planned functional work confirmed completed; remaining work reduced to release, packaging, publishing, and final delivery preparation | Zhu: complete packaging and publishing steps; Cao: finish final verification evidence; Li: align wiki and final records; all members: support release readiness |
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

# Sprint 2 Review & Sprint 3 Planning Meeting

* Date: 13 April 2026
* Time: 15:00 - 16:00
* Location: Online
* Meeting Type: Sprint 3 Planning Meeting

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer / Web Admin)
* Hou (Backend Developer)
* Yan (Mobile Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review the actual outcome of Sprint 2
2. Translate teacher feedback into Sprint 3 priorities
3. Select the main Sprint 3 backlog focus
4. Assign responsibilities for admin, mobile, backend, testing, and coordination work

---

## 3. Sprint 2 Review Summary

The team confirmed that Sprint 2 produced meaningful system expansion beyond the original Sprint 1 booking flow.

### Work confirmed from Sprint 2

- admin-side CRUD foundations for scooters and hire options
- scooter type modelling and richer fleet data
- scooter map-point API and map display support
- mobile prototype with booking and map integration
- improved cross-platform product direction across web, backend, and mobile

### Work still incomplete after Sprint 2

- payment handling and booking completion logic
- income statistics and dashboard visualisation
- discount mechanism
- issue / fault handling workflow
- formal accessibility hardening
- updated testing evidence for admin and mobile features

---

## 4. Sprint 3 Direction

The team agreed that Sprint 3 should focus on assessed backlog completion first, with advanced interaction features treated as supporting extensions.

### Main direction

- complete management-side features and analytics
- improve mobile booking, payment, and account flows
- strengthen backend logic for payment, discount, GPS, battery, and fleet state
- improve quality through testing, documentation, and accessibility

### Agreed principle

The team should prioritise high-value backlog items before spending large effort on experimental or presentation-only features.

---

## 5. Sprint 3 Responsibility Allocation

### Zhu

- convert admin interface into English
- optimise admin UI and dashboard
- implement visualisation and management-side issue handling
- support backlog items around `ID9`, `ID13`, `ID14`, `ID15`, `ID19`, `ID20`, and `ID21`

### Yan

- improve mobile booking, payment, return, and account flows
- support card binding, account safety, email / status improvements, and accessibility updates
- support backlog items around `ID2`, `ID3`, `ID6`, `ID7`, `ID8`, `ID11`, `ID12`, `ID13`, and `ID25`

### Hou

- implement backend support for payment, fault handling, discounts, battery logic, GPS logic, and concurrency-related updates
- coordinate backend changes required by web admin and mobile updates
- support backlog items around `ID6`, `ID7`, `ID14`, `ID15`, `ID18`, `ID22`, and `ID23`

### Cao

- continue testing and documentation work
- update test cases and collect Sprint 3 evidence

### Li

- act as Scrum Master
- track progress and dependencies
- update wiki and issue planning

---

## 6. Initial Sprint 3 Priorities

The team agreed to prioritise the following areas:

- payment and booking completion
- admin analytics and data visualisation
- issue / fault reporting and prioritisation
- discount and backend user mechanism
- accessibility, integration stability, and test coverage

The team also agreed that GPS or hardware-style interaction can be explored, but only after core backlog delivery is progressing steadily.

---

## 7. Action Items

Li - Create and organise Sprint 3 issue structure
Zhu - Prepare admin-side issue and dashboard breakdown
Yan - Prepare mobile-side booking and account improvement breakdown
Hou - Define backend support scope for payment, GPS, and discount logic
Cao - Prepare Sprint 3 test checklist and document coverage targets

---

## 8. Next Meeting

Date: 20 April 2026
Purpose: Sprint 3 Mid-Sprint Review

---

# Sprint 3 Mid-Sprint Review Meeting

* Date: 20 April 2026
* Time: 15:00 - 16:00
* Location: Online
* Meeting Type: Sprint 3 Mid-Sprint Review

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer / Web Admin)
* Hou (Backend Developer)
* Yan (Mobile Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review Sprint 3 progress after task decomposition
2. Check whether the team is still aligned with backlog priorities
3. Identify risks caused by over-scoping or integration dependencies
4. Refine the remaining Sprint 3 work into clearer deliverable packages

---

## 3. Progress Review

The team reviewed the Sprint 3 issue planning and confirmed that work had been broken down more clearly across admin, mobile, backend, testing, and coordination.

### Current progress

- Sprint 3 work is now organised by clearer responsibility areas
- admin-side and mobile-side tasks have been separated instead of being mixed into one large scope
- backend support work has been aligned with both client-facing and management-facing updates
- testing and documentation work has been kept active as a parallel stream rather than postponed

---

## 4. Main Discussion Points

### Scope control

The team recognised that Sprint 3 contains many attractive extension ideas, including live GPS interaction, telemetry, richer visuals, and more realistic business rules.

The agreed decision was:

- assessed backlog items must come first
- stretch features should only continue if core work remains on schedule

### Admin vs mobile balance

There was discussion about whether effort should focus more on web admin or on mobile interaction.

The team agreed to keep both directions, but with clearer roles:

- admin side focuses on management completion and visualisation
- mobile side focuses on booking, return, payment, and usability
- backend provides shared logic and integration support

### Teacher feedback alignment

The team reviewed teacher expectations and agreed to pay closer attention to:

- clearer management-side functionality
- more realistic booking and payment flow
- issue handling and fault classification
- stronger testing evidence

---

## 5. Refined Sprint 3 Priorities

After discussion, the team confirmed the following practical order of priority:

1. payment, booking completion, and backend support
2. admin analytics, English UI, and issue handling
3. mobile booking, return, account, and accessibility improvements
4. testing, documentation, and regression verification
5. GPS / telemetry extension only if time allows

---

## 6. Risk Review

The team identified the following risks:

- backend changes may block both admin and mobile integration
- too many UI improvements may consume time without delivering backlog marks
- GPS or hardware simulation may become a distraction from assessed work

Mitigation agreed:

- keep issues smaller and more trackable
- prioritise backlog-linked features first
- treat telemetry and richer visual effects as optional extension work

---

## 7. Action Items

Li - Continue Sprint tracking and prepare next review materials
Zhu - Continue admin English UI, data visualisation, and issue-management work
Yan - Continue mobile booking, payment, return, and account-related work
Hou - Continue backend payment, discount, GPS, battery, and concurrency logic support
Cao - Update test progress, regression tracking, and Sprint 3 documentation evidence

---

## 8. Next Steps

- Continue Sprint 3 implementation based on refined issue scope
- Keep backlog completion as the main decision criterion
- Review extension feasibility only after core functionality is stable

---

# Sprint 3 Review and Sprint 4 Planning Meeting

* Date: 26 April 2026
* Time: 15:00 - 16:00
* Location: Online
* Meeting Type: Sprint 3 Review & Sprint 4 Planning

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer / Web Admin)
* Hou (Backend Developer)
* Yan (Mobile Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review Sprint 3 progress and unfinished items
2. Identify the causes of delayed integration work
3. Clarify the remaining collaboration work between frontend and backend
4. Define Sprint 4 priorities, order of implementation, and role allocation

---

## 3. Sprint 3 Review

The team confirmed that Sprint 3 made visible progress on admin expansion, mobile-side feature planning, and backend support work, but several planned functions remain incomplete or not fully integrated.

### Main unfinished items

- GPS positioning and real-time location update flow
- battery status logic and battery display
- QR-code scan and unlock workflow
- issue / fault reporting and management handling
- some payment-related and booking-status-related integration
- remaining frontend-backend field alignment for shared features

The team agreed that these are not isolated tasks. Most of them require coordinated work across backend, mobile, admin web, and testing.

---

## 4. Conflict Identified

The main conflict identified in this meeting was insufficient communication between frontend and backend developers.

The team concluded that:

- communication was not frequent enough for dependent tasks
- some features were discussed in previous meetings but not followed through with a clear implementation sequence
- the team did not always confirm which side should start first and which side should follow
- as a result, some work was left pending because each side waited for the other side or did not know the latest update

This problem was especially visible in GPS, battery, and QR-code related work.

---

## 5. Team Decision

The team agreed that Sprint 4 must prioritise completion of the remaining unfinished work rather than adding new ideas.

The team also agreed on a clearer collaboration rule for shared functions:

1. backend must define the API contract and fields first
2. mobile and admin frontend must implement based on the confirmed contract
3. any request / response field changes must be communicated immediately before merge
4. more frequent short sync discussions must be held during Sprint 4

---

## 6. Sprint 4 Priorities

The following unfinished work was confirmed as the main Sprint 4 focus:

- GPS positioning and telemetry update flow
- battery monitoring and battery-related display
- QR-code scan and unlock interaction
- issue / fault reporting and management workflow
- remaining payment and booking integration issues
- frontend-backend collaboration gaps that blocked Sprint 3 completion

The team also noted that issue reporting and GPS-related work should be treated as required completion work for the next sprint rather than optional extension work.

---

## 7. Agreed Implementation Order

For shared device-related and reporting-related functions, the team agreed on the following order:

1. Hou completes backend API definitions and core logic first
2. Yan implements the mobile-side interaction and data submission
3. Zhu completes the admin-side display, monitoring, and management workflow
4. Cao verifies the full end-to-end scenario and records test evidence
5. Li tracks blockers and ensures dependencies are discussed early

This order applies especially to:

- GPS and battery update features
- QR-code unlock flow
- fault reporting and management handling

---

## 8. Action Items

Li
- create and track Sprint 4 tasks
- organise more frequent progress checks
- update wiki and sprint records

Hou
- finalise backend support for GPS, battery, QR-related workflow, and issue reporting
- provide clear request / response definitions before frontend integration

Yan
- complete mobile-side GPS, QR, booking, return, and payment-related integration
- align mobile pages with confirmed backend fields

Zhu
- complete admin-side issue handling, English UI consistency, and management display
- integrate admin pages with confirmed backend contract

Cao
- verify end-to-end scenarios across backend, admin web, and mobile
- document unresolved bugs and test evidence

---

## 9. Next Steps

- Begin Sprint 4 immediately with unfinished Sprint 3 work as the main priority
- Keep communication more frequent for any feature that depends on both frontend and backend
- Review progress again after the first stage of backend-mobile-admin integration is completed

---

# Sprint 4 Review Meeting

* Date: 9 May 2026
* Time: 15:00 - 16:00
* Location: Online
* Meeting Type: Sprint 4 Review

---

## 1. Attendance

* Li (Scrum Master)
* Zhu (Lead Developer / Web Admin)
* Hou (Backend Developer)
* Yan (Mobile Frontend Developer)
* Cao (Testing & Documentation)

All team members were present.

---

## 2. Meeting Objectives

The objectives of this meeting were:

1. Review Sprint 4 completion status
2. Confirm whether the remaining Sprint 3 integration gaps were resolved
3. Identify any unfinished work before final delivery
4. Align final tasks around release and publishing

---

## 3. Sprint 4 Review Summary

The team reviewed the Sprint 4 outcomes and confirmed that the planned functional work had been completed.

The completed areas discussed in the meeting included:

- GPS-related feature completion
- battery-related feature completion
- QR-code workflow completion
- issue / fault reporting workflow completion
- remaining frontend-backend integration alignment

The team agreed that the project has moved beyond the main implementation phase.

---

## 4. Final Status After Review

After review, the team concluded that:

- all planned functional work is now implemented
- the main remaining tasks are release-related rather than feature-related
- packaging, publishing, and final delivery preparation now become the priority

No major backlog feature was left open after this review.

---

## 5. Remaining Work

The remaining work identified in this meeting was:

- software packaging
- publishing / release-related operation
- final verification evidence and documentation alignment
- final readiness checks for presentation and submission

---

## 6. Team Decision

The team agreed not to open new feature scope after this review.

The final stage should focus on:

1. packaging and publishing
2. final testing and evidence collection
3. documentation consistency
4. delivery readiness

---

## 7. Action Items

Li
- align wiki records and final sprint documentation
- track final release-related tasks

Zhu
- complete software packaging and publishing-related operation
- support final web/admin polish if needed

Hou
- support release verification for backend services
- help confirm final deployment and runtime consistency

Yan
- assist with final mobile-side verification and presentation readiness

Cao
- complete final test evidence collection
- confirm documentation consistency with implemented features

---

## 8. Next Steps

- finish packaging and publishing work
- complete final system verification
- ensure the wiki and supporting documents reflect the final implemented state

---
