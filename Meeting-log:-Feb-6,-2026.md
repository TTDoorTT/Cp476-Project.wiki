# Meeting Log — Milestone 2 Kickoff & Sprint Plan

**Date:** February 6, 2026  
**Platform:** Discord (Voice)  
**Length:** 6 PM – 6:45 PM  

---

## Outcomes
- Locked **Milestone 2 scope**: runnable frontend shells + runnable backend skeleton + DB design package + README + active Kanban/wiki evidence
- Confirmed **Week 1 M2 deliverables**: repo structure, board usage, ER draft, frontend routing shells, backend “health” route
- Confirmed definition of **“M2-ready”**: project starts locally + DB schema runs + wiki/board shows progress

---

## Decisions
- Backend stack chosen: **Node**
- DB delete behavior: **(Cascade / Soft-delete)** — (For M2 we will use hard delete (cascade) to keep schema simple; for M3 we may upgrade to soft delete if time permits.)
- Work policy reaffirmed:
  - Pull requests must be reviewed by a group member **other than the author** before merging to `main`
  - GitHub Issues are the only Kanban cards (no freeform notes)

---

## M2 Work Plan (Week 1: Feb 6 → Feb 13)
- **Board/Process**
  - #01 Create Projects board + fields
  - #02 Activity blog/wiki entry for this meeting
  - #03 Definition of Ready/Done page
- **DB Package**
  - #10 ER diagram draft
- **Backend Skeleton**
  - #14 runnable server + `/health`
- **Frontend Shells**
  - #17 base layout + navigation
  - #19 topics list shell (mock ok)

---
## Next Steps
- Create issues for Week 1 tasks and move them to **Ready**
- Open PRs by mid-week; complete reviews before next meeting