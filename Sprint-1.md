# Sprint 1 Plan

_Last updated: 02/19/2026_

---

# Sprint 1 Meeting Details
**Meeting Date:** 02/02/2026  
**Meeting Type:** Sprint Planning  
**Location:** Microsoft Teams

**Participants:**  
- Salem Kalefa  
- Omar Ghabbour  
- Yousef Eltobji  
- Kotyba Abuchaar  
- Adam Saadeh  

All members of **Team Tracklet** met to review the Software Requirements Specification (SRS) and identify the highest-priority backlog items. Sprint 1 focuses on establishing the **initial system foundation**, including authentication setup, project infrastructure, and the landing page.

---

# Sprint 1 Goal
The goal of Sprint 1 is to establish the **technical and UI foundation** of Tracklet by implementing:

- Supabase project integration
- Authentication system setup
- Landing page and basic UI
- Registration and login page structure
- Project environment configuration
- Initial GitHub workflow and branching structure

This sprint prepares the application for **future development of item management and receipt tracking features**.

---

# Sprint Capacity
- **Sprint Length:** 4 weeks  
- **Expected effort per student:** ~24 hours  
- **Team Size:** 5 members  
- **Estimated Team Capacity:** ~120 person-hours  

Sprint planning ensured that assigned work does not exceed team capacity.

---

# Sprint 1 User Stories & Tasks

---

## User Story 1: User Authentication  
**FR1 – User Authentication / Account Access (Priority 1)**

> *As a user, I want to create an account and log in securely so that I can access my stored purchases.*

**Related GitHub Issue:**  
`[FR-1] User Authentication / Account Access`

### Completed / In Progress Tasks
- Create registration page UI  
- Create login page UI  
- Implement Supabase authentication integration  
- Configure authentication environment variables  
- Implement logout functionality  
- Display authentication state in navigation bar  

Authentication logic is currently being implemented using **Supabase Auth with Next.js server actions**.

---

## User Story 2: Secure User Data Storage  
**FR20 – Store User Data Securely (Priority 1)**

> *As a user, I want my data stored securely so that only I can access my items and receipts.*

**Related GitHub Issue:**  
`[FR-20] Store User Data Securely`

### Completed Tasks
- Supabase project configured  
- Supabase client installed (`@supabase/supabase-js`)  
- Environment variables configured (`.env.local`)  
- Initial Supabase client setup implemented in the project  

Future tasks such as **database schema design and Row Level Security policies** will continue in later sprints.

---

## User Story 3: Landing Page
**FR-LP – Landing Page Interface**

> *As a visitor, I want to see a clear landing page that explains the Tracklet system and allows me to register or sign in.*

**Related GitHub Issue:**  
`[FR-LP] Landing Page`

### Completed Tasks
- Create landing page layout  
- Implement navigation bar with authentication state  
- Create hero section explaining Tracklet  
- Implement features section  
- Implement product preview section  
- Implement FAQ section  
- Implement footer navigation  

The landing page provides users with a **clear introduction to the system and access to authentication pages**.

---

# Sprint 1 Task Ownership

## Yousef Eltobji (Frontend / Integration)

- Designed and implemented **Tracklet landing page**
- Implemented navigation bar with authentication state
- Integrated Supabase client into project
- Configured `.env.local` environment variables
- Implemented logout functionality
- Organized GitHub issues and branch structure
- Contributed to project documentation and sprint planning

---

## Adam Saadeh (Backend Setup)

- Completed **FR-20-2 Supabase client setup**
- Installed and configured Supabase SDK
- Assisted with project environment configuration

---

## Omar Ghabbour (Authentication Integration)

- Implementing **authentication logic**
- Working on Supabase Auth integration
- Developing `auth.ts` logic for login and session management

---

## Salem Kalefa (Authentication UI)

- Implementing **login page interface**
- Connecting login UI to authentication logic
- Assisting with authentication flow testing

---

## Kotyba Abuchaar (Registration UI)

- Implementing **user registration page**
- Designing signup form UI
- Integrating registration with authentication backend

---

# Non-Functional Requirements Addressed

The following NFRs are addressed during Sprint 1:

### NFR1 – Performance
Efficient frontend rendering and optimized client requests.

### NFR2 – Security & Privacy
User authentication handled through Supabase secure authentication services.

### NFR3 – Usability
Responsive UI design using Tailwind CSS and clear navigation structure.

### NFR4 – Availability
Cloud backend infrastructure through Supabase ensures reliable access.

### NFR5 – Reliability
Error handling and authentication validation implemented within login flows.

---

# Notes

- No commits are made directly to `main`
- Branch naming convention:  
  `Spring-#/ISSUE/BACKEND-INITIALS`  
  `Spring-#/ISSUE/FRONTEND-INITIALS`
- All pull requests require **at least one peer review**
- GitHub issues are used to track all sprint tasks