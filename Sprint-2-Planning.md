# Sprint 2 Plan

# Sprint 2 Meeting Details
**Meeting Date:** 03/2/2026  
**Meeting Type:** Sprint Planning  
**Location:** Microsoft Teams

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

During this meeting, Team Tracklet reviewed the progress made during Sprint 1 and planned the next development phase. Sprint 2 focuses on implementing **core inventory functionality**, allowing users to manage purchased items within the system.

---

# Sprint 2 Goal

The goal of Sprint 2 is to implement **item inventory management features**, allowing authenticated users to:

- Add purchased items to their inventory
- View stored inventory items
- Edit item details
- Delete item records

This sprint builds on the authentication and system infrastructure created during Sprint 1.

---

# Sprint Capacity

- **Sprint Length:** 4 weeks  
- **Expected effort per student:** ~24 hours  
- **Team Size:** 5 members  
- **Estimated Team Capacity:** ~120 person-hours  

Sprint planning ensured that assigned work does not exceed team capacity.

---

# Sprint 2 User Stories & Tasks

---

## User Story 1: Add Purchased Item
**FR2 – Add Purchased Item (Priority 1)**

> *As a logged-in user, I want to add purchased items so that I can track receipts, returns, and warranties.*

**Related GitHub Issue:**  
`[FR-2] Add Purchased Item`

### Tasks
- Create item input form
- Implement required field validation
- Store item data in Supabase database
- Associate item with authenticated user
- Display confirmation message after creation

---

## User Story 2: View Inventory
**FR8 – View Item Inventory List (Priority 1)**

> *As a user, I want to view all stored items in my inventory.*

**Related GitHub Issue:**  
`[FR-8] View Inventory`

### Tasks
- Retrieve items from Supabase database
- Display inventory list in dashboard
- Show item details (name, store, purchase date)
- Display empty state if no items exist

---

## User Story 3: Edit Item Details
**FR3 – Edit Item Details (Priority 2)**

> *As a user, I want to update item information if I entered something incorrectly.*

**Related GitHub Issue:**  
`[FR-3] Edit Item Details`

### Tasks
- Implement edit button for items
- Populate form with existing item data
- Allow user to update item information
- Save updated item data to database

---

## User Story 4: Delete Item Record
**FR4 – Delete Item Records (Priority 2)**

> *As a user, I want to delete items from my inventory.*

**Related GitHub Issue:**  
`[FR-4] Delete Item Records`

### Tasks
- Add delete button to inventory items
- Display confirmation dialog
- Delete item from Supabase database
- Refresh inventory list after deletion

---

# Sprint 2 Task Ownership

## Yousef Eltobji (Frontend Development)

- Design inventory dashboard interface
- Implement inventory list UI
- Connect UI to Supabase item retrieval
- Implement delete item interaction

---

## Adam Saadeh (Backend Integration)

- Design Supabase database schema for items
- Implement database insert operations
- Implement database delete operations
- Ensure items are linked to authenticated users

---

## Omar Ghabbour (Backend Logic)

- Implement update item functionality
- Handle server actions for item editing
- Implement validation logic

---

## Salem Kalefa (Frontend Development)

- Implement add-item form UI
- Connect form to backend database insert
- Display validation errors and success messages

---

## Kotyba Abuchaar (Quality Assurance / Testing)

- Test item creation functionality
- Verify item editing functionality
- Test deletion flow
- Log bugs and UI issues

---

# Non-Functional Requirements Addressed

The following NFRs will be reinforced during Sprint 2:

### NFR1 – Performance
Efficient database queries for inventory retrieval.

### NFR2 – Security & Privacy
Row Level Security ensures users only access their own items.

### NFR3 – Usability
Clear and intuitive UI for managing inventory.

### NFR4 – Availability
Supabase cloud services ensure consistent data availability.

### NFR5 – Reliability
Error handling implemented for database operations.
