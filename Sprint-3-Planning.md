# Sprint 3 Plan (UPDATED)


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

---

## Sprint 3 Goal
The goal of Sprint 3 was to expand Tracklet with more advanced features and improve the overall user experience, including:

- Receipt upload and storage
- Receipt scan and auto-fill parsing
- Return deadline tracking
- Warranty tracking
- Dashboard and items page improvements
- Mobile responsiveness and UI polish
- Reminder and notification functionality

---

## What Was Actually Completed

### Receipt Upload and Storage (FR-5)
- Receipt upload implemented using Supabase Storage
- Files uploaded to a `receipts` bucket
- Public file URL stored in `receipt_url`
- Add Item and Edit Item flows support receipt attachment
- Upload Receipt section added to `/items`
- Item cards show receipt viewing behavior
- Receipt replace/remove behavior supported
- Deleting an item removes the file from storage when present
- `updated_at` handling improved when item data changes
- Increased server action body size for uploads

---

### Receipt Scan + Auto-Fill (FR-5)
- Added receipt image parsing flow using OpenAI
- `OPENAI_API_KEY` used as a server-only variable
- Parsing powered by `gpt-4o-mini`
- Add Item form supports camera/photo input with `capture="environment"`
- Added “Read receipt & fill fields” flow
- Parsing targets:
  - item name
  - store
  - purchase date
  - category
  - price
  - return window (days)
  - warranty (months)
- Supported auto-parse file types:
  - JPG
  - PNG
  - WebP

---

### Dashboard / Items Layout Improvements (FR-8)
- Dashboard and Items pages split into separate routes
- `/dashboard` became an overview-only page
- `/items` holds Add Item, full item list, and item edit/delete functionality
- Added shared authenticated app shell under `app/(app)/layout.tsx`
- Shared sidebar now correctly tracks active route state
- Sidebar Upload Receipt link points to `/items#upload-receipt`
- Dashboard overview cards added:
  - Snapshot
  - Upcoming return deadlines
  - Expiring warranties
  - Spending overview
  - Recently added items
- Updated `revalidatePath()` calls for both `/dashboard` and `/items`

---

### Return and Warranty Tracking (FR-11 / FR-14)
- Added Return Window (days) input to Add Item form
- Added Warranty (months) input to Add Item form
- Added same fields to ItemCard edit mode
- Updated `lib/items.ts` to include new fields plus `receipt_url`
- Updated backend fetch query to select new fields
- Updated `addItem` and `updateItem` in `app/actions/items.ts`
- Automatically calculates:
  - return deadline from purchase date + return days
  - warranty expiration from purchase date + warranty months
- Added amber badge for return deadline display
- Added blue badge for warranty expiration display

---

### Return / Warranty Display Improvements (FR-13)
- Return display UI added
- Warranty display UI added
- Fixed bug where deadline visuals were not updating correctly

---

### Reminder / Notification Features (FR-17, FR-18, FR-19)
- Return notification feature completed
- Warranty expiration notification feature completed
- Automated reminders scheduling feature completed

---

### Mobile Responsiveness / UI Polish
- Web app made mobile compatible
- Scaling and layout behavior improved across screen sizes
- Responsive behavior improved for dashboard and inventory views

---

## Sprint 3 Task Ownership

### Yousef Eltobji (Fullstack)
- FR-11-1: Added return and warranty fields with calculated deadline display
- Updated `lib/items.ts`
- Updated `app/actions/items.ts`
- Updated `AddItemForm` and `ItemCard`
- Added return/warranty badges

---

### Kotyba Abuchaar (Fullstack)
- FR-8-4: Split Dashboard and Items pages with shared app layout
- Added shared `app/(app)/layout.tsx`
- Added shared sidebar with active route state
- Made `/dashboard` overview-only
- Moved item management to `/items`
- Added dashboard overview cards
- Updated revalidation for both `/dashboard` and `/items`

---

### Omar Ghabbour (Fullstack)
- FR-5-1: Implemented receipt upload, storage, and auto-fill parsing
- Connected Supabase Storage to item flows
- Added OpenAI-powered parsing support
- Integrated receipt upload UX into `/items`

---

### Adam Saadeh (Frontend / UI)
- Improved mobile responsiveness and scaling across the web app

---

### Salem Kalefa (Frontend / Coordination)
- FR-13-1: Return display
- FR-13-2: Warranty display
- Fixed bug where deadline visuals were not updating
- Supported sprint coordination and issue tracking

---

## Non-Functional Requirements Addressed

- **NFR1 – Performance:** Improved data loading and handling for dashboard, uploads, and parsing flows  
- **NFR2 – Security:** Receipt storage and item data remain tied to authenticated users  
- **NFR3 – Usability:** Better dashboard structure, deadline badges, sidebar behavior, and mobile support  
- **NFR4 – Availability:** Responsive behavior improved across devices and screen sizes  
- **NFR5 – Reliability:** Revalidation, deadline display fixes, and reminder support improved system consistency  

---
