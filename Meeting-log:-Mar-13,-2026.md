# Meeting Log — Mar 13, 2026 — Auth + Sessions Integrated

**Date:** March 13, 2026  
**Platform:** Discord (Voice)  
**Length:** 9:00 PM – 9:20 PM  

---

## Outcomes
- Completed React foundation and routing skeleton (Login/Topics/Detail/Create routes).
- Enabled backend integration for React:
  - CORS configured for `http://localhost:5173`
  - Session cookies validated (cookie persisted across requests)
- Implemented core authentication endpoints:
  - Register
  - Login + `/auth/me`
  - Logout
  - `requireAuth` middleware validated with protected endpoint test

---

## Decisions
- **Roles field:** `users.role` will be `ENUM('user','admin')` with default `user`.
- **Admin behavior:** admin will have bypass permissions for managing content (owner/admin rule).
- **Soft-delete approach:** reads will filter `deleted_at IS NULL` starting now (M3).

---

## M3 Tasks Progress Summary
- **Completed for M3 (Done / In Review):**
  - #45 React init + #46 routing skeleton
  - #47 CORS + sessions
  - #48 Register (role ready) + #49 Login + `/auth/me`
  - #50 Logout + #51 auth middleware

---

## Next Steps
- Implement Topics API next:
  - List topics (public)
  - Topic detail (public)
  - Create topic (protected)
- Begin React integration for Topics list/detail to validate end-to-end workflow
- Ensure role column change is reproducible (migration file committed)