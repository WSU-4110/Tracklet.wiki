# Product Backlog

---

# Overview
This page contains the **Tracklet Product Backlog**, organized by sprint.  
Each backlog item corresponds to a **Functional Requirement (FR)** from the Software Requirements Specification.

Backlog items include:

- Completed items from **Sprint 1**
- In-progress items
- Planned items for **Sprint 2**

---

# Sprint 1 Goal
Sprint 1 focused on building the **core application foundation**, including:

- Supabase project integration
- Authentication infrastructure
- Landing page interface
- Registration and login pages
- Project environment configuration

---

# Sprint 1 Backlog Items

---

## FR1 – User Authentication / Account Access
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-1] User Authentication / Account Access`  
**Status:** In Progress

**Description:**  
Allow users to register and log in securely to access their stored purchase data.

**Completed Tasks:**
- Authentication architecture design
- Supabase authentication integration
- Environment variable configuration
- Logout functionality
- Authentication state displayed in navbar

**Remaining Tasks:**
- Registration validation
- Login error handling
- Redirect after login

**Owners:**  
- Backend: Omar Ghabbour  
- Frontend: Salem Kalefa  

---

## FR20 – Store User Data Securely
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-20] Store User Data Securely`  
**Status:** Completed (Sprint 1)

**Description:**  
Ensure all item and receipt data is stored securely and isolated per user.

**Completed Tasks:**
- Supabase project setup
- Supabase client installation (`@supabase/supabase-js`)
- `.env.local` configuration
- Initial Supabase client integration

**Owner:**  
- Adam Saadeh  

---

## FR-LP – Landing Page
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-LP] Landing Page`  
**Status:** Completed (Sprint 1)

**Description:**  
Provide a public landing page explaining Tracklet and allowing users to navigate to authentication pages.

**Completed Tasks:**
- Landing page layout
- Navigation bar with authentication state
- Hero section introduction
- Features section
- Product preview section
- FAQ section
- Footer navigation

**Owner:**  
- Frontend: Yousef Eltobji  

---

# Sprint 2 Goal
Sprint 2 focuses on implementing **core inventory functionality**, allowing users to manage purchased items.

Users will be able to:

- Add purchased items
- View stored inventory
- Edit item details
- Delete item records

---

# Sprint 2 Backlog Items

---

## FR2 – Add Purchased Item
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-2] Add Purchased Item`  
**Status:** Planned (Sprint 2)

**Description:**  
Allow users to add purchased items to their inventory.

**Planned Tasks:**
- Create add-item form UI
- Validate required fields
- Save item data to Supabase
- Link item to authenticated user

**Owners:**  
- Frontend: Salem Kalefa  
- Backend: Adam Saadeh  

---

## FR8 – View Item Inventory List
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-8] View Item Inventory List`  
**Status:** Planned (Sprint 2)

**Description:**  
Display all user items in an inventory dashboard.

**Planned Tasks:**
- Retrieve items from database
- Display item list UI
- Handle empty inventory state

**Owner:**  
- Frontend: Yousef Eltobji, Kotyba Abuchaar

---

## FR3 – Edit Item Details
**Priority:** 2  
**Type:** Functional Requirement  
**Related Issue:** `[FR-3] Edit Item Details`  
**Status:** Planned (Sprint 2)

**Description:**  
Allow users to edit previously entered item information.

**Planned Tasks:**
- Implement edit item form
- Populate form with existing data
- Update database records

**Owner:**  
- Backend: Omar Ghabbour  

---

## FR4 – Delete Item Records
**Priority:** 2  
**Type:** Functional Requirement  
**Related Issue:** `[FR-4] Delete Item Records`  
**Status:** Planned (Sprint 2)

**Description:**  
Allow users to delete items from their inventory.

**Planned Tasks:**
- Add delete button to item list
- Display confirmation dialog
- Remove item from database
- Refresh inventory after deletion

**Owner:**  
- Frontend: Yousef Eltobji  
- Backend: Adam Saadeh  

---

# Non-Functional Requirements

The following Non-Functional Requirements apply across all backlog items:

### NFR1 – Performance
Pages must load quickly and database queries must be efficient.

### NFR2 – Security & Privacy
All user data must be protected through authentication and database access controls.

### NFR3 – Usability
User interactions should be simple, intuitive, and responsive.

### NFR4 – Availability
The system must remain accessible across modern browsers and devices.

### NFR5 – Reliability
The application must handle errors gracefully and prevent data loss.
