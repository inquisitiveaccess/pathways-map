# Pathways Map Build 2.0

Public site for the Pathways Map Build 2.0, an Inquisitive Access project.

- `index.html` is the whole site. GitHub Pages serves it from the `main` branch.
- Changes come in through a pull request; `main` is protected.
- `tailwind.css` is the site's styling, built from the classes used in `index.html`. After you add or change a class in `index.html`, rebuild it with Tailwind CSS v3: `npx tailwindcss@3 -c tailwind.config.js -i input.css -o tailwind.css --minify`, where `input.css` holds the three `@tailwind base; @tailwind components; @tailwind utilities;` lines and `tailwind.config.js` sets `content: ['./index.html']`.
