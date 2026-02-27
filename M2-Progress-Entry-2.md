# M2 Progress Entry 2

**Date:** February 20, 2026  
**Sprint Window:** Feb 13 → Feb 20  
**Focus:** DB package + runnable backend + frontend shells (M2 completion)

---

## Summary
During this sprint window, we completed the core Milestone 2 deliverables:
- Finalized the database design package (ER diagram + schema)
- Implemented a runnable Node + Express backend skeleton with MySQL connectivity
- Built the Milestone 2 multi-page HTML/CSS/JS frontend UI shells using mock data
- Updated README with clean-machine run instructions (DB + backend + frontend)

---

## Work Completed (linked to tasks)
- **#10** ER diagram completed and added under `/docs/db/`
- **#11** MySQL schema completed (`sql/schema.sql`) with PK/FK constraints
- **#12** Delete behavior decision confirmed:
  - Schema includes `deleted_at` fields (soft-delete ready)
  - Milestone 2 uses hard delete + cascade (topic → replies)
- **#14** Backend server skeleton completed (Node + Express)
  - `GET /health` returns `{"status":"ok"}`
- **#15** Database connection module completed
  - `GET /db-test` returns `{"db":"ok","result":{"ok":1}}`
- **#17** Frontend base layout + navigation header completed
- **#18** Login/Register UI shell completed (mock auth toggle)
- **#19** Topics list page completed (mock topics)
- **#20** Create topic page completed (UI shell + client validation)
- **#21** Topic detail page + replies section completed (mock replies + query param)
- **#23** README updated with full run steps (Docker DB + backend + frontend) and M2 contributions section

---

## Evidence / Links
- **GitHub Project Board:** https://github.com/users/TTDoorTT/projects/1/views/1

- **PR Links (paste your URLs here):**
  - #10 ER diagram: https://github.com/TTDoorTT/Cp476-Project/pull/31
  - #11 schema.sql: https://github.com/TTDoorTT/Cp476-Project/pull/32
  - #14/#15 backend skeleton + DB: https://github.com/TTDoorTT/Cp476-Project/pull/32
  - #17 frontend layout: https://github.com/TTDoorTT/Cp476-Project/pull/33
  - #18 login/register: https://github.com/TTDoorTT/Cp476-Project/pull/37
  - #19 topics list: https://github.com/TTDoorTT/Cp476-Project/pull/34
  - #20 create topic: https://github.com/TTDoorTT/Cp476-Project/pull/35
  - #21 topic detail: https://github.com/TTDoorTT/Cp476-Project/pull/36
  - #23 README run steps: https://github.com/TTDoorTT/Cp476-Project/pull/38

---

## Notes / Decisions
- **Backend:** Node + Express
- **Frontend (M2):** multi-page HTML/CSS/JS (mock data; integration planned for M3)
- **Delete strategy:** hybrid approach (soft-delete ready via `deleted_at`, but hard-delete used for M2)

---

## Next
- Ensure all M2 PRs are merged to `main` and issues moved to **Done** on the Kanban board
- Add final submission snapshot reference (commit hash or release tag) before Feb 27