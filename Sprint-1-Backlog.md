# Sprint 1 Backlog

---

## Sprint 1 Overview
This page contains the **Sprint 1 Backlog** for **Team Tracklet**.  
Sprint 1 focuses on implementing the **core foundation** of the Tracklet web application, based on Priority 1 requirements from the Software Requirements Specification.

All backlog items listed below have been selected during Sprint 1 planning.

---

## Sprint 1 Goal
Establish the foundational functionality of Tracklet by enabling:
- Secure user authentication
- Secure per user data storage
- Basic item creation and inventory viewing
- Data persistence across sessions


---

## Sprint 1 Backlog Items (User Stories)

---

### FR1 – User Authentication / Account Access
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-1] User Authentication / Account Access`

**Description:**  
Allow users to register and log in securely to access their stored purchase data.

**Planned Tasks:**
- Registration page UI  
- Input validation for registration  
- Supabase authentication integration  
- Login page UI  
- Login error handling and redirects  

**Owner(s):**  
- Frontend: Yousef Eltobji  
- Backend: Kotyba Abuchaar  

---

### FR20 – Store User Data Securely
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-20] Store User Data Securely`

**Description:**  
Ensure all item and receipt data is stored securely and isolated per user.

**Planned Tasks:**
- Database schema setup  
- Supabase Row Level Security (RLS) policies  
- Access control validation  

**Owner(s):**  
- Backend: Kotyba Abuchaar  

---

### FR21 – Sync Data Across Sessions
**Priority:** 2  
**Type:** Functional Requirement  
**Related Issue:** `[FR-21] Sync Data Across Sessions`

**Description:**  
Ensure user data persists across logins and devices.

**Planned Tasks:**
- Persist user items in database  
- Fetch data on user login  
- Validate persistence after logout  

**Owner(s):**  
- Backend: Kotyba Abuchaar  
- Frontend: Yousef Eltobji  

---

### FR2 – Add Purchased Item
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-2] Add Purchased Item`

**Description:**  
Allow users to add purchased items to their inventory.

**Planned Tasks:**
- Add-item form UI  
- Required field validation  
- Save item to database  
- Display item in inventory  

**Owner(s):**  
- Frontend: Yousef Eltobji  
- Backend: Kotyba Abuchaar  

---

### FR8 – View Item Inventory List
**Priority:** 1  
**Type:** Functional Requirement  
**Related Issue:** `[FR-8] View Item Inventory List`

**Description:**  
Display all user items in a searchable inventory list.

**Planned Tasks:**
- Inventory list UI  
- Fetch items from database  
- Empty state handling  

**Owner(s):**  
- Frontend: Yousef Eltobji  

---

## Non-Functional Requirements Enforced in Sprint 1

The following Non-Functional Requirements apply to all Sprint 1 backlog items:

- **NFR1 – Performance**  
  Pages must load quickly and respond without noticeable delay.

- **NFR2 – Security & Privacy**  
  All data must be protected through authentication and access controls.

- **NFR3 – Usability**  
  Core flows must be simple and intuitive.

- **NFR4 – Availability**  
  Application must function across modern browsers and devices.

- **NFR5 – Reliability**  
  System must prevent data loss and handle errors gracefully.
