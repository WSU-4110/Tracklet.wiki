# Sprint 2 Plan (UPDATED)

_Last updated: 03/26/2026_

---

## Sprint 2 Meeting Details
**Meeting Date:** 03/06/2026
**Meeting Type:** Sprint Planning & Review  
**Location:** Microsoft Teams  

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

---

## Sprint 2 Goal
The goal of Sprint 2 was to **build the core user workflow and dashboard experience**, including:

- Fully functional dashboard UI  
- Item CRUD operations (add, edit, delete, view)  
- Database schema and security setup  
- Authentication improvements  
- Integration between frontend and Supabase backend  

---

## What Was Actually Completed 

### Authentication Improvements (FR-1)
- Login page updated and fixed  
- Registration page enhanced with **first name and last name fields**  
- Server actions for authentication refactored  
- Error handling improved  

---

### Database & Security (FR-20)
- Supabase **items table created**
- Schema includes:
  - id (UUID)
  - user_id (linked to auth.users)
  - name, store, purchase_date
  - category, price, receipt_url
  - timestamps
- **Row Level Security (RLS)** policies implemented:
  - Users can only access their own data

---

### Dashboard & UI (FR-8)
- Initial dashboard page created  
- Sidebar navigation implemented:
  - Collapsed by default  
  - Expands on hover  
  - Fixed alignment and sizing issues  
- Item list integrated into dashboard  

---

### Item Functionality (FR-2, FR-3, FR-4)
- Add item form working  
- Edit item functionality implemented  
- Delete item functionality implemented  
- UI updated dynamically after actions  

---

### 🔗 Backend Integration
- Server helper created to fetch user items  
- Connected Supabase data to frontend  
- Data loads properly after login  

---

## Sprint 2 Task Ownership

### Yousef Eltobji (Fullstack)
- Dashboard UI (FR-8-2)
- Sidebar navigation improvements (FR-8-3)
- Item fetching helper integration (FR-8-1)
- Supabase schema + RLS implementation (FR-20-2)

---

### Kotyba Abuchaar (Frontend / Backend)
- Signup page enhancements (FR-1-5)
- Authentication UI improvements  

---

### Omar Ghabbour (Backend)
- Authentication server actions refactor (FR-1-4)

---

### Adam Saadeh (Backend / Database)
- Database provisioning (FR-20-1)
- Delete item functionality (FR-4)

---

### Salem Kalefa (Project Manager)
- Issue tracking and sprint coordination  
- GitHub management and support  

---

## Non-Functional Requirements Addressed

- **NFR1 – Performance:** Efficient data fetching and UI updates  
- **NFR2 – Security:** RLS + Supabase auth integration  
- **NFR3 – Usability:** Improved dashboard and navigation  
- **NFR4 – Availability:** Stable deployment locally  
- **NFR5 – Reliability:** CRUD operations working consistently  

---

## Notes

- All work completed through **feature branches + PR reviews**
- No direct commits to `main`
- Sprint 2 successfully delivered **core product functionality**

---