# HANDOFF

## 1. Goal
Fix the login redirect loop in `auth.js` on mobile Safari: after login the user bounces between `/login` and `/dashboard` forever. Done when a mobile Safari login lands on `/dashboard` and stays there. Desktop already works and must keep working.

## 2. Where things stand
- Desktop: works.
- Mobile Safari: still loops between `/login` and `/dashboard`. NOT fixed. Nothing has been verified as working.
- Probable cause (NOT yet confirmed by a test or log): on mobile, the login form posts back with `next=/login`, so `req.query.next` contains `/login`. After login, the redirect to `next` sends the user to `/login`, which then redirects to `/dashboard`, and so on.
- No error message or failing test output exists. The only symptom is the loop.
- Proposed fix (not applied): in `auth.js`, ignore `req.query.next` when it starts with `/login`, and fall back to `/dashboard`.

## 3. Files involved
- `auth.js` (project root, untracked in git): login and redirect logic. The only file that matters so far.
- `.claude/` (untracked): Claude Code config, not related to the bug.

## 4. What changed
In order, as reported by the user. I did not see the diffs and did not read `auth.js` in this session.
1. Added `SameSite=None` to the session cookie in `auth.js`. Did not fix the loop.
2. Added a retry that re-reads `req.session` after 200ms in `auth.js`. Did not fix the loop.
3. Found the probable cause (`next=/login`). No code change made for it yet.
4. Wrote this file. No other files were edited.

Unknown: whether changes 1 and 2 are still in `auth.js`. Check with `git diff` (the file is untracked, so read it directly). Both were built on a wrong diagnosis and are probably safe to remove. Removing them is not verified.

## 5. What failed and why (DO NOT REPEAT)
- FAILED: Added `SameSite=None` to the session cookie. The loop continued unchanged. It failed because the cookie was never the problem. The wrong assumption: "the session cookie is not being set on mobile". Probably true instead: the redirect target is wrong. Not proven, but the symptom did not change at all.
- FAILED: Added a retry that re-reads `req.session` after 200ms. No difference. It failed because the session was not a timing problem. The wrong assumption: "the session is not ready when the redirect happens". Probably true instead: the redirect URL is wrong, not the session state. Not proven.
- Wrong assumption: the loop is caused by session or cookie handling. Likely true instead: `req.query.next` is `/login` on mobile because the mobile login form posts back with `next=/login`.
- Not sure why the mobile form sends `next=/login` and the desktop form does not. That is unexplained.

Do not spend more time on cookie attributes or session read timing.

## 6. Next step
Open `auth.js`, find where it redirects using `req.query.next`, and add a guard. Treat `next` as invalid when it is missing or starts with `/login`, and redirect to `/dashboard` instead. Then test on mobile Safari (or a Safari iOS simulator) and on desktop.

Open questions:
1. Why does the mobile login form post `next=/login`? Fixing the form may be the better long-term fix than the server guard.
2. Should `next` also be restricted to same-site relative paths (open-redirect protection)?
3. Are the `SameSite=None` and 200ms retry edits still in `auth.js`? If so, remove them. `SameSite=None` also requires `Secure`.
