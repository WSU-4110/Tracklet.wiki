# Sprint 1 Plan

_Last updated: 02/02/2026_

---

## Sprint 1 Meeting Details
**Meeting Date:** 02/02/2026  
**Meeting Type:** Sprint Planning  
**Location:** Microsoft Teams

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

All members of **Team Tracklet** met to review the Software Requirements Specification (SRS) and identify the highest-priority backlog items. Sprint 1 focuses on Priority 1 functional requirements needed to establish the system foundation.

---

## Sprint 1 Goal
The goal of Sprint 1 is to establish the **core foundation** of Tracklet by implementing:
- Secure user authentication
- Secure per-user data storage
- Basic item creation and inventory viewing
- Data persistence across sessions

This sprint enables users to log in and begin storing purchased items.

---

## Sprint Capacity
- **Sprint Length:** 4 weeks  
- **Expected effort per student:** ~24 hours  
- **Team Size:** 5 members  
- **Estimated Team Capacity:** ~120 person-hours  

Sprint planning ensured that assigned work does not exceed team capacity.

---

## Sprint 1 User Stories & Tasks

---

### User Story 1: User Authentication  
**FR1 – User Authentication / Account Access (Priority 1)**

> *As a user, I want to create an account and log in securely so that I can access my stored purchases.*

**Related GitHub Issue:**  
- `[FR-1] User Authentication / Account Access`

**Tasks:**
- Create registration page UI  
- Validate registration input fields  
- Connect registration to Supabase Authentication  
- Create login page UI  
- Authenticate user credentials  
- Redirect user after successful login  
- Display error messages on failed login  

---

### User Story 2: Secure User Data Storage  
**FR20 – Store User Data Securely (Priority 1)**

> *As a user, I want my data stored securely so that only I can access my items and receipts.*

**Related GitHub Issue:**  
- `[FR-20] Store User Data Securely`

**Tasks:**
- Configure Supabase database schema  
- Implement Row Level Security (RLS) policies  
- Restrict item access to authenticated users only  
- Verify unauthorized access is blocked  

---

### User Story 3: Data Persistence  
**FR21 – Sync Data Across Sessions (Priority 2)**

> *As a user, I want my data to persist across logins and devices.*

**Related GitHub Issue:**  
- `[FR-21] Sync Data Across Sessions`

**Tasks:**
- Store user items in Supabase  
- Retrieve inventory data on login  
- Verify persistence after logout and re-login  

---

### User Story 4: Add Purchased Item  
**FR2 – Add Purchased Item (Priority 1)**

> *As a logged-in user, I want to add purchased items so that I can begin tracking receipts and deadlines.*

**Related GitHub Issue:**  
- `[FR-2] Add Purchased Item`

**Tasks:**
- Create add-item form UI  
- Validate required fields (item name, store, date)  
- Save item data to Supabase database  
- Display newly added item in inventory list  

---

### User Story 5: View Inventory  
**FR8 – View Item Inventory List (Priority 1)**

> *As a user, I want to view all stored items in my inventory.*

**Related GitHub Issue:**  
- `[FR-8] View Item Inventory List`

**Tasks:**
- Create inventory list UI  
- Fetch user items from database  
- Display empty state when no items exist  

---

## Sprint 1 Task Ownership

### Yousef Eltobji (Front-End)
- Registration page UI (FR1)  
- Login page UI (FR1)  
- Add purchased item form UI (FR2)  
- Inventory list UI (FR8)  
- Tailwind CSS styling for core pages  

---

### Kotyba Abuchaar (Back-End)
- Supabase authentication setup  
- Database schema for items  
- Row Level Security configuration  
- Backend logic for saving and retrieving items  

---

### Omar Ghabbour (UI/UX)
- Wireframes for login, register, add-item, and inventory pages  
- User flow validation  
- UX feedback for form errors  

---

### Salem Kalefa (Project Manager)
- Sprint coordination  
- Backlog prioritization  
- GitHub issues and milestones management  
- Provide help when need

---

### Adam Saadeh (Quality Assurance)
- Test authentication flows  
- Validate item creation and inventory display  
- Log bugs and usability issues  

---

## Non-Functional Requirements Addressed
The following NFRs are enforced during Sprint 1:
- **NFR1 – Performance**
- **NFR2 – Security & Privacy**
- **NFR3 – Usability**
- **NFR4 – Availability**
- **NFR5 – Reliability**

---

## Notes
- No commits are made directly to `main`  
- Branch naming: `sprint_1/issue_x_your_name`  
- All pull requests require at least one peer review

---

