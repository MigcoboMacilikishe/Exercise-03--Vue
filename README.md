# Cooking Masterclass Catalogue

Simple Vue 3 single-page catalogue prototype for the Cooking Masterclass exercise.

## Quick start

Install dependencies and run the dev server:

```bash
npm install
npm run dev
```

Open the local dev URL shown by Vite (usually http://localhost:5173).

## Project structure

- `src/components` — `Header.vue`, `Catalogue.vue`, `CourseCard.vue`
- `src/data/courses.js` — sample local course data
- `src/App.vue` — app root and wishlist state

## Notes
- The wishlist is stored in-memory and updates the header count when courses are saved.
- Sold out courses show a badge and disable the Save button.

Add a screenshot called `screenshot.png` at the repo root and reference it here if desired.
