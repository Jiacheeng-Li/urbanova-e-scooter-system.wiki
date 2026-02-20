# Meetings & Attendance

## Meeting Record Template

| Date | Meeting Type | Attendees | Key Decisions | Action Items |
|------|--------------|-----------|---------------|--------------|
| 17 Feb 2026 | Sprint Planning | Li, Zhu, Hou, Yan, Cao | Confirmed tech stack (Spring Boot + MySQL + Vue3); Selected Sprint 1 backlog (ID1, ID4, ID5, ID12); Adopted feature branch workflow; Appointed Zhu as merge lead | Zhu: Setup project; Hou: Start ID1 API; Yan: Design UI; Cao: Draft testing strategy; Li: Create milestone & issues |

---

# Sprint 1 – Planning Meeting

* Date: 20 February 2026
* Time: 15:00 – 16:00
* Location: Online (Microsoft Teams)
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

Date: 25 February 2026
Purpose: Progress review and integration discussion