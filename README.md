# PhiloVerse
Think. Explore. Reflect. A frontend-only philosophy library (React, Tailwind, React Router, Lucide, Web Speech API).

    npm install
    npm run dev      # local development
    npm run build    # static site in dist/

## Content
- `src/data/quotes.json`: 286 entries. `checked: true` (243) were matched against Project Gutenberg texts.
  `checked: false` with `kind: "quote"` (24) were written from memory and should be verified before launch.
  `kind: "idea"` (19) are summaries, labelled as such in the app.
- `scripts/` holds the quote lists and checker: `python3 build_quotes.py <folder of <gutenberg-id>.txt files>`.

## Images
Portraits, the hero and the covers are drawn in code. See `src/assets/README.txt` to add photographs.

## Demo limits
Sign-in is local only and passwords are never stored. Social links and the contact address are placeholders.
