# Meeting Log — M3 Kickoff & Architecture Alignment

**Date:** March 6, 2026  
**Platform:** Discord (Voice)  
**Length:** 9:00 PM – 9:30 PM  

---

## Outcomes
- Confirmed **Milestone 3 scope**: fully working forum (auth + topics + replies) with permissions.
- Confirmed tech stack is allowed and selected:
  - **Backend:** Node.js + Express
  - **Frontend:** **React** (Vite)
  - **DB:** MySQL (Docker)
- Identified key integration risks early (CORS, sessions, cookie-based auth across ports).
- Agreed to prioritize an **end-to-end vertical slice** before UI polish.

---

## Decisions
- **React will be implemented early** in M3 (foundation first) to avoid rework.
- **Roles:** use `users.role` with Option B (role-based access).
- Use **session cookies** for auth (not JWT) to keep implementation simple.
- Frontend will use **conditional rendering** for admin/owner actions, but backend remains source of truth for authorization.

---

## Next Steps
- Implement React foundation:
  - Initialize React app and routing skeleton
- Implement backend integration setup:
  - Enable CORS + sessions for React→API calls
- Start Auth endpoints:
  - Register/Login/Logout + `/auth/me`
- Update Kanban with new M3 issues and move the first tasks to **Ready**