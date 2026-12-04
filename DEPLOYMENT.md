# Live Cloudflare deployment

**Site:** https://ai-job-games-m12.friday-finds-nl.workers.dev/

**Student joining page:** https://ai-job-games-m12.friday-finds-nl.workers.dev/join

**Presenter:** use the private access link supplied in ChatGPT; do not share the private query token with students or commit it to GitHub. Presenters receive a secure HttpOnly cookie.

## Classroom use
1. Open the private presenter link on your laptop.
2. Press **V** to open live voting.
3. Display the QR code and six-digit class code. Students can use university Wi-Fi or mobile data.
4. Ask students to join Team A, B or C and vote. Close the vote and display results in the presenter dashboard.
5. Use **R** to reveal/unreveal answers; the leaderboard updates after scoring.

## Architecture
A Cloudflare Worker contains the presentation and student interface. A SQLite-backed Durable Object stores class state and voting results. The `CLASSROOM` binding is already configured for the deployed Worker. `HOST_KEY` is a Cloudflare secret; **do not** put it in this repository.

## Status
Worker `ai-job-games-m12` is deployed to `friday-finds-nl.workers.dev`. Deployment was confirmed via Cloudflare management API; actual classroom-device connectivity should be tested before teaching.
