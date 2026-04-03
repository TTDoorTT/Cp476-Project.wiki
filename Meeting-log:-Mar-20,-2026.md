# Meeting Log — M3 Topics/Replies CRUD + Permissions

**Date:** March 20, 2026  
**Platform:** Discord (Voice)  
**Length:** 7:00 PM – 7:30 PM  

---

## Outcomes
- Topics API completed and tested:
  - Create/List/Detail working
  - Update/Delete implemented with **owner/admin** checks
  - Delete implemented as **soft delete**
- Replies API completed and tested:
  - Create/List working
  - Update/Delete implemented with **owner/admin** checks
  - Delete implemented as **soft delete**
- React integration progressed:
  - Topics list loads from backend
  - Topic detail loads topic + replies from backend
  - Posting replies works with browser session cookies
  - Creating topics works from React UI

---

## Decisions
- Soft delete behavior confirmed:
  - All list/detail endpoints filter `deleted_at IS NULL`
  - Deleted topics are not accessible (404)
  - Replies list checks that the topic is not deleted
- Frontend UX decision:
  - On delete, **remove immediately** (no “deleted placeholder” UI)

---

## Next Steps
- Finish React UI wiring for edit/delete:
  - Topic edit/delete buttons (owner/admin)
  - Reply edit/delete buttons (owner/admin)
- Prepare final grading artifacts:
  - Testing report
  - Demo script
  - Known limitations
- Update Kanban with PR links and mark completed issues as Done