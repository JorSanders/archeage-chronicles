# CLAUDE.md

<!-- Shared block, keep identical across projects. Source: conventions/CLAUDE.template.md -->

## Shared rules

- Focus on writing readable, maintainable and simple code. Prefer the boring solution.
- All variables should have self explanatory names. Don't use abbreviations unless a name would become way too long.
- Don't add comments unless absolutely needed to explain unexpected behaviour or code.
- Always handle every error case.
- Use conventional commits, lowercase `type: imperative summary`. Each commit adds exactly one feature or fixes exactly one bug.
- Commit and push straight to `main`. No branches or pull requests, unless I ask for one.
- The information in README.md must always be up to date and follow the shared README structure: title, why, features, project specific sections, how to get or run it, then "Any issues?" and "Buy me a coffee".
- Write all text casually in first person, as me sharing something I made or found. Not a manual, not marketing copy. Be honest about what is untested or unknown.
- Keep text concise. Use as few words as possible and cut anything that doesn't add something.
- Never use em dashes. Rewrite the sentence, or use a comma, colon or parentheses instead.
- Titles and headings are sentence case: one capital at the start, never all caps, never title case. No `text-transform: uppercase` anywhere.
- Any images should be cleaned of their metadata before committing.
- Formatting follows `.editorconfig`: 2 spaces, LF, final newline. JavaScript uses double quotes and semicolons, like Prettier's defaults.
- Everything is Unlicense. Vendored libraries and fonts keep their own license file next to them.

## Static site rules

- Frameworkless and buildless: plain HTML, CSS and JavaScript ES modules. No bundler, transpiler, preprocessor, framework or TypeScript. The repository is what GitHub Pages serves, from `main`, root folder.
- Dev scripts with devDependencies are fine for generating data or assets. Commit their output. The site must work without running them.
- Every site runs locally with `npm run dev`, a `package.json` script that serves it on the project's own port. Ports count up from 6700: a new project takes the next number after the highest one in the port list in the conventions README. The port is only for local, GitHub Pages serves everything on 443.
- Runtime libraries are vendored in `vendor/` with their license. No npm runtime dependencies, no CDN script tags. Fonts are self hosted in `fonts/`.
- Relative `./` paths everywhere except canonical, Open Graph and sitemap URLs.
- Styling comes from the jor.dev brand: `tokens.css`, `base.css`, Montserrat for text, Space Mono for code and the logo, light and dark mode following the system. Content specific colors may stay.
- Every site starts with the shared header from the brand: the wordmark and the color scheme picker, with `brand/theme.js` loaded in the head. The resume is the exception.
- Good a11y: semantic HTML, labeled form controls, aria attributes where needed (live regions, labelled sections), visible focus states, keyboard access, WCAG AA contrast in light and dark mode, and never rely on color alone to convey meaning.
- Text in inputs, selects and textareas is at least 16px, otherwise mobile Safari zooms the page on focus. The brand `base.css` sets this, don't go below it.
- Good SEO tags: title, meta description, canonical URL, Open Graph and Twitter cards, and JSON-LD structured data where it fits. Keep them in sync with the page content when it changes.
- The page title is just the project name, the same in Open Graph, Twitter and JSON-LD. Keywords go in the meta description and the page text.

<!-- End of shared block -->

## This project

- Rift timers for ArcheAge Chronicles, live at https://aac.jor.dev/. No backend, nothing leaves the browser.
- The schedule lives in `src/schedule.js` as UTC start hours. The daily reset (04:00 UTC) is an event with a duration of 0, drawn as a marker and left out of the notifications. When the game changes a time, change it there and in the static fallback text, footer text and meta descriptions in `index.html`.
- The timeline is styled after the daily schedule window in the game. It shows one local day, positions come from the local time of day, so a daylight saving switch day is off by an hour around the switch.
- Notifications are sent by the open page with `setInterval`, there is no push server. `service-worker.js` only exists because Chrome on Android needs `registration.showNotification` and to focus the tab on a click.
- `brand/` holds the jor.dev tokens, base styles, fonts and logo. Do not edit it, it is copied in from the brand.
- Runs locally on port 6708 with `npm run dev`.
