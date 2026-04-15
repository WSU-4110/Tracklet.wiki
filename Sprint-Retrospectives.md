# Sprint 1 Retrospective
---

## Meeting Details
**Meeting Type:** Sprint Retrospective  
**Location:** Microsoft Teams  

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

The team met after Sprint 1 to reflect on what went well, what challenges came up, and what should be improved moving forward.

---

## Sprint 1 Goal
The goal of Sprint 1 was to establish the **technical and UI foundation** of Tracklet, including:

- Supabase project integration
- Authentication system setup
- Landing page and basic UI
- Registration and login page structure
- Project environment configuration
- Initial GitHub workflow and branching structure

---

## What Went Well

### Foundation was established
Sprint 1 successfully created the starting point for the whole project. The team was able to:
- set up the Supabase project
- configure environment variables
- connect the app to Supabase
- build the first usable frontend pages

### Landing page was completed
The landing page gave the project a professional starting point and clearly explained the purpose of Tracklet.

### Initial authentication work was started
The login, register, and logout flow was set up, and the app started handling authentication state correctly.

### GitHub structure was created
The team established:
- issues
- sprint planning pages
- branch naming rules
- backlog organization

This helped later sprint work stay more organized.

---

## What Did Not Go Well

### Authentication was not fully finished
Although the auth foundation was started, some pieces were still incomplete by the end of Sprint 1, such as:
- full registration validation
- login error handling
- polished redirect behavior

### Some responsibilities were still shifting
At this stage, some team roles and ownership were still settling, so not all work was fully balanced yet.

### Documentation needed more frequent updates
Some sprint information and issue ownership became clearer only later, which means the Wiki and planning docs could have been updated more often during the sprint.

---

## What We Learned

- Setting up the foundation early makes later sprints much easier.
- Clear GitHub issue structure is very important in a team project.
- Authentication work touches many parts of the app, so it needs careful coordination.
- Even small frontend tasks take time when the whole project structure is still being built.

---

## Team Contributions Summary

### Yousef Eltobji
- Designed and implemented the landing page
- Implemented navbar auth state
- Integrated Supabase client
- Configured environment variables
- Helped organize sprint planning and GitHub workflow

### Adam Saadeh
- Helped with Supabase client setup
- Assisted with backend environment configuration

### Omar Ghabbour
- Worked on authentication logic
- Started Supabase Auth integration
- Worked on `auth.ts`

### Salem Kalefa
- Worked on login page UI
- Helped connect login page to auth flow

### Kotyba Abuchaar
- Worked on signup page UI
- Helped with registration-related frontend work

---

## What We Should Improve for Sprint 2

### 1. Better progress tracking
The team should update issues and Wiki pages more consistently while work is happening.

### 2. Clearer ownership
Each issue should have a clearly assigned owner from the start so tasks do not overlap.

### 3. Finish integration earlier
Instead of waiting until the end of the sprint, frontend and backend pieces should be connected earlier.

### 4. More regular communication
Frequent team updates during the sprint would help avoid confusion.

---

## Action Items for Sprint 2

- finish authentication improvements
- build item CRUD functionality
- create the items table and security rules
- connect dashboard UI with real backend data
- keep GitHub and Wiki more up to date during the sprint

---

## Overall Sprint Rating
**Sprint 1 Rating: 8 / 10**

Sprint 1 was a good starting sprint. The team successfully built the project foundation and prepared Tracklet for real feature development in Sprint 2.

# Sprint 2 Retrospective

---

## Meeting Details
**Meeting Type:** Sprint Retrospective  
**Location:** Microsoft Teams  

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

The team met after Sprint 2 to review completed work, reflect on challenges, and identify improvements for Sprint 3.

---

## Sprint 2 Goal
The goal of Sprint 2 was to **build the core user workflow and dashboard experience**, including:

- fully functional dashboard UI
- item CRUD operations
- database schema and security setup
- authentication improvements
- integration between frontend and Supabase backend

---

## What Went Well

### Core product functionality was delivered
Sprint 2 was the first sprint where Tracklet began to feel like a real usable application. The team completed:
- add item
- edit item
- delete item
- dashboard page
- backend item fetching
- secure schema and RLS policies

### Dashboard experience improved a lot
The team successfully moved from a mostly static frontend to a working signed-in dashboard experience with real user data.

### Database and security were implemented
The items table and Row Level Security policies were an important milestone because they made data ownership secure and allowed the item system to work properly per user.

### Authentication flow was improved
The login and registration experience became more complete, and the signup flow was improved with first and last name support.

---

## What Did Not Go Well

### Some sprint ownership was still a little unclear
Even though task assignments improved, there were still times where issue ownership or contribution tracking had to be clarified after the work was done.

### Integration created extra debugging work
Once frontend and backend were connected more deeply, the team had to spend more time fixing issues related to:
- auth flow
- dashboard rendering
- item revalidation
- data consistency after add/edit/delete

### Documentation lagged behind implementation
The actual implementation moved faster than the Wiki in some cases, so sprint pages had to be updated later to reflect the final work accurately.

---

## What We Learned

- CRUD functionality requires both frontend polish and backend reliability.
- RLS and schema design are critical when using Supabase for per-user data.
- Revalidation paths need to be planned carefully when multiple pages depend on the same data.
- Dashboard design and usability improve a lot when real backend data is connected early.

---

## Team Contributions Summary

### Yousef Eltobji
- Worked on dashboard UI
- Worked on sidebar navigation improvements
- Integrated item fetching helper
- Implemented Supabase schema and RLS related work

### Kotyba Abuchaar
- Improved signup page
- Helped with authentication UI improvements

