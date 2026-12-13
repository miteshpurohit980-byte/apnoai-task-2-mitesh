# ApnoAI Internship — Task 2: Build a React Component

A single-file React profile card built for ApnoAI Task 2 (Web Development track), December 2026 cohort.

**Live:** https://miteshpurohit980-byte.github.io/apnoai-task-2-mitesh/

## What it is

A glassmorphism profile card, built from the ApnoAI "Profile Card Starter" file. Everything runs in one `index.html`: React 18 (UMD), Babel standalone for JSX, and Tailwind CSS, all from CDNs. No npm, no build step.

## Concepts used

- **Component** — `ProfileCard` is one reusable component that returns the card UI.
- **Props** — `name`, `role`, `bio`, `skills`, `avatar`, `github`, `linkedin` are passed in from the render call at the bottom of the file. Changing a prop changes the card without touching the component.
- **State** — four `useState` hooks:
  - `isDark` drives the dark mode toggle (moon/sun button, top right).
  - `isConnected` flips the Connect button label and colour.
  - `likes` and `justLiked` power the bonus like button and its pop animation.

## Customisation

- Name, role and a short bio for Miteshkumar Purohit.
- Skills array: Python, React, SQL.
- GitHub and LinkedIn links point to the real profiles.
- Avatar is an inline SVG monogram (initials on a gradient) so the card has no external image dependency. Swap the `avatar` prop for any image URL to use a photo.

## Bonus feature

A "Like this card" button that keeps a live count with `useState` and plays a small scale animation on each click.

## Run it

Open `index.html` in any browser, or visit the live GitHub Pages link above.

## Commit history

1. `feat: add profile card component with props and state`
2. `feat: add like button with counter and pop animation`
3. `docs: add README with props/state notes`
