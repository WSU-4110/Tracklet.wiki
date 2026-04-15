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