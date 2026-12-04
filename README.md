# The AI Job Games — M12 Live Classroom

Interactive 34-screen Digital Value Creation seminar on the future of work, automation, augmentation, digital mindsets and responsible AI.

## Deployment architecture

The presentation and mobile voting interface run on Cloudflare Workers. A Cloudflare Durable Object stores the shared classroom state, vote counts, team scores, and the six-digit room code. Students connect through a public HTTPS address, so they do not have to reach the presenter's laptop over university Wi-Fi.

## Access

The three-team format uses Teams A, B and C. Presenters access the dashboard with a private host link; students use the public `/join` page plus the six-digit room code. Do not put presenter passwords or deployment credentials into this public repository.

## Development

The `worker.js` application is generated from `worker-template.js`, `presenter.html`, `join.html`, `polls.json`, and `build_cloudflare.py`. The `HOST_KEY` binding is a Cloudflare secret and must be configured separately from the checked-in source.

## Content

M12 readings: Brynjolfsson et al. (2026), Fügener et al. (2026), Neeley and Leonardi (2022). Previous readings are referenced in the instructional material.
