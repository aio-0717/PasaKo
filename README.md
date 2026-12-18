# PasaKo

**A free, gamified practice reviewer and mock exam for the Philippine Civil Service Career Service Examination (CSE).**

PasaKo ("I pass") turns exam review into a game. Answer practice questions, earn XP, keep your streak alive, and take timed mock exams with score reports. Ron, a carabao mascot, cheers you on. It runs entirely in your browser: no account, no server, no tracking.

> **Disclaimer:** All questions are **original practice items** written for this app. They are **not** actual, past, leaked or recalled CSC questions. PasaKo is not affiliated with or endorsed by the Civil Service Commission. Always confirm exam details in the latest [CSC examination advisories](https://www.csc.gov.ph/examination-advisories).

## Features

- **Two exam levels, kept separate:** Professional (adds Analytical Ability) and Subprofessional (adds Clerical Ability). Common subjects are General Information, Verbal Ability and Numerical Ability.
- **Practice modes:** Practice mode with instant explanations, Speed Challenge, Weakness Training, and Bookmarked questions.
- **Mock exams:** a timed exam simulator with question navigation, flagging and a submit flow. No hints, explanations or right/wrong feedback until you submit.
- **Results and review:** score, breakdown by subject and topic, full answer review with explanations, and areas to improve. The pass estimate is configurable and clearly unofficial.
- **Reviewer lessons:** a Learn hub and Lesson Library with short lessons and reading-time estimates, plus flashcards.
- **Game layer:** XP, levels, daily goal ring, streaks, daily challenge and achievements.
- **Ron the carabao:** reacts to your answers, scrolling and actions, with English or Filipino messages. A floating companion follows you around the app and stays out of the way during mock exams.
- **Look and sound:** animated farm scene on the dashboard that follows your local time of day, light and dark themes, optional sound effects and an original background music loop.
- **Your data stays yours:** progress is saved in your browser only. You can back it up and restore it from Settings.
- **Question bank tools:** import and export questions as JSON, with validation.
- **Accessibility:** works without sound or animation, respects your device's reduced-motion setting, and has keyboard focus styles and responsive layouts.

## The question bank

| Subject | Questions |
|---|---|
| General Information | 31 |
| Verbal Ability | 30 |
| Numerical Ability | 30 |
| Analytical Ability (Professional) | 30 |
| Clerical Ability (Subprofessional) | 20 |
| **Total** | **141** |

- Every question has an explanation. Legal and government facts cite an official source with a verification date.
- Anything not fully verified is marked `needs_review` and kept out of mock exams.
- The verified pool is smaller than a real exam, so mock exams are **shorter than the official full length** and the timer is scaled to match. The app says so on screen. Official item counts and time limits are in the CSC examinee's guide, so check the latest one.

## Use it

Open the live site in any modern browser, on phone or computer.

- **Live site:** _add your link here_

Nothing to install and no sign-up. Your progress lives in your browser, so clearing site data or switching devices starts fresh. Use **Settings → Advanced and your data** to back it up.

## Run it yourself

PasaKo is a single self-contained file.

1. Download `index.html`.
2. Open it in a browser, or host it on any static host such as GitHub Pages, Cloudflare Pages or Netlify.

There is no build step, package install or backend.

## Privacy and security

- No accounts, no analytics, no trackers, and no network requests. Fonts are embedded in the file.
- A strict Content Security Policy blocks outside connections and everything except the page's own code.
- Imported question banks and backups are size-limited and validated, and all question text is escaped before it is shown.
- Progress is stored unencrypted in your browser's local storage. On a shared computer, use **Reset** in Settings when you're done.

## Tech

Plain HTML, CSS and JavaScript in one file. Inline SVG for the mascot, logo and farm scene. The Web Audio API generates every sound effect and the music, so there are no audio files. Fonts are Fredoka and Nunito.

## Credits

Concept and direction by Aio. Design and development by Claude.

## Contributing

Spotted a wrong answer, a typo or an outdated fact? Please open an issue with the question text and the official source. Corrections to the question bank are the most valuable contribution.
