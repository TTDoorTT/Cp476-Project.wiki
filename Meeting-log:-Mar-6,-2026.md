# Meeting Log — Mar 6, 2026 — M3 Kickoff & Architecture Alignment

**Date:** March 6, 2026  
**Platform:** Discord (Voice)  
**Length:** 9:00 PM – 9:20 PM  

---

## Outcomes
- Confirmed **Milestone 3 scope**: fully working forum with authentication + Topics/Replies CRUD + permissions.
- Confirmed toolchain and local environment:
  - Backend: Node.js + Express
  - Frontend: React (Vite)
  - DB: MySQL (Docker)
- Identified integration requirements early:
  - CORS configuration for React (`http://localhost:5173`) to call backend (`http://localhost:3000`)
  - Session/cookie-based auth flow for browser requests
- Agreed to prioritize a **vertical slice** (end-to-end workflow) before UI polish.

---

## Decisions
- **React will be implemented early** in M3 (foundation first) to avoid rework later.
- **Auth approach:** session-based cookies (not JWT).
- **Roles approach:** Option B (role field in users) will be used for admin vs normal user flows.
- **Deletion approach (M3):** adopt soft-delete behavior (`deleted_at`) and filter deleted records in read endpoints.

---

## M3 Plan (Immediate)
- Implement React foundation:
  - Initialize `/frontend` React app + routing skeleton
- Implement backend integration support:
  - Enable CORS + sessions
- Start auth endpoints:
  - Register/Login/Logout + `/auth/me`
  - Add auth middleware for protected routes

---

## Next Steps
- Create/confirm M3 issues on Kanban and move first set to **Ready**
- Start implementation in order: React foundation → CORS/sessions → Auth endpoints
- Continue weekly Friday meeting logs in Wiki