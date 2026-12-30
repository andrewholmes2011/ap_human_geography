# Human Geography with Mr. Holmes

Original, unofficial AP Human Geography learning-site project for Cloudflare Workers static assets.

## Included
- Seven unit pages and all 68 topic routes.
- Topic 1.1: original lesson, examples, 11 glossary entries, guided notes, five explained MCQs, one FRQ with scoring guidance, and eight slide scripts.
- Remaining 67 topics: navigation, topic-specific titles, learning-goal scaffolds, and explicit draft labels. Their complete lessons, quizzes, FRQs, and slide scripts have not yet been authored.
- Creator Studio: editable slide titles, slide text, speaking scripts, webcam-safe right column, HTML deck export, and browser print-to-PDF.
- Browser-local progress. No student accounts or personal data collection.
- Editable course content in `public/data/course.json`.

## Run locally
Requires Node.js 20+.
1. `npm install`
2. `npm run dev`
3. Open Wrangler's local URL.

## Deploy
1. `npx wrangler login`
2. Review `wrangler.toml` and Worker name.
3. `npm run deploy`
4. Add a custom domain in Cloudflare if desired.

## Routes
`/`, `/unit1/` through `/unit7/`, `/unit1/#/topic1.1`, `/vocabulary/`, `/practice/`, `/youtuber/`.

## Limitations — do not mistake this for a completed 68-topic course
Only Topic 1.1 has full original lesson content in this delivery. Other topics are draft shells. Native PPTX export, teacher authentication, cloud-synced content editing, actual YouTube publishing, and fully authored topic assessments are not implemented. The Creator Studio's current export is HTML and browser print-to-PDF.

## CED alignment
Used the uploaded AP Human Geography Course and Exam Description, Course Framework V.1 (2020). Topic 1.1 is aligned to its learning objective on identifying map types, map information, and spatial patterns. The exam table on printed page 155 specifies 60 multiple-choice questions in 60 minutes (50%) and three free-response questions in 75 minutes (50%), total 2 hours 15 minutes. Check the current College Board course page for changes before exam administration.

This independent site is not affiliated with, endorsed by, or sponsored by the College Board. AP is a College Board trademark.
