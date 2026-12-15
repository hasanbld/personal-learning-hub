# Personal Learning Hub

A beginner-friendly, local-first learning dashboard built with plain HTML, CSS, and JavaScript. App records stay in this browser's localStorage.

## Application files

- index.html — page structure and the ordered script/style loading list.
- detail.html — detail view for a learning area, resource, or project.
- styles/ — focused style sheets for layout, navigation, dashboard, sections, interactions, palettes, the corner menu, and Workspace.
- styles/menu.css — the fixed white corner menu, its curved entry animation, and its keyboard and touch-friendly open state.
- scripts/state-and-helpers.js — starter data, local storage, and shared helpers.
- scripts/dashboard.js — dashboard rendering.
- scripts/workspace.js — weekly habit check-ins, consistency summaries, and optional locally saved cover image.
- scripts/learning.js — learning tracker and progress display.
- scripts/library-and-media.js — resources, projects, and media catalogs/views. Poster and cover URLs plus the manually maintained IMDb ratings live here.
- scripts/sport.js — running and body-building views.
- scripts/app.js — navigation, forms, and click/change handlers.
- detail.js — saved item detail page.

The app uses ordered classic script tags instead of JavaScript modules so it can still be opened directly as index.html in VS Code or a browser.
