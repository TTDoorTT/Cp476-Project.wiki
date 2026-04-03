# Meeting Log — Mar 20, 2026 — Topics/Replies CRUD + Authorization

**Date:** March 20, 2026  
**Platform:** Discord (Voice)  
**Length:** 7:00 PM – 7:30 PM  

---

## Outcomes
- Implemented Topics endpoints and verified via curl:
  - Create/List/Detail
  - Update/Delete with owner/admin permissions
  - Soft delete applied via `deleted_at`
- Implemented Replies endpoints and verified via curl:
  - Create/List
  - Update/Delete with owner/admin permissions
  - Soft delete applied via `deleted_at`
- React integration achieved a working vertical slice:
  - Login works in browser (session cookies)
  - Topics list + topic detail load from backend
  - Create topic works and redirects to detail
  - Post reply works and refreshes UI

---

## Decisions
- **Soft delete behavior confirmed:**
  - Deleted topics are not accessible (404)
  - Deleted content is excluded from list endpoints
  - Replies list verifies the topic is not deleted
- **Frontend delete UX:** remove deleted items immediately (no placeholder “deleted” rendering).

---

## M3 Tasks Progress Summary
- **Completed for M3 (Done / In Review):**
  - Auth block: #48–#51
  - Topics block: #54–#58
  - Replies block: #63–#66
  - React integration: #52/#53, #59, #60, #61, #67

---

## Next Steps
- Finish React UI for edit/delete:
  - Topic edit/delete buttons (owner/admin)
  - Reply edit/delete buttons (owner/admin)
- Prepare documentation artifacts (testing report, demo script, known limitations)
- Update Kanban issues with PR links and move completed tasks to Done