### Omar Ghabbour
- Refactored authentication server actions
- Improved backend auth structure

### Adam Saadeh
- Provisioned the database
- Completed delete item functionality
- Supported backend item/security work

### Salem Kalefa
- Coordinated sprint tracking and issue management
- Supported project organization and workflow

---

## What We Should Improve for Sprint 3

### 1. Keep sprint docs current
The backlog and sprint pages should be updated continuously, not only after features are already complete.

### 2. Test earlier
As soon as a feature is connected end-to-end, the team should test it before moving on.

### 3. Break tasks into smaller sub-issues
Sprint 2 showed that smaller issues make ownership and contribution tracking easier.

### 4. Improve coordination on integration-heavy work
When one task depends on multiple people, the team should communicate more often so work fits together smoothly.

---

## Action Items for Sprint 3

- add receipt upload and storage
- implement return deadline and warranty tracking
- polish dashboard and item flows
- improve mobile/responsive behavior
- strengthen issue tracking and sprint documentation

---

## Overall Sprint Rating
**Sprint 2 Rating: 8.5 / 10**

Sprint 2 was productive and important because it delivered the main inventory functionality and made Tracklet feel like a working product. The biggest improvement for the next sprint is keeping documentation and coordination as strong as the coding progress.

---

# Sprint 3 Retrospective
---
## Meeting Details
**Meeting Type:** Sprint Retrospective  
**Location:** Microsoft Teams  
**Date:** 4/15/2026

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

The team met after Sprint 3 to reflect on what went well, what challenges came up, and what should be improved for the next sprint and final project polish.

---

## Sprint 3 Goal
The goal of Sprint 3 was to expand Tracklet with more advanced features and improve the overall user experience.

Main focus areas:
- Receipt upload and storage
- Receipt auto-fill parsing
- Return deadline tracking
- Warranty tracking
- Dashboard and items page improvements
- Reminder-related functionality
- UI polish and bug fixes

---

## What Went Well

### Feature Expansion
Sprint 3 added several important user-facing features that made Tracklet much closer to a complete MVP:
- receipt upload and storage
- receipt parsing and auto-fill
- return deadline calculation and display
- warranty expiration calculation and display
- dashboard overview improvements

### Better App Structure
The dashboard/items split made the signed-in experience cleaner:
- `/dashboard` became a focused overview page
- `/items` became the main inventory management page
- the shared app shell improved consistency

### UI Improvements
The user experience improved because:
- badges clearly show return and warranty information
- sidebar navigation became more polished
- mobile/responsive behavior improved
- dashboard cards gave better visibility into user data

### Backend Progress
The backend now supports:
- receipt storage in Supabase
- automatic deadline calculations
- storage cleanup when items are deleted
- item-to-receipt linking
- reminder-related functionality

---

## What Did Not Go Well

### Complexity Increased
As more features were added, the project became harder to manage.  
There were more moving parts between:
- frontend UI
- server actions
- Supabase database
- Supabase storage
- receipt parsing
- reminder logic

This made debugging and testing more difficult.

### Coordination Could Be Better
At times, task ownership and progress updates were not always communicated clearly enough, which caused some confusion about:
- who was responsible for which issue
- when issues were actually completed
- how backlog and sprint pages should be updated

### Bugs Appeared During Feature Integration
Some bugs appeared while integrating new features, such as:
- deadline visuals not updating correctly
- cookie handling issues in Next.js App Router
- path revalidation needing updates after data changes

These were resolved, but they slowed progress.

---

## What We Learned

- Splitting large features into smaller sub-issues makes sprint work easier to manage.
- Updating the Wiki and GitHub issues regularly helps avoid confusion later.
- Backend and frontend integration should be tested earlier, not only at the end.
- Shared layouts and route structure make the app easier to scale.
- Small UI details matter a lot for usability.

---

## Team Contributions Summary

### Yousef Eltobji
- Added return and warranty fields
- Updated backend logic for deadline calculation
- Updated `AddItemForm` and `ItemCard`
- Added badges for deadline and warranty display

### Kotyba Abuchaar
- Split dashboard and items pages
- Added shared app shell and sidebar
- Improved signed-in route structure
- Added dashboard overview sections

### Omar Ghabbour
- Implemented receipt upload, storage, and auto-fill parsing
- Connected OpenAI receipt parsing flow
- Integrated file upload behavior with items

### Adam Saadeh
- Improved mobile responsiveness and scaling across the web app
- Helped ensure the UI worked better on smaller devices

### Salem Kalefa
- Implemented return/warranty display improvements
- Fixed deadline visual update bugs
- Supported coordination and sprint tracking

---

## What We Should Improve Next

### 1. Better Communication
Team members should give more frequent updates during the sprint so issue ownership and progress stay clear.

### 2. Better Testing
We should test feature integration earlier and more often, especially when backend and frontend changes depend on each other.

### 3. More Frequent Wiki Updates
Instead of updating backlog and sprint pages later, we should update them continuously during the sprint.

### 4. Cleaner Task Breakdown
Some tasks were still broad. Breaking work into even smaller GitHub issues would improve tracking and make peer reviews easier.

---

## Action Items for the Next Sprint / Final Polish

- test receipt upload and parsing more thoroughly
- verify reminder-related features across all item states
- improve final polish on responsive UI
- review all issue documentation and team contributions
- prepare for final presentation and demo

---

## Overall Sprint Rating
**Sprint 3 Rating: 8.5 / 10**

Sprint 3 was productive and added major features to Tracklet. The project became much more complete, but the team should improve communication, documentation, and integration testing moving forward.