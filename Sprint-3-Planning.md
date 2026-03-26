## Sprint 3 Goal
The goal of Sprint 3 is to **enhance core features and introduce advanced functionality**, including:

- Receipt upload system  
- Return tracking and countdown  
- Warranty tracking  
- UI/UX improvements  
- Performance optimization  

---
## Sprint 3 Meeting Details
**Meeting Date:** 03/23/2026
**Meeting Type:** Sprint Planning & Review  
**Location:** Microsoft Teams  

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

## Sprint 3 User Stories & Tasks

---

### FR-5 – Upload Receipt
> *As a user, I want to upload receipts so I can store proof of purchase.*

**Tasks:**
- Integrate Supabase Storage  
- Upload image/PDF files  
- Store file URL in database (`receipt_url`)  
- Display uploaded receipt in UI  

---

### FR-11 – Calculate Return Deadline
> *As a user, I want the system to calculate return deadlines.*

**Tasks:**
- Add return policy duration field  
- Compute return deadline automatically  
- Store deadline in database  

---

### FR-12 – Display Return Countdown
> *As a user, I want to see how many days are left to return an item.*

**Tasks:**
- Countdown UI component  
- Color indicators (green/yellow/red)  
- Dynamic updates  

---

### FR-13 – Warranty Tracking
> *As a user, I want to track warranty expiration.*

**Tasks:**
- Add warranty duration field  
- Calculate expiration date  
- Display warranty status  

---

### FR-14 – Notifications (Stretch Goal)
> *As a user, I want reminders before deadlines.*

**Tasks:**
- Basic notification system  
- Trigger alerts for deadlines  

---

### UI/UX Improvements
- Improve dashboard responsiveness  
- Add loading states  
- Improve mobile experience  
- Polish animations and transitions  

---

## Sprint 3 Task Ownership (Suggested)

### Yousef Eltobji
- Receipt upload integration  
- Return countdown UI  

### Kotyba Abuchaar
- UI/UX improvements  
- Forms for warranty + return inputs  

### Omar Ghabbour
- Backend logic for deadlines & calculations  

### Adam Saadeh
- Storage setup + validation  
- Testing upload + delete flows  

### Salem Kalefa
- Sprint tracking  
- Issue organization  
- Documentation  
- Receipt upload integration (With Yousef)

---

## Sprint 3 Capacity

- **Sprint Length:** 4 weeks  
- **Team Capacity:** ~120 hours  

---

## Sprint 3 Success Criteria

- Users can upload receipts  
- Return countdown is visible  
- Warranty tracking works  
- UI feels complete and polished  

---

## Big Picture

After Sprint 3, Tracklet will have:

- Full CRUD system  
- Secure database  
- Dashboard UI  
- Receipt storage  
- Return + warranty tracking  
