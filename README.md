# BriefReady

BriefReady turns a client's project request into a reviewable brief. It separates explicit details from vague wording and missing decisions, quotes evidence, generates a checklist and client questions, and lets the user edit and copy the result.

## Run

Open `index.html` in a modern browser. No build step or server is required.

## Main features

- Rule-based scan of a request across 13 project areas.
- Evidence linked back to phrases in the request.
- Checklist and client follow-up questions.
- Client reply merge and re-analysis.
- Several black-and-white visual themes.
- Download the reviewed output as a plain-text file.
- Runs locally in the browser without saving request text after refresh.

## Architecture and decisions

This is a single-page app built with plain HTML, CSS, and JavaScript. The analysis uses local pattern rules and does not call an AI model. No backend, database, external API, remote font, or external runtime library is required. Theme preference is stored locally in browser storage; request content stays in page memory.

The rule-based analysis can miss context or misclassify wording, so users should compare the results with the original request.

## AI and external materials disclosure

AI assistance in Codex was used during implementation. The current page uses no external APIs, AI model calls, datasets, third-party libraries, templates, or external services at runtime. Follow the event's disclosure requirements.

## User testing

No user testing evidence has been collected yet. Add dated notes after structured feedback has been gathered.

## Team contributions

Add each actual team member's name, role, and work completed before submission. Do not claim unverified contributions.
