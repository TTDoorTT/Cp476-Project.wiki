# Meeting Log — Feb 27, 2026 — Milestone 2 Closure & M3 Carryover

**Date:** February 27, 2026  
**Platform:** Discord (Voice)  
**Length:** 1 PM – 2 PM  

---

## Outcomes
- Confirmed **Milestone 2 is complete** and ready for submission.
- Verified all required M2 deliverables are present:
  - GitHub Projects v2 Kanban board is active and updated
  - Wiki meeting logs and progress entries are updated through Feb 27
  - Database design package is complete (ER diagram + `schema.sql`)
  - Backend skeleton runs locally (`/health`, `/db-test`)
  - Frontend UI shells are complete (multi-page HTML/CSS/JS)
  - README includes clean-machine run steps (DB + backend + frontend) and team contributions
- Closed remaining M2 admin tasks by linking to completed work (issues/PRs/wiki pages).

---

## Decisions
- **Milestone 2 submission is frozen** (no new changes unless required for submission integrity).
- **Delete strategy confirmed (hybrid):**
  - Schema includes `deleted_at` columns (soft-delete ready)
  - M2 behavior uses hard delete + cascade (topic → replies)
- **Frontend decision confirmed (M2):** multi-page HTML/CSS/JS (mock data), backend integration deferred to M3.
- **Carryover to Milestone 3:** optional tasks are deferred to M3 and tracked as such:
  - **#09** Issue templates (bug + feature) → **M3**
  - **#13** Seed script (dev-only) for sample data → **M3**
  - **#22** Edit post page UI (topic/reply) → **M3**

---

## M2 Tasks Closure Summary
- **Completed for M2 (Done):**
  - #01, #02, #03, #04, #05, #06, #07, #08
  - #10, #11, #12
  - #14, #15, #16
  - #17, #18, #19, #20, #21, #23
- **Moved to M3 (optional carryover):**
  - #09, #13, #22

---

## Evidence / Links
- **Project Board:** https://github.com/users/TTDoorTT/projects/1/views/1  
- **Wiki:** Meeting logs + M2 Progress Entry 1 & 2 updated (include PR links and outcomes)

---

## Next Steps (Milestone 3)
- Convert M2 UI shells + backend skeleton into full working forum:
  - Auth (register/login/logout + middleware)
  - Topic CRUD + Reply CRUD with permissions
  - Integrate frontend to backend APIs
- Implement M3 carryover tasks: **#09, #13, #22**
- Continue weekly meeting logs and progress entries for M3