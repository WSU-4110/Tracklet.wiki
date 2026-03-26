# Product Backlog

---

# Overview
This page contains the **Tracklet Product Backlog**, organized by sprint.  
Each backlog item corresponds to a **Functional Requirement (FR)** from the Software Requirements Specification.

Backlog items include:

- Completed items from **Sprint 1**
- Completed items from **Sprint 2**
- Planned items for **Sprint 3**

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
Sprint 2 focused on implementing the **core inventory system and dashboard experience**, enabling full CRUD functionality and backend integration.

Users are able to:

- Add purchased items  
- View stored inventory  
- Edit item details  
- Delete item records  
- Interact with a functional dashboard UI  

---

# Sprint 2 Backlog Items

---

## FR2 – Add Purchased Item
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-2] Add Purchased Item`  
**Status:** Completed (Sprint 2)

**Description:**  
Allow users to add purchased items to their inventory.

**Completed Tasks:**
- Add-item form UI created  
- Required field validation implemented  
- Item saved to Supabase database  
- Linked item to authenticated user  

**Owners:**  
- Frontend: Salem Kalefa  
- Backend: Adam Saadeh  

---

## FR8 – View Item Inventory List
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-8] View Item Inventory List`  
**Status:** Completed (Sprint 2)

**Description:**  
Display all user items in an inventory dashboard.

**Completed Tasks:**
- Dashboard UI created  
- Server helper to fetch user items implemented (FR-8-1)  
- Items displayed dynamically on dashboard  
- Sidebar navigation implemented and improved (FR-8-2, FR-8-3)  
- Empty state handling  

**Owners:**  
- Frontend: Yousef Eltobji  
- Frontend/UI: Kotyba Abuchaar  

---

## FR3 – Edit Item Details
**Priority:** 2  
**Type:** Functional Requirement  
**Related Issue:** `[FR-3] Edit Item Details`  
**Status:** Completed (Sprint 2)

**Description:**  
Allow users to edit previously entered item information.

**Completed Tasks:**
- Edit form implemented  
- Existing data pre-filled  
- Database update logic implemented  
- UI updated after edit  

**Owner:**  
- Backend: Omar Ghabbour  

---

## FR4 – Delete Item Records
**Priority:** 2  
**Type:** Functional Requirement  
**Related Issue:** `[FR-4] Delete Item Records`  
**Status:** Completed (Sprint 2)

**Description:**  
Allow users to delete items from their inventory.

**Completed Tasks:**
- Delete button added to item UI  
- Item deletion logic implemented  
- Database records removed correctly  
- UI refreshed after deletion  

**Owner:**  
- Backend: Adam Saadeh  

---

## FR20 – Store User Data Securely (Schema & RLS)
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-20] Store User Data Securely`  
**Status:** Completed (Sprint 2)

**Description:**  
Ensure all item data is stored securely per user.

**Completed Tasks:**
- Items table schema created  
- Foreign key linked to `auth.users`  
- Row Level Security (RLS) policies implemented  
- Access restricted per authenticated user  

**Owner:**  
- Backend: Adam Saadeh  

---

## FR1 – User Authentication Improvements
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-1] User Authentication / Account Access`  
**Status:** Completed (Sprint 2)

**Description:**  
Enhance authentication flow and user experience.

**Completed Tasks:**
- Login page updated and fixed  
- Signup page enhanced with first/last name fields (FR-1-5)  
- Authentication server actions refactored (FR-1-4)  
- Improved error handling  

**Owners:**  
- Backend: Omar Ghabbour  
- Frontend: Kotyba Abuchaar  

---

# Sprint 3 Goal
Sprint 3 focuses on **feature expansion and product polish**, introducing advanced tracking functionality and improving user experience.

Users will be able to:

- Upload receipts  
- Track return deadlines  
- Track warranty expiration  
- Receive reminders (optional/stretch)  

---

# Sprint 3 Backlog Items

---

## FR5 – Upload Receipt
**Priority:** 1  
**Type:** Functional Requirement  
**Status:** Planned (Sprint 3)

**Description:**  
Allow users to upload and store receipt files.

**Planned Tasks:**
- Integrate Supabase Storage  
- Upload image/PDF files  
- Store file URL in `receipt_url`  
- Display uploaded receipts in UI  

**Owners:**  
- Backend: Adam Saadeh  
- Frontend: Yousef Eltobji  

---

## FR11 – Calculate Return Deadline
**Priority:** 1  
**Type:** Functional Requirement  
**Status:** Planned (Sprint 3)

**Description:**  
Automatically calculate return deadlines for items.

**Planned Tasks:**
- Add return duration field  
- Compute deadline from purchase date  
- Store deadline in database  

**Owner:**  
- Backend: Omar Ghabbour  

---

## FR12 – Display Return Countdown
**Priority:** 1  
**Type:** Functional Requirement  
**Status:** Planned (Sprint 3)

**Description:**  
Display countdown for return deadlines.

**Planned Tasks:**
- Countdown UI component  
- Color indicators (green/yellow/red)  
- Dynamic updates  

**Owner:**  
- Frontend: Yousef Eltobji  

---

## FR13 – Warranty Tracking
**Priority:** 1  
**Type:** Functional Requirement  
**Status:** Planned (Sprint 3)

**Description:**  
Track warranty expiration for items.

**Planned Tasks:**
- Add warranty duration field  
- Calculate expiration date  
- Display warranty status  

**Owner:**  
- Frontend: Kotyba Abuchaar  

---

## FR14 – Notifications (Stretch Goal)
**Priority:** 2  
**Type:** Functional Requirement  
**Status:** Planned (Sprint 3)

**Description:**  
Notify users about upcoming deadlines.

**Planned Tasks:**
- Create notification system  
- Trigger alerts before deadlines  

**Owner:**  
- Backend: Omar Ghabbour  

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
