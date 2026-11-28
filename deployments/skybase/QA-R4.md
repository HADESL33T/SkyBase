# SkyBase 1.5.1 R4 — local team QA

2026-11-28. Tested only on the isolated skybase-local Docker Compose project on Mac.
No production VPS changes. Upstream Plane backend/live/proxy v1.5.1 retained.

## Regressions fixed
- Configurable Caddy static-asset rate limits: web 3000/min, admin 1500/min per client. API/auth limits unchanged. Upstream #9977, #10340, #10341.
- Work item copy modal stops clicks from propagating to its clickable host (upstream PR #10406; local before/after reproduction).
- Signature-first file MIME detection with text/code extension fallback and browser MIME fallback (upstream PR #10415; local text upload/download check). Backend allowlist unchanged.

## Verified
- Initial R2 migration exited 0; local login and admin initialization succeeded; R3 and R4 frontend swaps preserved existing DB.
- R3 authenticated dashboard, work item list, Kanban; no observed HTTP 429 in tested navigation.
- R4 Make a copy: Save created QA-2, UI showed success, then state selection moved QA-2 to In Progress; GET confirmed persisted state.
- R3 PNG upload through real storage, confirm, byte-identical download and delete.
- R4 .txt through actual UI file input (generated synthetic File), success toast, download 200 text/plain and exact content match.
- R4 comment via UI and API readback.
- Pages: two Chrome tabs under the same test account, document edit appeared in second tab without reload (R3; live server unchanged in R4).
- Database pg_dump custom format and pg_restore into disposable DB. Source/restore counts matched (1 workspace, 2 projects, 8 issues at time of snapshot).
- Ten permission/acceptance checks against restored DB using Django APIClient synthetic users, isolated Redis DB, and mocked mail dispatch. Admin invite 200, wrong recipient 403, correct recipient 200, outsider private issue 403, non-project workspace member 403, active project member 200, member invite peer 200 (intentional upstream policy), member invite Admin 400, restricted guest issue 403, removed member 403.

## Not established
- Actual SMTP delivery and invitation link in an independent user's browser; configure and verify with a real invited teammate.
- Actual pointer drag-and-drop was blocked by macOS Accessibility permission; Board state selector and API persistence passed.
- Real-time editing across independent accounts/devices and load under multiple clients. Same-account two-tab edit passed.
- Full object-storage backup and restore, complete security audit and upstream unmerged guest/public board/asset access fixes. Avoid publishing public boards and guest access for sensitive data pending reviewed upstream fixes. Use a closed Cloudflare Access allowlist and member roles for the trusted team.
- VPS-specific resource limits, external HTTPS/Cloudflare, email, backup scheduling are not tested yet.
