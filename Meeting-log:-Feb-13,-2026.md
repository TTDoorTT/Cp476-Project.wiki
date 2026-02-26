# Meeting Log — M2 Checkpoint: DB + Skeletons Running

**Date:** February 13, 2026  
**Platform:** Discord (Voice)  
**Length:** 7 PM – 7:45 PM  

---

## Outcomes
- Verified baseline runs:
  - Frontend starts locally: **(yes / no)**
  - Backend starts locally: **(yes / no)**
- ER diagram status: **(draft / final)**
- Confirmed Week 2 goal: DB schema runnable + backend DB connection + remaining UI shells

---

## Decisions
- Finalized DB entities + relationships: **Users, Topics, Posts**
- Confirmed schema approach for deletes: **(Cascade / Soft-delete)** — final decision

---

## Progress Review
- **Completed (Done):**
  - (list issue numbers moved to Done)
- **In Review:**
  - (list PRs/issues in review)
- **Blockers:**
  - (list blockers + owner + dependency issue)

---

## M2 Work Plan (Week 2: Feb 13 → Feb 20)
- **DB Package**
  - #11 Create `schema.sql` (PK/FK/constraints)
  - #12 Confirm delete behavior and update schema accordingly
- **Backend Skeleton**
  - #15 DB connection module + db-test route
  - #16 standard error response format
- **Frontend Shells**
  - #18 login/register UI
  - #20 create topic UI
  - #21 topic detail UI + replies section
- **Docs**
  - #07 update README run steps placeholder (if not already)

---

## Next Steps
- Ensure all Week 2 items are either **Done** or **In Review** before Feb 20
- Start preparing the M2 packaging list (what goes into submission)